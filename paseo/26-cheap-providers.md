# 便宜翻译后端选型：智谱免费档与腾讯 Hy-MT2（0.5.13）

起因：查百炼 Token Plan 的 Credits 折算时，有人怀疑 `qwen3.7-flash` 虽然标价低，但缓存命中不高、实际更贵。顺着这条线把「除本地模型外哪个翻译后端最便宜」核算了一遍，并新增两个服务商。

## 1. 结论

- 付费档最便宜的仍是百炼 `qwen3.7-flash`（0.2 / 0.8 元每百万 token），成本比 DeepSeek 低约 10 倍、比 DeepL 低两个数量级。
- 唯一更便宜的是 0 元档。本次接了两个：智谱 `glm-4.7-flash`（永久免费）与腾讯 `hy-mt2-lite`（0.3 / 1.2，比 `qwen-mt-flash` 再便宜约 40%）。
- 「qwen 缓存命中不高反而更贵」这个判断不成立，但观察本身是真的——命中率恒为 0 是结构性的，见 §3。

## 2. 成本对照

核算口径与真实每小时成本见 §3（依据控制台实测：平均单次 612 输入 / 17 输出 token，缓存命中 21.5%）。

| 后端 | 输入 / 输出（元/百万） | 备注 |
|---|---|---|
| Chrome 内置 / 本地 llama-server | 0 / 0 | 无需网络 |
| 智谱 `glm-4.7-flash` | 0 / 0 | 并发 1 |
| 百炼 `qwen3.7-flash` | 0.2 / 0.8 | 缓存命中 0.04；必须传 `enable_thinking: false` |
| 腾讯 `hy-mt2-lite` | 0.3 / 1.2 | 专用 MT，8K 上下文 |
| 百炼 `qwen-mt-flash` | 0.7 / 1.95 | 专用 MT 协议，禁 system |
| OpenAI `gpt-6-luna` | 0.67 / 3.33 | $0.1 / $0.5 |
| 智谱 `glm-5.3-flash` | 0.8 / 2.8 | 1M 上下文 |
| DeepSeek `deepseek-flash` | 1 / 4（闲）｜2 / 8（峰） | 缓存命中 0.1 / 0.2 |
| DeepL API Growth | $26/百万字符 | 按字符，不是 token |

价格核对日期 2026-11-06，来源：DeepSeek 官方定价页、OpenAI pricing、百炼模型价格、智谱 BigModel 免费模型页、TokenHub 模型价格。

这是一张**零重译的理想基线**，真实消耗见 §3。

## 3. 实测校准：控制台数据（2026-11-06）

百炼控制台 `qwen3.7-flash` 实时推理，单个会话窗口约 45 分钟（03:54–04:39），全部 API Key：

| 指标 | 数值 |
|---|---|
| 调用总次数 | 1,350 次 |
| 输入 tokens | 823.53K |
| 输出 tokens | 22.99K |
| 缓存命中 | 177.15K（命中率 21.51%）|
| 平均单次输入 / 输出 | **612.29 / 17.09** |
| 峰值调用 | 约 60 次/分钟，均值约 30 次/分钟 |
| 失败 | 6 次（全 4xx，占 0.44%）|
| 100 万免费额度 | **约 36–40 分钟见底** |

三个关键数字，和之前的估算都不一样：

1. **输入是全成本，输出几乎免费**。612 : 17 ≈ **36 : 1**，输出只占总费用的 5%。之前按 9:1 写的表全部偏高。
2. **每次请求 612 token，其中固定开销占大头**。system prompt 实测约 360 token（按 646 字符 / 1.79 字符每 token 反推，比早先估的 300 高）+ context 约 120 token，合计约 480 token，占单次输入的 **78%**；真正要翻的原文只有约 130 token。2026-11-06 已按 §4.1 瘦身到**单次输入**（system + 全部 user payload）约 391 token。
3. **缓存不是 0**，命中 21.51%（见 §4）。

按此口径重算真实每小时成本（1.13 百万 token/小时，含 21.5% 缓存命中）：

| 后端 | 每小时 | 每月 8h×30 |
|---|---:|---:|
| 智谱 `glm-4.7-flash` | ¥0 | ¥0（受并发 1 与限流约束）|
| 百炼 `qwen3.7-flash` | ¥0.21 | ¥50 |
| 腾讯 `hy-mt2-lite` | ¥0.37 | ¥88 |
| OpenAI `gpt-6-luna` | ¥0.70 | ¥168 |
| 智谱 `glm-5.3-flash` | ¥0.83 | ¥200 |
| DeepSeek `deepseek-flash` 闲时 / 高峰 | ¥1.01 / ¥2.02 | ¥242 / ¥485 |
| DeepL API Growth | ≈ ¥850 | 不适合本场景（按字符重复计费，重译会再收一遍）|

结论：

