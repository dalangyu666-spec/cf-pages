---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: fd8f695af6129eb231accbeffed4c292_ac55bfbef30511f189f7525400f8a581
    ReservedCode1: ss1wFTc2xSEvnJEHWY8uXsiqwmsarYsHki0j/sGRr+Aa6RWyt21PlIldR20DpwexKX5LlJdsAGlLhOuGIQG4EygTnGiw+0YcH0NisMLLyKK8OowfBE93Jd9BfGbEGByem+z4HGbho14NHHXvcxGApZbKP1kVficcw/yjlGiFmI993/Jw8muu2eBBCXA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: fd8f695af6129eb231accbeffed4c292_ac55bfbef30511f189f7525400f8a581
    ReservedCode2: ss1wFTc2xSEvnJEHWY8uXsiqwmsarYsHki0j/sGRr+Aa6RWyt21PlIldR20DpwexKX5LlJdsAGlLhOuGIQG4EygTnGiw+0YcH0NisMLLyKK8OowfBE93Jd9BfGbEGByem+z4HGbho14NHHXvcxGApZbKP1kVficcw/yjlGiFmI993/Jw8muu2eBBCXA=
---

# 灯下深渊 · 静态站点与发布仓库

本仓库同时承担两件事：**网页版（Cloudflare Pages 静态站点）** 与 **安卓应用内更新的分发源（version.json + APK）**。纯静态资源，仓库内无构建步骤、无需 Node 环境。

- 线上地址：`https://www.dalangyu.top`
- 默认域名：`https://cf-pages-9is.pages.dev`
- 仓库：`https://github.com/dalangyu666-spec/cf-pages`（分支 `main`）
- 当前版本：**v2.5**（versionCode `17` / versionName `2.5`，发布于 2026-12-20）

## 目录结构

```
cf-pages/                          ← git 仓库根
├── index.html                    # 网页版主文件（单文件游戏，含全部 HTML/CSS/JS 与内嵌插画、图标）
├── bgm.mp3                       # 唯一 BGM《灯下深渊》
├── version.json                  # 应用内更新清单，客户端启动 2.5 秒后拉取
├── apk/dxsy.apk                  # 安卓安装包（ASCII 路径，供下载）
├── _headers                      # Cloudflare Pages 响应头与缓存策略
├── .gitignore
├── README.md                     # 本文件
└── 灯下深渊 发布与更新教程.md      # 完整教程：发版、验证、排错
```

## 文件清单（v2.5 实测）

| 文件 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- |
| `index.html` | 网页版主文件（含全部 HTML/CSS/JS + 4 张场景插画 + 9 枚图标） | 1,263,939 字节 | `7F0B69F57F400C0535AF26FB398F031BAB3183E7A9BD184D5467BDA5DCA1DFD0` |
| `bgm.mp3` | 唯一 BGM《灯下深渊》，80 kbps，全局单曲循环 | 2,646,870 字节 | `FA4A94DC0736F3EBAB56A7872354CEB7AB666D08665D7AE91BDAB5F98813922B` |
| `version.json` | 应用内更新清单（versionCode / apkUrl / size / sha256 / notes） | 921 字节 | `5CF239BEAE20D5E8B0F2BFE090CE49FC5E4DF19AC8C1D4F721A1A6DC599EA7C8` |
| `apk/dxsy.apk` | 安卓安装包（v2.5 = versionCode 17） | 3,650,970 字节 | `1BA71B78730ED4614830C83FF62159AED21D2331196DB860DB611C88A54CF96E` |
| `_headers` | Cloudflare Pages 响应头与缓存策略 | 2,130 字节 | `5E494406D77C3265E9820FC2E60C176FCD0EB3A9BAE40C18B54B5F5A95EAADBB` |

> `index.html` 由开发机 `src\build_html.py` 生成，与 `output\灯下深渊.html`、`src\index.html` 三处字节一致；本表 hash 可用于快速核对线上文件是否被 CDN 篡改或缓存。

## v2.5 更新亮点

- **灯火实时光影**：按灯火比例切换光影档位——灯火充足时场景更亮、视野更广（缩放更小）；灯火偏低时画面变暗收窄、边缘泛红；灯火将熄时暗红光影持续脉动
- **献祭台**：层主战前出现祭台，可献祭生命（生命 -25%，层主生命 -12%）、理智（理智 -16，层主攻击 -18%）、灯火（灯火 -30%，层主生命 -12% 且灼烧 3 回合）三选一，也可不献祭直接迎战
- **战前体验修复**：在祭台/迎战界面整理行囊使用物品不再误触发敌方回合；中断后恢复可回到祭台或迎战界面

## v2.4 更新亮点（历史）

- **静默检查点**：每推进 3 个节点写入独立检查点，主存档损坏时可从检查点恢复；返回离局提示「已保存进度」
- **面板透明化**：选项面板改为完全透明，场景背景直接透出，消除断层感；卡片更紧凑，休整五选项一屏完整显示
- **下载界面游戏化**：安卓更新下载改为暗金灯房风格（琥珀进度条），更新弹窗改用透明主题，修复四角黑块
- **摊贩滚动修复**：底部购买后只刷新该行持有数，不再自动跳回列表顶部

## v2.3 更新亮点（历史）

- **旧存档修正**：读档时把残留的 `food / water / meat / tea` 自动迁移成绷带、镇静剂等可用消耗品，背包不再显示无法使用的旧物品
- **背景透出**：探索、读档与准备界面减少暗色遮罩，场景插画清晰可见，文字仍保持可读
- **返回逻辑**：游戏内手势返回先弹暂停菜单，再按一次自动存档并离局，不用在菜单间反复跳
- **切后台自动保存**：被划到后台或页面隐藏时立即落盘，避免存档不是最新或漏存

