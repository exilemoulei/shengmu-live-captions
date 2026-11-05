# 24 · 百炼 ASR 断句与延迟（0.5.13 起）

本文解决一件事：**为什么百炼（fun-asr-realtime）的句子比本地 WhisperLiveKit 长那么多，中文为什么晚出，调到什么值**。

## 1. 现象

用户报告（PoE 直播、演讲者快语速）：百炼识别的一句话能横跨十几秒，中文要等 5 秒以上才出现，语速一快译文长到三行以上把浮层撑满；同一页面切回本地 WhisperLiveKit 就没有这个问题。

## 2. 事实链（读代码 + 官方文档 + 探针）

- `extension/lib/asr-sessions.js` 的 `bailianRunTask` 原来只传 `format / sample_rate / language_hints / heartbeat`，**没有任何断句参数**。
- fun-asr-realtime 的 `max_sentence_silence`（VAD 断句静音阈值）**默认 1300 ms**，范围 `[200, 6000]`。参考：[Fun-ASR-Realtime Python SDK](https://help.aliyun.com/zh/model-studio/fun-asr-realtime-python-sdk)。
- fun-asr-realtime 是 LLM 类 ASR：**interim（未定稿）是流式的**。2026-11-06 探针逐帧打印（12 s 样本、`WS_URL` 通用域、`language_hints: ["en"]`）：首个非空 `result-generated` 在音频 0.52 s，其后约每 0.7~0.9 s 一帧；`payload.output.text` 与 `payload.output.sentence.text` 都是整句累计文本；`sentence_end: true` 只在整句结束时出现一次，且带 `stash` 字段。
- 扩展里只有 final 行会被翻译（`buffer_transcription` 只进英文槽，0.5.8 起已删除 buffer 送翻）。所以**中文的等待时间 = 句子长度 + 翻译耗时**，与 interim 流式无关。
- 服务端 final 本身几乎不额外延迟：同一音频对照，`sentence_end` 事件在音频结束的同一时刻到达（探针里看到的 5~6 秒 lag 全是探针自身 `setInterval` 发送漂移，实测 `drift` 最大 3.9 秒、`bufferedAmount` 峰值只有一帧 3200 B，说明不是网络积压）。

## 3. 实测：不同 `max_sentence_silence`

样本 `test-assets/quality-samples/WIuIdulr-K0-poe-30m45-32m45.wav`（16 kHz 单声道，取前 60 秒，PoE 采访，语速偏快），`language_hints: ["en"]`，region cn，每组一次：

| `max_sentence_silence` | 句数 | 句长中位 | 最长句 | 最短句 |
|---|---|---|---|---|
| 不传（默认 1300） | 3 | 21.8 s | 25.9 s | 10.7 s |
| 500 | 3 | 21.7 s | 25.9 s | 10.6 s |
| 400 | 5 | 7.7 s | 21.7 s | 2.6 s |
| 300 | 5 | 7.7 s | 21.7 s | 2.6 s |
| 200 | 5 | 7.6 s | 21.7 s | 2.6 s |
| 200 + `semantic_punctuation_enabled: false` | 5 | 7.6 s | 21.7 s | 2.6 s |
| 200 + `multi_threshold_mode_enabled: true` | 5 | 7.6 s | 21.7 s | 2.6 s |

结论：

1. **默认值 1300 就是长句的直接原因**。这段采访的句间停顿约 400~500 ms，1300 抓不到，句子一路攒到 10~26 秒。
2. 500 ms 与默认完全一致、400 ms 立刻变 5 句：阈值与说话人的停顿分布强相关，**不能只看「业界常用值」**。
3. 200 / 300 / 400 结果完全相同，取 **300**（离下限 200 有余量，比 400 更能跨过停顿略长的说话人）。
4. `multi_threshold_mode_enabled`（官方称「防止 VAD 断句切割过长」）与 `semantic_punctuation_enabled`（paraformer 系列参数）在本模型上**实测零差异**，不进代码。
5. 剩下的 21.7 秒那句（27.15–48.83 s）是 83 词一口气连读，段内**没有 200 ms 以上的静音**，任何阈值都切不开。**只靠参数无法根治连读长句**。

## 4. 改动

- `extension/lib/asr-sessions.js`：新增 `BAILIAN_MAX_SENTENCE_SILENCE = 300`，`bailianRunTask` 的 `parameters` 传 `max_sentence_silence`。
- `tests/asr-sessions.test.js`：断言 run-task 帧带 300 与 `heartbeat: true`。
- 浮层、翻译链路、历史全部不动。

## 5. 质量差距（2026-11-06 用户判定「暂缓百炼，先用本地」）

用户对比体感结论：百炼链路整体比本地 WhisperLiveKit 明显差。真机 120 s 端到端样本没跑完（起采集后用户直接叫停），下面两条是代码事实、不是 A/B 结论：

1. **翻译侧不是同一条链路**。面板里百炼默认 `qwen-mt-flash` 走 `qwen-mt` 专用协议，该协议**禁发 system 消息**，`lib/translation-api.js` 的规则 2（删语气词/结巴/自我打断）、规则 5（相邻片段衔接）、规则 6（承接 context）与术语匹配全部失效，也没有 `context` 字段。本地 llama-server 走完整 prompt + context + 术语库。
2. **切分单元差一个数量级**。fun-asr 按语义边界 + 静音断句，一句可到 20 s；WLK 的 local agreement 每 1~3 s 一行。翻译单元越大，中文越晚、越成段、越容易与上一句错位，浮层也越容易满格。

如果以后重启百炼：翻译侧换 `qwen3.7-flash`（完整 prompt + context，代价 1.0~1.4 s/批），并把 §3 的 `max_sentence_silence: 300` 保留；真正的延迟根治仍是 §5 的客户端定时 flush。

## 6. 仍未做

- **客户端定时 flush**：把持续超过 N 秒 / 累计超过 N 字的 interim 文本切成正式行送翻，`sentence_end` 到达时用最终文本替换该行而不是追加。这是连读段的唯一根治办法，也是把中文延迟从「等整句」压到「3~5 秒」的唯一路径。代价：未定稿文本会被翻译，`sentence_end` 后需要一次重译，翻译请求数与 token 都会上升。
- **真机验收**：本表是探针数据（Node 直连 DashScope），尚未在扩展里跑 120 s 真机口径（首中文 p50、`overlayStale`、缺译）。

## 7. 复跑方法

探针在 `.runtime/probe/probe-bailian-segmentation.mjs`（运行时目录，不入库；丢失可按本文 §2/§3 重写，约 120 行）：

```sh
export DASHSCOPE_API_KEY=...   # 或从业务空间导出的 csv 里取 apiKey 一行（新 Key 形如 sk-...-. 117 字符，用 sk-[A-Za-z0-9]{20,} 正则抓会漏）
node .runtime/probe/probe-bailian-segmentation.mjs \
  test-assets/quality-samples/WIuIdulr-K0-poe-30m45-32m45.wav 60 '{"max_sentence_silence":300}'
# 可选：WS_URL=wss://<WorkspaceId>.cn-beijing.maas.aliyuncs.com/api-ws/v1/inference
# 第 4 个参数换模型名，例如 paraformer-realtime-v2
```

- 业务空间专属域名（`wss://<WorkspaceId>.cn-beijing.maas.aliyuncs.com/api-ws/v1/inference`）与通用域名在这份样本上**没有可测出差异**，代码仍用通用域名。
- paraformer-realtime-v2 对照：默认参数下 60 秒音频合成 **1 句 59.98 秒**；传 `max_sentence_silence: 400` 才碎成 8 句（中位 8.0 秒），但识别质量明显下降（`minion bills`、`cepptors`、`ymana`）且出现 `Like.` / `Half attack.` 这类碎片。**不作为默认模型**。
- 探针的 `lag` 字段会把自身定时器漂移算进去，判延迟要看 `sendLag`/`drift`，不要直接读 `lag`。