- 免费额度对实时字幕的续航是 **36–40 分钟/模型**，理论 53 分钟；`paseo/20` 里「6 个模型轮换合计 600 万」实际只能撑 **约 3.6 小时**。
- **换模型不是省钱杠杆**：最便宜的付费档与免费档只差 ¥0.21/小时。真正的杠杆是请求次数（每行被重翻 5~6 次）和那 420 token 的固定开销。
- 已据此把带 Key 档的重译节流从 24 字符 / 1200 ms 收到 **40 字符 / 3000 ms**（`TRANSLATION_RETRANSLATE_PAID_MIN_NEW_CHARS` / `_PAID_MIN_INTERVAL_MS`），预期请求数从 30 次/分降到 12~15 次/分、成本降到 ¥0.10/小时左右。**这个降幅是估算，需真机复测**。

## 4. 缓存实测：命中 21.5%，但救不了大头

原先按文档推断「百炼两种缓存都要求相同前缀 ≥ 1024 token，我们 prompt 只有约 300 token，命中率恒为 0」——**这个推断被实测推翻**：控制台显示 177.15K 命中、命中率 21.51%，命中价 0.04 元是生效的。

命中曲线的形状也说明问题：会话开头冲到 48%，随后衰减到 15% 左右。合理推测是每次请求的相同前缀（system prompt + 同一批上下文）先被复用，随行文推进、context 窗口滑动，可复用前缀变短，命中率下降。

注意：可复用前缀实际只有 `SYSTEM_PROMPT` + `domain`，`context` 与 `glossary` 在同一批重译窗口内都稳定、跨批都变化，所以「调整 JSON 键顺序让 context 排在 glossary 前面」不会带来可测量的命中率收益，别再当优化项算进成本表。

## 4.1 prompt 与 context 瘦身实测（2026-11-06）

改法：`SYSTEM_PROMPT` 646 → 487 字符（9 条规则压到 8 条：删死的 `partial` 规则、去掉同义反复词，语义一条不删）；`DEFAULT_CONTEXT_LINES` 4 → 2，单行英文保留**尾部** 160 字符（承接的是句尾不是句首）、译文尾部 100，整个 context 预算 300 字符，译文为空的行不输出 `translation` 键；`buildTranslationRequestBody` / `translateTexts` 的 `partial` 参数与 `PARTIAL_INSTRUCTION` 一并删除。

离线 A/B：`WIuIdulr-K0.en.vtt` 30:45–32:45 的真实 PoE 字幕行、2 行一批、24 批，`qwen3.7-flash`（`enable_thinking: false`），三组为旧 prompt+旧 context / 新 prompt+旧 context / 新 prompt+新 context。

下表 `prompt token/批` = 百炼 `usage.prompt_tokens`，即**含 system 与整个 user JSON** 的全部输入；`总 token/批` = prompt + completion。别把它与 §3 里「system prompt 单独约 360 token」混在一起看。

| 变体 | 解析失败 | 空译 | 英文泄露 | prompt token/批 | 总 token/批 |
|---|---:|---:|---:|---:|---:|
| 旧 prompt + 旧 context | 1/24 | 0 | 0 | 521 | 540 |
| 新 prompt + 旧 context | 2/24 | 0 | 0 | 435 | 455 |
| 新 prompt + 新 context | 0/24 | 0 | 0 | **391** | **411** |

- token 降 **24%**；解析失败全是模型漏译一行（返回 1 条而非 2 条，落到 `count_mismatch` 拆半重试），分布 1/2/0 属随机，不是回归。
- 延迟无可用信号（p50 633 / 788 / 727 ms，网络抖动大于差异），与「延迟由输出字数决定」的旧结论一致，不作为判据。
- context 收缩的专门风险测（代词/省略主语承接，6 组三行对话）：4 行 480 与 2 行预算两组译文无实质差异，`they` / `it` / `the second one` / `that part` 全部正确还原。
- 探针：`.runtime/probe/probe-prompt-ab.mjs`、`.runtime/probe/probe-context-pronoun.mjs`，原始数据 `.runtime/probe/prompt-ab.json`。
- context 改动在真实字幕流上的量化（1017 个滑动窗口，中文长度按词数估算）：旧 4 行 / 480 平均 **254 字符**，新 2 行 / 300 预算平均 **127 字符（-50%）**；新逻辑 1016 个窗口保留满 2 行、仅 1 个只有 1 行、没有空窗口——说明 2 行 + 300 预算对真实字幕不紧。
- 未测：三家新后端（智谱/腾讯）没跑同一套 A/B；`you know` 这类口头禅规则 2 仍未覆盖（三组都把它译了出来），要治得在规则 2 举例里补英文口头禅，属下一轮。

但即使命中 21.5%，它也只省下约 16% 的钱：

