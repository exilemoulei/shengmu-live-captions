# 25 · 回看时保住双行（0.5.14）

## 1. 现象

「双行」模式下，字幕框平时是两行（上一句中文 + 当前句中文）。指针停在字幕上滚轮上滑、展开历史面板的
那一刻，上一句凭空消失，字幕框从两行塌成一行；滚回最底部又恢复。

## 2. 根因

`extension/content/content-overlay.js` 的 `render()` 把上一句的显示条件写成了
`settings.displayMode === "dual" && scrollBack === 0`。0.4.1 这样做是为了避免回看时
「上一句译文」与「历史面板最新一行」重复，代价是整个回看手势期间浮层换了一副样子。

## 3. 改法

| 位置 | 改动 |
|---|---|
| `render()` | 上一句槽只看 `displayMode === "dual"`，不再看 `scrollBack`；展开期间照常显示 |
| `scrollbackEntries()` | 先按 `caption.lineId` 排除实时行，再按**译文文本**排除字幕框已印出的槽：当前槽（`caption.translation`，可能是 stale 的上一句）与 dual 的上一句槽（`previousTranslation`） |
| `OVERLAY_VERSION` | 11 → 14（已注入页面必须重建才能拿到新行为；12 是首版，真机发现漏排除；13 修排除；14 是上句槽换样式） |

排除的必要性：下方字幕框既然保留上一句，面板再把它列在最底行就是同一句上下各印一次。
排除后读起来是连续的——字幕框两句，往上接着面板更早的行。

`chinese` / `english` 模式没有上一句槽，只排除当前槽；`bilingual` 的上一句槽本来就不显示，
同样只排除当前槽。可用行数因此按模式差一行，`maxScrollBack()` 用的是同一口径，不会出现
「滚到顶却少一行」的错位。

### 首版为什么失败（按 id 匹配的陷阱）

首版（`OVERLAY_VERSION` 12）只按行 id 判「实时行」，再拿 `previousTranslation()` 的文本从尾部
连续匹配一行。真机（dev 浏览器 9223 + 本地 WLK）一上滚，面板里两条与字幕框完全重复：

- 翻译有 1~3 s 延迟，**当前槽显示的是 stale 的上一句**（`displayCaption.translation` 还是上一句），
  而 `displayCaption.lineId` 已指向正在翻的新行，该行还不在 `historyLog` 里或尚无译文；
- 于是「尾行 id === 实时行 id」不成立，当前槽那行没被排除；
- `while` 又在第一行就不匹配（尾行是上句，`previousTranslation()` 这时返回的是更早一句），
  一行都排除不掉。

结论：面板要排除的不是「某几行」，而是「字幕框此刻印出的译文」，所以判据必须是译文文本集合，
而不是 id + 位置。

### 展开时上句槽的行样式

面板展开后，上句槽紧贴面板底部，而面板行是近白 100%、0.6 字号，上句槽却是 `rgb(203 213 225 / 0.88)`、
0.8 字号——同一列文字里突兀地暗一档、大一号。所以展开期间给 `.caption-shell` 挂 `.history-open`，
`.caption-shell.history-open .prev-translation` 切到与 `.history-translation` 同字号（`clamp(12px, 0.6×, 30px)`）、
同色（`#f1f5f9`）、同行高（1.4）。面板一关立即回到 0.8 / 88% 的「上一句」层级。

class 由 `syncHistoryOpenClass()` 在 `renderScrollback()` 的两个出口切换，不依赖下一帧字幕广播。

## 4. 验证

无头 Chrome 13 项断言（`.runtime/probe/probe-scrollback-dual.mjs`，注入浮层后用合成
`pointermove` + `wheel` 开面板，读 Shadow DOM）：

- 面板关闭时上一句 = 第三句中文；
- 上滚一格：面板打开，上一句仍是第三句中文，面板行 = `l2`（`l4` 实时行与 `l3` 上一句都被排除）；
- 再上滚一格：面板行 = `l1, l2`；
- 展开期间推入新行：上一句跟着变第四句中文，面板行 = `l2, l3`；
- 下滚两格：面板关闭，字幕框 `第四句中文 / 第五句中文`；
- **stale 场景**（`displayCaption` 已指向未译的 `l5`，译文槽仍是第四句中文）：字幕框两句不变，
  面板行 = `l2`，高度不变；
- 展开时上句槽的 `fontSize` / `color` / `lineHeight` 与 `.history-translation` 完全相等，关闭后字号回到 0.8 档；
- 切 `chinese` 模式：面板保留最新已完成行，无上一句槽。

`pnpm run verify`、`pnpm run smoke` 同轮通过。

真机（dev 浏览器 9223 + YouTube 直播 + 本地 WLK）复验（`.runtime/probe/observe-dual-live.mjs`）：

| 状态 | 上句槽 computed style | `.history-translation` |
|---|---|---|
| 面板展开 | `20.4px / rgb(241,245,249) / 28.56px / 600` | 同左 |
| 面板关闭 | `27.2px / rgba(203,213,225,0.88) / 36.4px / 600` | — |

面板 6 行时最底行与字幕框上句仍不重复；截图 `.runtime/probe/dual-open.png`。

## 5. 红线

1. 回看期间不得为了「样式一致」去改面板布局（位置、高度、行数上限都不动），只改面板起始行。
2. `scrollbackEntries()` 的排除必须按**字幕框已印出的译文**判定，并同时覆盖实时行、当前槽
   （可能是 stale 的上一句）与 dual 的上一句槽；禁回退成「按 id 排除尾行 + 尾部连续匹配」。
3. 改这块行为必须同时升 `OVERLAY_VERSION`，否则已注入的旧实例会继续跑旧逻辑。
4. 展开时的样式统一只作用于上句槽（`.history-open .prev-translation`），禁顺手改当前句与面板行；
   面板一关必须回到原来的「上一句」层级。
5. 验收必须包含 stale 场景：译文槽正显示上一句、`displayCaption.lineId` 已指向新行，
   否则按 id 匹配的漏排除在探针里看不出来。