## v2.2 更新亮点（历史）

- **主界面合一**：有存档时主按钮为「继续游戏」直接续玩，下方一行「开始新游戏 / 游戏菜单」；无存档时主按钮为「开始游戏」直接进入难度选择，不再先跳存档槽
- **选项界面重排**：事件、休整、准备、资源、试炼等通用选项统一为两列圆角卡片，主选项金边高亮；战斗与路线面板样式移入内层容器
- **日志区域不再跳动**：操作区改为固定高度槽位（`--actH: 216px`），选项多少只影响面板内部滚动，日志区高度恒定；日志分类配色与对比度整体提升
- **移除饥饿系统**：删去饱食度 / 饮水、自动吃喝与相关食物道具，开局自带灯油与绷带；界面、状态面板、说明同步清理
- **成就与启动画面**：成就扩充到 27 个，面板加入进度条与完成度统计；启动画面重绘为光束 + 光环 + 余烬 + 进度条动效
- **安卓更新弹窗重做**：改为暗金游戏风格自定义弹窗（琥珀标题、金边按钮），替代系统白色对话框

## v2.1 更新亮点（历史）

- **线路选择重做**：岔路口改为三扇竖向路线门「拾荒线 / 血路线 / 暗渠」+ 底部「靠墙直行」条，只保留路名与方位，不再堆效果说明
- **战斗界面紧凑重做**：第一行「攻击 / 防御 / 物品 / 逃跑」，第二行并排三技能（带灯火消耗 / 冷却标签），操作区不再占满下半屏
- **日志显示改进**：进入局内、选项弹出、战斗回合刷新后自动滚到最新一条；玩家主动上翻查看旧日志时暂停自动跟随
- **安卓启动图标重绘**：悬灯铜灯徽记，补齐各密度传统图标与自适应图标前景
- 新增 `?demo=route` 调试参数，方便直接预览岔路口界面

## v2.0 更新亮点（历史）

**视觉全面重做**：
- 移除全部旧 SVG 手绘线稿（主界面、探索、战斗、功能面板），改用专属场景插画
- 四张专属背景：主界面（悬灯石井）、探索（拱廊长厅）、战斗/层主（血门祭坛）、灯房面板（灯匠工坊），全部 base64 内嵌，离线可玩
- 九枚图标重绘：品牌徽记 + 强化 / 行囊 / 灯房 / 图鉴 / 统计 / 遗物 / 成就 / 菜单，统一琥珀灯系风格
- 主界面重新排版：品牌徽记、标题、副标题、主按钮、每日灯礼层次分明，加入火星浮尘动效
- 局内场景随模式自动切换（探索 / 战斗 / 层主），各区域以 `--zoneF` 做色调区分，无需逐层堆图

**玩法扩展**：
- 新职业「窃灯者」：半灯以下暴击 +12%，专属技能「顺手牵羊 / 灯影披身 / 吹灯」
- 新系统「深渊契约」：出发前从三张随机契约中择一，以代价换力量，一局一张
- 敌人变异：精英与深层敌人会携带狂怒、厚甲、汲取、淬毒、再生、硬壳、敏锐、巨型等变异
- 遗物组合扩充至 12 组，新增 4 件「无光系」高阶装备
- 新增 12 个探索事件、3 个隐藏事件、2 件消耗品（余烬水银镜 / 蜜蜡膏）
- 新增对应成就与委托任务，图鉴 / 统计 / 契约状态同步展示

## 发版要点（详细流程见教程）

1. 改版本号：`apk\src\com\dengxia\shenyuan\MainActivity.java` 的 `APP_VERSION_CODE / APP_VERSION_NAME`、`apk\AndroidManifest.xml` 的 `android:versionCode / versionName`、`src\p2_core.js` 的 `VERSION`
2. 重建网页：`python src\build_html.py`，同步 `index.html` 三处，跑 `python src\run_tests_v16.py`（要求 FAIL 0）
3. 打包签名：`python apk\build_apk2.py`（输出 `output\灯下深渊.apk`，自动 zipalign + apksigner）
4. 同步本仓库：`index.html`、`apk/dxsy.apk`、`version.json`（`size` / `sha256` / `publishedAt` / `notes` 全量对齐）
5. **同一次提交**：`git add -A && git commit -m "vX.Y：..." && git push origin main`
6. Pages 自动部署（约 1 分钟）后按教程做仓库、线上与真机三层验证

> 铁律一：`version.json` 与 `apk/dxsy.apk` 必须在**同一提交**内更新，否则会提示「发现新版本」却下载到旧包。
> 铁律二：`version.json` 的 `size` / `sha256` 必须与 `apk/dxsy.apk` 实际字节完全一致——客户端 v1.9 起会逐字节校验哈希，不符即删除安装包并报错。

## 约束与限制

- `index.html` 以相对文件名引用 `bgm.mp3`，两者必须同级；主文件必须叫 `index.html`（全小写，中文名会 404）
- Cloudflare Pages 单文件上限 25 MiB（当前最大 `apk/dxsy.apk` 3.5 MiB、`bgm.mp3` 2.5 MiB，安全）
- `index.html`、`/`、`version.json` 均为 `no-cache`；`bgm.mp3` 为一年长缓存（替换同名音频老用户可能读缓存，需强更改文件名）
- 签名必须沿用 `apk\keystore\dengxia.keystore`（证书 SHA-256 `c25b68e4…d269acdec06`），签名不一致会导致覆盖安装失败
- 根域 `dalangyu.top` 未备案，对外统一使用 `www.dalangyu.top`

## 相关文档

- 完整发布与更新教程：[灯下深渊 发布与更新教程.md](<灯下深渊 发布与更新教程.md>)

*（内容由AI生成，仅供参考）*
