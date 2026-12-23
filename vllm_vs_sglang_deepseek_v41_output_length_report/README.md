# vLLM vs SGLang：DeepSeek-V4.1-Flash 输出长度差异分析报告

- 日期：2026-12-23
- 模型：`deepseek-ai/DeepSeek-V4.1-Flash-1214`
- 对比对象：vLLM / vLLM-Ascend vs SGLang
- 源码版本：
  - vLLM `ac1fe14`
  - vLLM-Ascend `98734dd`
  - SGLang `c014d31`
- 讨论前提：**双方 thinking 均已开启**，不再把“vLLM 默认 thinking、SGLang 默认不 thinking”作为原因。

> 说明：本报告基于当前源码、模型配置和两边官方 Ascend 教程的默认值分析；尚未拿到你们实际的启动命令、请求体和响应日志，因此结论分为“已排除项”“待验证项”和“最小复现实验”，不能替代现场复现。

---

## 1. 结论摘要

1. **thinking 默认值差异已排除。**  
   在当前源码中，vLLM 确实默认 `thinking=True`，SGLang 确实默认 `SGLANG_DEFAULT_THINKING=False`；但既然双方都已开启 thinking，这两条默认值不再是本次 3 倍长度差的解释。

2. **输出长度差必须先拆成三类，否则无法定位：**
   - **A. SGLang 被截断**：SGLang `finish_reason=length`，vLLM 正常 `stop`；
   - **B. 测量口径 / reasoning parser 不同**：总 token 接近，但 `content` 长度差很多；
   - **C. vLLM 真的生成了更多 token**：两边都 `stop`，但 vLLM 的 `completion_tokens` 显著更高。

3. **按两边 Ascend 教程默认启动时，最值得先排除的未对齐变量：**
   - **DSpark 开关**：vLLM-Ascend 教程默认开启，SGLang Ascend 教程默认关闭；
   - **checkpoint 版本**：vLLM-Ascend 教程推荐 `1214-w4a8`，SGLang Ascend 教程脚本默认 `1017-w4a8`；
   - **实际 reasoning effort**：两边理论默认都是 `high=75`，但需看实际 prompt 的 `Reasoning Effort: N` 行；
   - **采样方式**：两边默认 `temperature=1.0`，单次对比不能代表框架差异。

4. **建议先做受控实验：**
   - `temperature=0`
   - 两边都关闭 DSpark / 投机解码
   - 同一个 checkpoint、同一量化
   - 同一个 `max_tokens`
   - 同一个请求体、同一 API 路径
   - 对比 `finish_reason`、`completion_tokens`、`reasoning_tokens` 和实际 prompt。

5. **如果受控实验后仍然差 3 倍**，基本可以排除 thinking 默认值、DSpark 和采样随机性，重点转向：
   - prompt encoder 的实际 prompt 是否一致；
   - SGLang 是否被 `max_tokens`/上下文截断；
   - checkpoint/量化差异；
   - vLLM 的 EOS/stop token 处理或 DSpark 数值实现问题。

---

## 2. thinking 默认值差异（已排除，但保留证据）

### 2.1 vLLM：未传 thinking 时默认开启

vLLM 对 `DeepseekV41ForCausalLM` 会自动选择 `tokenizer_mode=deepseek_v41`：

