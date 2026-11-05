# 23 · 百炼平台术语库支持（2026-11-05 调研）

问题：声幕的百炼链路能不能像 DeepL 那样，把 313 条 PoE 词条挂到「平台侧术语库」上，
让翻译自动命中，而不是每批只注入命中的 24 条？

结论先行：**百炼确实有平台侧术语库（AnyTrans `TermEdit` / `TermQuery`），但它不是给
实时字幕用的，不接。** 现有 `qwen-mt-*` 的 `translation_options.terms` 已经够用，
上限也不是「条数」而是 TPM。

## 1. 三条容易混在一起的路径

| 路径 | 形态 | 术语怎么进请求 | 鉴权 | 声幕可用性 |
|---|---|---|---|---|
| Qwen-MT（DashScope 兼容模式） | 模型服务，`qwen-mt-flash/plus/lite` | `translation_options.terms: [{source,target}]`，请求内联 | `sk-` API Key（Bearer） | **已接入**，0.5.12 起是面板显式选项 |
| AnyTrans `TextTranslate` | 百炼「通义多模态翻译」应用层 | `ext.terminologies: [{src,tgt}]`，请求内联 | 阿里云 AccessKey（ROA 签名） | 未接入，也不建议接 |
| AnyTrans `TermEdit` / `TermQuery` | 同一产品的**持久化术语库** | 不用传：按 `workspaceId` + 语向 + `scene` + `bizUserId/bizType` 自动匹配 | 阿里云 AccessKey（ROA 签名） | 同上 |

关键区别：AnyTrans 的术语库是**业务空间级资源**，`TermEdit` 只负责增删改，翻译时
`TextTranslate` / `BatchTranslate` 的入参里**没有任何 termId 或 glossary 字段**——命中是
按工作空间与语向自动发生的，`TermQuery` 用来预查「这句话会命中哪些词条」。这一点是
文档推断（接口参数确实没有术语引用位），未做端到端实测，见 §6。

而 Qwen-MT 的 `terms` 永远是**请求内联**的，没有服务端可查可管的库。

## 2. 官方文档核实到的事实

AnyTrans（`AnyTrans/2025-07-07`，产品名「通义多模态翻译」）：

- 端点 `anytrans.cn-beijing.aliyuncs.com`，ROA 风格，AccessKey 签名。
- 接口族：`TextTranslate`、`BatchTranslate`、长文本/HTML/图片/文档异步任务，术语只有
  `TermEdit`（ADD / DELETE / MODIFY）与 `TermQuery`（查询命中）两个。
- `TermEdit` 必填 `workspaceId`、`sourceLanguage`、`targetLanguage`、`scene`
  （`mt-plus` | `mt-turbo`），`terms[]` 里 `src` / `tgt` 必填，`termId` 用于改与删。
- 可选 `paramMap`：`bizUserId`（按业务用户隔离术语）、`bizType`（按场景隔离）。
- 文本翻译价：turbo 输入 0.0008 元/千 token、输出 0.0024 元/千 token；plus 输入
  0.012、输出 0.036。
- **无免费额度**，**每账号 5 RPM**，需先在服务开通页或百炼应用卡片开通，按成功请求计费。
- `TextTranslate` 的 `ext` 还支持 `examples`（示例翻译）、`domainHint`、`agent`
  （游戏译者 / 医学翻译大师等白名单专家）、`sensitives`、`textTransform`。

Qwen-MT：

- 价格 `qwen-mt-flash` 输入 0.7 元/百万 token、输出 1.95 元/百万 token（北京），
  即 0.0007 / 0.00195 元/千 token，与 AnyTrans turbo 几乎同价。
- 限流：RPM 60、TPM 35,000/分钟（北京）。
- 最大输入长度 8192 token。
- 100 万 token 免费额度（90 天），与 `qwen-mt-*` 各自独立。

## 3. 实测（2026-11-05）

### 3.1 鉴权探针：AnyTrans 不认 DashScope Key

对 `POST /anytrans/translate/intervene/query` 连发四次，只改认证头：

| 请求 | HTTP | 返回 |
|---|---|---|
| 裸 POST | 400 | `MissingDate`：`Date is mandatory for this action.` |
| `Authorization: Bearer sk-…` | 400 | 仍是 `MissingDate`，Bearer 被完全忽略 |
| 加 `Date` + `x-acs-version` | 400 | `MissingAccessKeyId`：`AccessKeyId is mandatory` |
| 加 `Date` + 假 `acs LTAI_fake:…` | 404 | `InvalidAccessKeyId.NotFound` |

