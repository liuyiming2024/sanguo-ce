# 三国策 · 官渡

建安五年豫兖战线栅格沙盘：章回叙事 + 144×108 确定性栅格 + 率式界面 + 城池布阵双时钟 + 本机三席存档 + 零预算联机地基。纯静态 Pages，**无构建步骤**。

- 在线试玩：<https://liuyiming2024.github.io/sanguo-ce/>
- 刊行记 / 发布页：<https://liuyiming2024.github.io/sanguo-ce/release.html>
- 传帖台 / 军令帖短号中转：<https://liuyiming2024.github.io/sanguo-ce/bridge.html>

> 版本号只在 `src/version.js` 的 `VERSION`（升版本只改那一行），大版本号保持 `0`；`config/campaign.json` 是唯一配置源，不含版本号。

## 运行与校验

```bash
npm test                 # 以当期输出为准
npm run check            # 地图/连通性/导航/指纹/旬循环/简算/镜像/包体/分包/画布/署名
npm run smoke            # 本地服务 + 真 Chromium 烟测
npm run sync:mp          # 改了 src/ 或 config/ 后刷新小程序逻辑层镜像
npm run bundle           # 主包 / 分包 / sheet / 底稿 / 阈值核算
npm run assets:plan      # 分包方案护栏
npm run logic:slice      # 纯 Node 双时钟复验
node scripts/longrun.mjs         # 可选：200 旬纯逻辑长局对演
node scripts/strategy-sim.mjs    # 可选：四策略对演
```

入口 HTML 与 `main.js` 靠 `VERSION` 打缓存指纹，其余靠短缓存 + 升级时一次强制刷新。

## 目录

| 路径 | 职责 |
|---|---|
| `config/campaign.json` | 唯一配置源（日历、势力、兵种、地形、城内网格、调色板） |
| `src/version.js` | 全库唯一版本常量 |
| `src/map-data.js` / `terrain.js` / `pathfind.js` | 经纬度锚点、确定性栅格、8 向 A* 与连通自检 |
| `src/campaign.js` / `economy.js` / `ai.js` | 纯逻辑策略层：回合、产出、命令、AI、战斗回写 |
| `src/platform/` | 薄适配层：storage / input / canvas / 视口与命中 |
| `src/save-slots.js` | 甲乙丙三席存档、覆盖前备份、坏档回退 |
| `miniprogram/logic/` | 生成镜像（勿手改），`pages/slice/` 与 `pages/canvas/` 两皮消费 |
| `scripts/` / `tests/` | 包体核算、分包方案、格网与画布链路回归 |

完整清单见 `docs/版本沿革与实测记录.md` 中的「目录」一节。

## 当前验证实数（锚点）

当期实测：**276 单测 / 35 文件全过**（`node --test tests/*.mjs` 口径），四策略对演走 `node scripts/strategy-sim.mjs`，逻辑层镜像刷新走 `npm run sync:mp`。八向素材落在 `assets/units/trooper.json` 与 `trooper-sheet.png`，由 manifest 按朝向换帧。各版本段里的数字都是当时快照，不是错，按各自版本读。

全库严格零 Math.random 不成立；零随机只收紧到策略 / 战斗层零位图、零墙钟、零随机。

### 当前结构补记

v0.9.4 典籍与 C1 相关模块：`src/economy.js`（旬计簿与断粮减产）、`src/atlas.js`（典籍总揽）、`config/historica.json`（史料配置），与 `src/campaign.js`、`src/ai.js`、`src/field-resolve.js` 同属纯逻辑层。可交互格网由 `src/platform/mini-map.js` 的 `resolveMiniMapHit` 与视口相机承接，小程序侧镜像同步消费。

## 边界（不是待修的 bug）


- 八向是 8 张离散帧最近邻量化，不是连续插值或 58° 斜俯视几何投影。
- 步态由 `build_units.py` 几何派生，不是手绘逐帧；小缩放走 `drawTiny()` 轮廓档。
- 小程序「最小可玩切片」只验逻辑层与零位图格网，皮、位图分包、真机 ESM 转译未启动。
- P4 真分包未启用：webp 压缩方案已实测，但端侧解码与皮重写未真机验证。
- `supabase/` 是零预算联机地基；本机存档与 `supabase/` 是两条线，别混读。
- 刚体旋转投影不是本库的八向实现方式，八向仍是 8 张离散帧最近邻量化；纯静态 Pages 无构建链，产物即仓库内容。
- 战线推进（本轮边界再处理）：无人值守战斗由简算层收口，城池会易主，旧的「城数纹丝不动 / 没有自然终局」边界已不成立。
- 长局系数由 200 旬对演与四策略对演定标，未经真人连续 100 旬以上对局。

各版本段里的「验证 N 项 / 边界」都是当时快照，按各自版本读，**不要抄进当前清单**；当期实数见 `docs/版本沿革与实测记录.md` 顶部锚点。

## 参考口径

率土之滨（土地等级与产出、连地铺路、行军时间、兵力兼作 HP、SLG 时间队列）与三国策（内政/战斗两阶段、士气、军粮与鼓舞、兵种相克）：本库取两者的**结构**，不复制数值。

## 延伸阅读

- `docs/版本沿革与实测记录.md`：原 README 全文（约 3.9 万字），含 v0.1.0–v0.9.4 全部版本日志、逐轮实测数字与当时边界。
- `docs/小程序军令帖验证说明.md`：切片与包体验证说明。

## 许可

源码保留所有权利，见 [LICENSE](LICENSE)。本仓库为个人作品，不提供复刻与二次部署指南。