| 项 | 占输入 | 单价 | 贡献 |
|---|---|---|---|
| 未命中输入 | 78.5% | 0.2 | 0.157 元/百万 |
| 命中输入 | 21.5% | 0.04 | 0.009 元/百万 |
| 输出 | — | 0.8 | 0.022 元/百万 |

所以钱主要花在「把 420 token 的固定开销每 1.2 秒重发一次」，而不是花在单价上。这也解释了为什么当初会感觉「qwen 缓存命中不高所以更贵」：贵的是重复发送，不是模型。

另外，`qwen3.7-flash` 默认开思考，不传 `enable_thinking: false` 时 reasoning 能到上万字符、输出 3000+ token，按 0.8 的输出价折算会直接把成本拉高一个数量级——面板已强制关闭，手工调 API 时要记得。

## 5. 事实核对：腾讯「永久免费 Lite」不成立

原本打算接 `hy-lite`（旧混元平台标称永久免费），核对后放弃：

- TokenHub 语言模型调用概览（`product/1823/130079`）的 model 清单里**没有** `hy-lite` / `hunyuan-lite`，只有 Hy4 / Hy4 preview / Hy3 / Hy-MT2-Pro·Plus·Lite / Hy-Role。
- 「混元 Lite 永久免费」属于旧混元平台 `api.hunyuan.cloud.tencent.com/v1`；旧模型自 2026-06-22 起下线迁移，老控制台 9 月 30 日下线，对话 API 文档标注预下线 2026-12-21。
- TokenHub 新人免费体验包（`product/1823/130053`）的口径是「所有语言模型各 100 万 token、有效期 1 年、每模型限领一次」，活动截至 2026-12-31。这是 100 万 token 一次性额度，不是永久免费。

因此腾讯侧选在售的 `hy-mt2-lite`：1.8B 专用翻译模型，33 语种，8K 上下文，OpenAI Chat Completions 协议，无思考开关。

智谱侧证据完整：`glm-4.7-flash` 在 BigModel 免费模型目录内，输入/输出/缓存全免费，200K 上下文，官方写明免费模型并发上限 1。

## 6. 改了什么

- `extension/lib/translation-api.js`：`TRANSLATION_PROVIDERS` 新增 `zhipu`（`glm-4.7-flash`，`disableThinking: true`）与 `hunyuan`（`hy-mt2-lite`，`disableThinking: false`）。
  - 智谱关思考走 `thinking: { type: "disabled" }`，正好是 `thinkingOffFields` 的默认分支，无需新协议。
  - 混元 MT 不认 `thinking` 字段，故不注入，避免未知参数被拒。
- `extension/popup/popup.html`：服务商下拉新增两项（百炼之后、DeepL 之前）。
- `extension/_locales/{zh_CN,zh_TW,en}/messages.json`：`provider_zhipu`、`provider_hunyuan`。
- 测试：`tests/caption-utils.test.js`、`tests/translation-api.test.js`、`tests/service-worker.integration.test.js` 的 provider 键集合断言同步；`tests/translation-api.test.js` 新增一例守两个 preset 的 baseUrl / model / 思考字段。

## 7. 验证

`pnpm run verify`：`node --check` 94/94、eslint、tsc、326 pass / 1 skip 全过。

端点探针（无 Key，2026-11-06，证明域名与路径存在）：

| 端点 | 结果 |
|---|---|
| `https://open.bigmodel.cn/api/paas/v4/chat/completions` | 401，`code 1001 Header中未收到Authorization参数` |
| `https://tokenhub.tencentmaas.com/v1/chat/completions` | 401，`code 401002 The API Key does not exist`，并回指 `console.cloud.tencent.com/tokenhub/apikey` |

## 8. 未验证 / 下一步

- **真实 Key 下的行为全未验证**：两个模型的按行对齐稳定性、`hy-mt2-lite` 是否逐行返回、429 频率、首字延迟、中文质量。
- **并发冲突未处理**：智谱免费档并发 1，而现有链路是 `TRANSLATION_LINE_CONCURRENCY = 2` 加限流后的 `wakeTimer` 补发。按用户决定「先实测再说」，本次不改链路。
- 建议的真机验证顺序：先 `hunyuan`（付费但便宜，可压测并发），再 `zhipu`（免费档，重点观察 429 与排队延迟）。若 429 明显，再在 scheduler 加 per-provider 并发上限。
- **重译节流已收紧**：2026-11-06 从 24 字符 / 1200 ms 改为 40 字符 / 3000 ms（`TRANSLATION_RETRANSLATE_PAID_MIN_NEW_CHARS` / `_PAID_MIN_INTERVAL_MS`），依据是 §3 的 30 次/分钟、输入 612 token/次。预期请求数降到 12~15 次/分、成本降到 ¥0.10/小时左右，**降幅是估算**，需跑 120 s 真机确认译文完整度与首中文延迟不掉。