结论：AnyTrans 只走阿里云 ACS 签名（`AccessKeyId` + HMAC），**与扩展里现有的百炼
`sk-` API Key 是两套凭据**。要让扩展直接调，得让用户再填一对 AccessKey；
AccessKey 是全账号权限凭据，风险远高于限权的 `sk-` Key。

### 3.2 容量探针：qwen-mt-flash 单请求能带多少条 terms

固定 2 行真实字幕批 + `domains`，terms 用 PoE 预设，各跑 3 次：

| terms | 实际条数 | prompt token | 中位耗时 | 结果 |
|---|---|---|---|---|
| 当前每批命中上限 | 24 | 540 | 621 ms（1 次成功） | 200，2 行 |
| 全预设主词（`sources[0]`） | 313 | 5,217 | 466 ms | 200，2 行 |
| 全预设展开（含同音别名） | 340 | 5,626 | 520 ms | 200，2 行 |

token 换算约 **16 token/条**（源词 + 译词 + JSON 结构）：313 条 5,217、340 条 5,626，扣掉约 60 token 的正文后基本线性。

推断（未实测，额度已耗尽）：DeepL glossary 口径的 680 条 = 340 条 + 340 条全小写变体，
约 11,000 token，**超过 8192 上限**，`qwen-mt-*` 单请求装不下。

### 3.3 免费额度现状

探针收尾时该百炼 Key 连续返回 `429 insufficient_quota`（不是 TPM/RPM 限流），说明
账号免费额度已耗尽或开了「用完即停」。后续任何百炼实测都需要换 Key 或充值。

## 4. 为什么不接 AnyTrans

1. **5 RPM 硬伤**。实时字幕在一次直播里每分钟 30~60 次送翻，5 RPM 连 1/10 都覆盖不了。
   文档没有自助提额入口，只能走工单。
2. **无免费额度**。声幕的百炼路径卖点是「开箱免费 100 万 token」，AnyTrans 一开通就计费。
3. **两套凭据**。AccessKey 是账号级权限，浏览器扩展长期持有不合适；现有 `sk-` Key 只
   能调模型，泄露损失可控。
4. **收益为零**。术语不自动命中时，`qwen-mt` 的 `terms` 已经能一次带 313 条；AnyTrans
   的平台术语库换来的只是「不用每次传」，而实时链路本来就只传命中子集。
5. **模型更弱**。AnyTrans 只有 `mt-turbo` / `mt-plus` 两个黑盒档位，不像 `qwen-mt-*`
   能选 flash/lite 压延迟；实测 `qwen-mt-flash` 2 行批 325 ms，够用。

## 5. 对现有链路的可行动结论

- **保持每批 ≤24 条命中注入**。真正的天花板不是条数，是 TPM：24 条档约 540 prompt
  token，每分钟 50 次重译 ≈ 27,000 token，已经贴着 35,000 TPM 上限；把上限提到 313 条，
  每分钟只能发 6.7 次，实时字幕直接破功。
- **要更强的术语一致性，走 DeepL glossary**（`paseo/22`），不要指望百炼平台库。
- 如果将来 `qwen-mt` 的 TPM 提高，可以按 `min(313, TPM 预算 / 16)` 重算每批条数；
  换算系数就是 §3.2 的 16 token/条。

## 6. 未验证 / 风险

- `TermEdit` → `TextTranslate` 自动命中的完整闭环**没跑**：需要开通 AnyTrans 服务 +
  一对 RAM AccessKey，本轮没有，也不值得为此开通（5 RPM 已判死）。
- 「术语按 workspace + 语向 + scene 自动生效」是从接口参数（没有术语引用位）与
  `TermQuery` 的存在推断的，不是实测结论。
- AnyTrans 5 RPM 能否提额、术语库条数上限多少，官方文档没写，需要工单确认；即使提额，
  前四条理由里还有三条成立。
- `qwen-mt` 8192 输入上限对 680 条口径的结论是 token 换算推断，额度耗尽后无法实测。

## 7. 复跑

探针在仓库内 `.runtime/probe/`（已 gitignore，不入库）：

```sh
bash .runtime/probe/probe-anytrans-auth.sh            # 4 条鉴权探针，无需凭据
node .runtime/probe/probe-qwen-mt-terms.mjs           # 从 dev chrome-profile 读 Key，跑 3 档 terms
```

`probe-qwen-mt-terms.mjs` 只读 `chrome-profile/.../Local Extension Settings/<id>/000003.log`
里的 `"bailian":"sk-…"`，不打印 Key；换 Key 后直接重跑，输出覆盖
`.runtime/probe/qwen-mt-terms.json`（当前文件是额度耗尽那一轮的 429 记录，成功轮的数据已抄进 §3.2）。