- [vllm/config/model.py#L852-L853](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/config/model.py#L852-L853)

`DeepseekV41Tokenizer.apply_chat_template` 中：

```python
thinking = bool(kwargs.get("thinking") or kwargs.get("enable_thinking"))
if "thinking" not in kwargs and "enable_thinking" not in kwargs:
    thinking = True
...
effort = kwargs.get("reasoning_effort")
if effort is None:
    effort = "high"
```

来源：[vllm/tokenizers/deepseek_v41.py#L286-L306](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/tokenizers/deepseek_v41.py#L286-L306)

vLLM 的 OpenAI Chat 请求路径默认不会主动注入 `thinking=False`：

- Renderer 只把 `params.get_apply_chat_template_kwargs()` 传给 tokenizer：[deepseek_v4.py#L118-L125](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/renderers/deepseek_v4.py#L118-L125)
- `build_chat_params` 只补 `add_generation_prompt`、`continue_final_message`、`documents`：[protocol.py#L675-L697](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/entrypoints/openai/chat_completion/protocol.py#L675-L697)

### 2.2 SGLang：未传 thinking 时默认关闭

```python
SGLANG_DEFAULT_THINKING = EnvBool(False)
```

来源：[sglang/srt/environ.py#L2361](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/environ.py#L2361)

请求未显式传 `thinking` 时，SGLang 回落到这个环境变量：

- [serving_chat.py#L5417-L5420](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/serving_chat.py#L5417-L5420)
- 再据此选择 `ThinkingMode.THINKING` / `CHAT`：[serving_chat.py#L3623-L3628](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/serving_chat.py#L3623-L3628)

SGLang 的 OpenAI 协议只有在请求带 `reasoning_effort` 或 `thinking` 时，才会把 `thinking` 写入 `chat_template_kwargs`：

- [protocol.py#L1287-L1309](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/protocol.py#L1287-L1309)

官方文档也明确写了默认关闭：

- [DeepSeek-V4.1 cookbook#L218](https://github.com/sgl-project/sglang/blob/c014d31/docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx#L218)

### 2.3 结论

既然双方 thinking 都已开启，**这一层默认值差异不再是本次问题的原因**。  
但建议在后续受控实验中顺手确认实际 prompt 末尾是 `<｜Assistant｜><think>` 还是 `<｜Assistant｜></think>`，以排除某个 API 路径没有吃到 thinking 参数的可能。

---

## 3. 第一判定：看 `finish_reason`、总 token 和 `content` 长度

对同一个请求收集：

| 字段 | 用途 |
|---|---|
| `finish_reason` | 区分 `stop` / `length` |
| `usage.completion_tokens` | 实际生成的总 token |
| `usage.completion_tokens_details.reasoning_tokens` | reasoning 部分 |
| `len(content)` | 最终答案长度 |
| `len(reasoning_content)` 或 `reasoning` | 思考内容长度 |

判定矩阵：

| 现象 | 结论 | 下一步 |
|---|---|---|
| SGLang `finish_reason=length`，vLLM `stop` | SGLang 被截断 | 查 `max_tokens`、上下文长度、SGLang 默认上限 |
| 两边 `completion_tokens` 接近，但 `content` 长度差 3 倍 | 测量口径 / parser 差异 | 查 reasoning parser 与返回字段 |
| 两边都 `stop`，vLLM `completion_tokens` 3 倍 | 真实生成差异 | 查 effort、DSpark、checkpoint、prompt |
| vLLM `finish_reason=length`，SGLang `stop` | vLLM 未停或生成过长 | 查 EOS/stop、DSpark、上下文上限 |

---

## 4. 情况 A：SGLang 被 `max_tokens` / 上下文截断

SGLang 的 `SamplingParams.max_new_tokens` 默认值是 `128`：

- [sglang/srt/sampling/sampling_params.py#L238](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/sampling/sampling_params.py#L238)

但 OpenAI Chat 路径会把 `max_new_tokens` 设为 `request.effective_max_tokens`；请求未指定时是 `None`，随后由调度器按上下文长度裁剪：

- [protocol.py#L1425](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/protocol.py#L1425)
- [scheduler.py#L3658-L3662](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/managers/scheduler.py#L3658-L3662)

需要特别注意的路径：

- SGLang 的 `/generate` / Rust server 路径会把默认 `max_new_tokens` 设为 `SamplingParams().max_new_tokens`，即 `128`：[rust_server/server.py#L370-L375](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/rust_server/server.py#L370-L375)
- `SGLANG_MAX_NEW_TOKENS_LIMIT` 可以全局截断生成长度：[environ.py#L783](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/environ.py#L783)、[scheduler.py#L3663-L3670](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/managers/scheduler.py#L3663-L3670)
- 两边启动时的 `max-model-len` / `context-length` 可能不同。

vLLM 的 OpenAI Chat 路径在请求未传 `max_tokens` 时，默认按 `max_model_len - prompt_len` 计算：

- [api_utils.py#L231-L267](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/entrypoints/serve/utils/api_utils.py#L231-L267)
- [input_processor.py#L530-L533](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/v1/engine/input_processor.py#L530-L533)

**因此，如果 SGLang 是 `length` 而 vLLM 是 `stop`，先对齐 `max_tokens`，不要再查模型默认值。**

---

## 5. 情况 B：总 token 接近，但 `content` 长度差很多

这是 reasoning parser / 返回字段的问题。

- vLLM 如果未配置 `--reasoning-parser deepseek_v41`，`<think>...</think>` 会留在 `content` 里；
- SGLang 如果配置了 `--reasoning-parser deepseek-v41` 或 `auto`，reasoning 会进入 `reasoning_content`，`content` 只剩最终答案。

vLLM 的 DeepSeek V4.1 parser 在启用时，如果请求未显式传 thinking，会默认按 thinking 模式解析：

- [vllm/parser/deepseek_v4.py#L335-L341](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/parser/deepseek_v4.py#L335-L341)

SGLang 的 parser 行为见官方文档：

- [DeepSeek-V4.1 cookbook#L218](https://github.com/sgl-project/sglang/blob/c014d31/docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx#L218)

**验证方法：**

1. 两边都显式开启 reasoning parser；
2. 比较 `usage.completion_tokens` 和 `usage.completion_tokens_details.reasoning_tokens`；
3. 不要只比较 `content` 字符串长度；
4. 检查 vLLM 返回的是 `reasoning` 还是 `reasoning_content`，SGLang 返回的是 `reasoning_content`。

如果总 token 接近、只是字段分布不同，这不是生成长度问题。

---

## 6. 情况 C：两边都 `stop`，但 vLLM 真的多生成

这时才是“实际生成差异”。按优先级检查以下六项。

### 6.1 实际 `reasoning_effort` 是否一致

理论默认值两边都是 `high=75`：

- vLLM 映射：`high -> 75`：[deepseek_v41_encoding.py#L159-L166](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/tokenizers/deepseek_v41_encoding.py#L159-L166)
- SGLang 文档写明默认 `high`（75）：[DeepSeek-V4.1 cookbook#L238](https://github.com/sgl-project/sglang/blob/c014d31/docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx#L238)

但必须看**实际 prompt** 里的 `Reasoning Effort: N` 行：

- SGLang 的 Ascend 配方写的是 `SGLANG_DSV4_REASONING_EFFORT=max`：[deepseek-v4_1.jsx#L1125-L1126](https://github.com/sgl-project/sglang/blob/c014d31/docs/src/snippets/configs/deepseek-ai/deepseek-v4_1.jsx#L1125-L1126)
- 但 DeepSeek-V4.1 适配器读取的是 `SGLANG_DSV41_REASONING_EFFORT`：[serving_deepseek_recipe.py#L51-L54](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/serving_deepseek_recipe.py#L51-L54)

如果 SGLang 实际按 V4.1 recipe 走，那么 `DSV4=max` 不会作用于它。反过来，如果 vLLM 侧通过 `--default-chat-template-kwargs` 或请求参数把 effort 设成了 `max`，vLLM 就会比 SGLang 的 `high` 更长。**直接对比两边 prompt 前缀最可靠。**

### 6.2 DSpark / 投机解码是否一边开、一边关

按两边 Ascend 教程默认启动时：

- vLLM-Ascend 教程默认带 DSpark：
  `--speculative-config '{"method":"dspark","num_speculative_tokens":5}'`
  [DeepSeek-V4.1-Flash.md#L292](https://github.com/vllm-project/vllm-ascend/blob/98734dd/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md#L292)
- SGLang Ascend 教程默认 `ENABLE_DSPARK=0`：[deepseek_v4.1_flash.mdx#L39](https://github.com/sgl-project/sglang/blob/c014d31/docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx#L39)、[#L248-L260](https://github.com/sgl-project/sglang/blob/c014d31/docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx#L248-L260)

DSpark 是 DeepSeek-V4.1-Flash checkpoint 自带的三阶段 draft，不是 thinking 开关：

- 它用模型自带的 draft stages 提出最多 5 个 token，目标模型一次 forward 验证；
- 关闭时是普通自回归 decode；
- 设计上不改变最终答案分布；greedy 下应与普通解码等价；
- 但在 `temperature>0` 时，开/关 DSpark 会走不同的采样路径/RNG，单条输出序列本来就可能不同。

DSpark 的性能特征见 SGLang 文档：

- DSpark 一步的成本明显高于普通 decode；
- 单请求下收益约等于 `接受长度 / 固定 step 成本`；
- 接受率强依赖负载：数学/代码高，开放聊天低，agentic 更低；
- 大 batch / High-Throughput 场景下固定 step 成本不划算，建议关闭；
- 调整 draft block size 不会显著提升吞吐。

来源：[DeepSeek-V4.1 cookbook#L279-L287](https://github.com/sgl-project/sglang/blob/c014d31/docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx#L279-L287)

**因此，DSpark 很可能不是“vLLM 输出更长”的设计原因，但它是两边默认不一致的变量。**  
先两边都关 DSpark、用 `temperature=0` 复测；如果长度差消失，就是采样路径/DSpark 数值问题，而不是 prompt 默认值。

### 6.3 checkpoint / 量化版本是否相同

按教程默认，两边可能不是同一个 checkpoint：

- vLLM-Ascend 教程推荐 `DeepSeek-V4.1-Flash-1214-w4a8`：[DeepSeek-V4.1-Flash.md#L79](https://github.com/vllm-project/vllm-ascend/blob/98734dd/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md#L79)
- SGLang Ascend 教程脚本默认 `DeepSeek-V4.1-Flash-1017-w4a8`：[deepseek_v4.1_flash.mdx#L224](https://github.com/sgl-project/sglang/blob/c014d31/docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx#L224)

`1017` 和 `1214` 是不同版本；模型卡说 1214 的总输出长度与 1017 “comparable”，但 comparable 不等于逐 token 相同。请确认两边 `MODEL_PATH` 指向同一个目录、同一量化格式。

### 6.4 两边 prompt encoder 是两套实现

- vLLM 使用原生 Python encoder：[vllm/tokenizers/deepseek_v41.py](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/tokenizers/deepseek_v41.py)
- SGLang 使用 deepseek-recipe：[sglang/srt/parser/deepseek_recipe_renderer.py](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/parser/deepseek_recipe_renderer.py)

对简单单轮文本、相同 thinking/effort，两边应基本一致；但如果有：

- system 消息
- tools / tool_choice
- 历史 assistant reasoning
- 图片 / 多模态
- `continue_final_message`
- `response_format`

渲染细节可能不同，进而影响模型思考长度。建议对比两边 `/tokenize` 的 prompt token 数和 prompt 末尾。

### 6.5 EOS / stop token 是否一致

该模型 `config.json` 中 `eos_token_id=1`。两边都按 tokenizer/config 的 EOS 处理。  
如果 vLLM 出现 `finish_reason=length` 且输出重复，才需要进一步怀疑 EOS/stop token 或 DSpark 的停止处理；否则它不是首要原因。

### 6.6 采样参数是否真正一致

两边默认 `temperature=1.0`、`top_p=1.0`。如果你们是单次 `temperature=1.0` 对比，**单条样本长度没有可比性**：vLLM 和 SGLang 的 RNG、采样路径、投机解码状态都不同。

建议：

- 用 `temperature=0` 做确定性对比；
- 或固定 seed 并跑多次，比较长度分布，而不是单条长度。

---

## 7. 最小复现实验

### 7.1 实验配置

两边都满足：

- 同一个 checkpoint，同一量化格式；
- `temperature=0`；
- `max_tokens=8192`（示例值，两边一致）；
- 关闭 DSpark / 投机解码；
- 开启 reasoning parser；
- 同一个请求体、同一 API 路径；
- 不传 tools / system，只保留一条 user 消息。

请求示例：

```json
{
  "model": "<同一个 served model name>",
  "messages": [{"role": "user", "content": "你的问题"}],
  "temperature": 0,
  "max_tokens": 8192
}
```

### 7.2 记录字段

两边都记录：

```json
{
  "finish_reason": "stop | length",
  "usage": {
    "completion_tokens": 0,
    "completion_tokens_details": {
      "reasoning_tokens": 0
    }
  },
  "content_length": 0,
  "reasoning_length": 0
}
```

并记录实际 prompt 的：

- `Reasoning Effort: N` 行；
- 末尾是 `<｜Assistant｜><think>` 还是 `<｜Assistant｜></think>`；
- prompt token 数。

### 7.3 结果解释

| 结果 | 解释 |
|---|---|
| 关 DSpark 后长度差消失 | DSpark / 采样路径问题 |
| SGLang `length`、vLLM `stop` | SGLang 被 `max_tokens`/上下文截断 |
| 总 token 接近、`content` 差 3 倍 | parser / 返回字段口径问题 |
| 总 token 3 倍、两边 `stop`、prompt 也一致 | 进入 checkpoint/量化、prompt encoder 或框架数值实现 |
| vLLM `length`、SGLang `stop` | vLLM 未停 / 生成过长，查 EOS/stop 或 DSpark |

---

## 8. 需要补充的现场数据

如果要给出确定根因，至少需要以下信息：

1. 两边完整启动命令（含 DSpark、reasoning parser、max-model-len/context-length、quantization、tokenizer-mode）；
2. 两边实际 `MODEL_PATH` 和量化格式；
3. 同一个请求的完整 JSON；
4. 两边响应的：
   - `finish_reason`
   - `usage.completion_tokens`
   - `usage.completion_tokens_details.reasoning_tokens`
   - `content` 前 100 字
   - `reasoning_content` / `reasoning` 前 100 字
5. 两边实际 prompt 前缀（尤其是 `Reasoning Effort: N` 行和末尾 `<think>`/`</think>`）；
6. `temperature`、`max_tokens`、`seed`、`ignore_eos` 的实际值。

---

## 9. 最终建议

1. **先做受控实验**：`temperature=0`、两边都关 DSpark、同一 checkpoint、同一 `max_tokens`。
2. **先看 `finish_reason`**：如果是 SGLang `length`，先对齐 `max_tokens`，不要继续怀疑模型默认值。
3. **再比较总 token**：如果总 token 接近但 `content` 差 3 倍，查 reasoning parser / 字段口径。
4. **如果总 token 真的 3 倍**：对比实际 prompt 的 `Reasoning Effort: N` 与末尾 `<think>`/`</think>`，确认 DSpark 状态、checkpoint/量化版本。
5. **如果 prompt、checkpoint、DSpark、temperature 全部一致仍然 3 倍**：这不是 thinking 默认值问题，应转向 vLLM/SGLang 的数值实现、EOS/stop 处理或 prompt encoder 细节，需要现场日志进一步定位。

---

## 10. 源码索引

| 主题 | 源码 |
|---|---|
| vLLM V4.1 tokenizer 默认 thinking | [vllm/tokenizers/deepseek_v41.py#L286-L306](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/tokenizers/deepseek_v41.py#L286-L306) |
| vLLM V4.1 renderer 调用 | [vllm/renderers/deepseek_v4.py#L118-L125](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/renderers/deepseek_v4.py#L118-L125) |
| vLLM Chat 请求参数构造 | [vllm/entrypoints/openai/chat_completion/protocol.py#L675-L697](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/entrypoints/openai/chat_completion/protocol.py#L675-L697) |
| vLLM chat max_tokens 默认上下文 | [vllm/entrypoints/serve/utils/api_utils.py#L231-L267](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/entrypoints/serve/utils/api_utils.py#L231-L267) |
| vLLM V4.1 parser 默认 thinking | [vllm/parser/deepseek_v4.py#L335-L341](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/parser/deepseek_v4.py#L335-L341) |
| vLLM V4.1 reasoning effort 映射 | [vllm/tokenizers/deepseek_v41_encoding.py#L159-L166](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/tokenizers/deepseek_v41_encoding.py#L159-L166) |
| vLLM V4.1 无 classic MTP，checkpoint 带 DSpark stages | [vllm/config/speculative.py#L932-L943](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/config/speculative.py#L932-L943) |
| vLLM DSpark 半自回归说明 | [vllm/v1/worker/gpu/spec_decode/dspark/speculator.py#L1-L28](https://github.com/vllm-project/vllm/blob/ac1fe14/vllm/v1/worker/gpu/spec_decode/dspark/speculator.py#L1-L28) |
| SGLang 默认 thinking=False | [sglang/srt/environ.py#L2361](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/environ.py#L2361) |
| SGLang `_thinking_requested` | [serving_chat.py#L5417-L5420](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/serving_chat.py#L5417-L5420) |
| SGLang thinking mode 选择 | [serving_chat.py#L3623-L3628](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/serving_chat.py#L3623-L3628) |
| SGLang 请求才会注入 thinking | [protocol.py#L1287-L1309](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/entrypoints/openai/protocol.py#L1287-L1309) |
| SGLang `max_new_tokens` 默认 128 | [sampling_params.py#L238](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/sampling/sampling_params.py#L238) |
| SGLang Rust server `default_max_new_tokens` | [rust_server/server.py#L370-L375](https://github.com/sgl-project/sglang/blob/c014d31/python/sglang/srt/rust_server/server.py#L370-L375) |
| SGLang DSpark 说明 | [DeepSeek-V4.1 cookbook#L279-L287](https://github.com/sgl-project/sglang/blob/c014d31/docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx#L279-L287) |
| SGLang Ascend DSpark 默认关闭 | [deepseek_v4.1_flash.mdx#L39](https://github.com/sgl-project/sglang/blob/c014d31/docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx#L39) |
| vLLM-Ascend 教程默认 DSpark | [DeepSeek-V4.1-Flash.md#L292](https://github.com/vllm-project/vllm-ascend/blob/98734dd/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md#L292) |
| vLLM-Ascend 教程推荐 1214-w4a8 | [DeepSeek-V4.1-Flash.md#L79](https://github.com/vllm-project/vllm-ascend/blob/98734dd/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md#L79) |
| SGLang Ascend 教程默认 1017-w4a8 | [deepseek_v4.1_flash.mdx#L224](https://github.com/sgl-project/sglang/blob/c014d31/docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx#L224) |
| 模型配置（eos_token_id=1） | [config.json](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/config.json) |
