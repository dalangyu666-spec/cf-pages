---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: fd8f695af6129eb231accbeffed4c292_1d19a967f24311f1837252540072b1e8
    ReservedCode1: rV3cWeiScuyXUwcuAziF6HvxxhpEydeDMaRCkEBDtwWs9jd5b9caYMqbDkKbU2FVM7GqW15FswtQYePHcb/x0xp5zYunNUj1PsiCBzPTL5kdAJo1afMAwRRl0rifbhkNRTryndwJAkyeIFTn6AgmSgVJhVqCHfErW46SlSvNRara4t09NkKFeR9y1NA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: fd8f695af6129eb231accbeffed4c292_1d19a967f24311f1837252540072b1e8
    ReservedCode2: rV3cWeiScuyXUwcuAziF6HvxxhpEydeDMaRCkEBDtwWs9jd5b9caYMqbDkKbU2FVM7GqW15FswtQYePHcb/x0xp5zYunNUj1PsiCBzPTL5kdAJo1afMAwRRl0rifbhkNRTryndwJAkyeIFTn6AgmSgVJhVqCHfErW46SlSvNRara4t09NkKFeR9y1NA=
---

# 灯下深渊 · 静态站点（Cloudflare Pages）

本目录是《灯下深渊》网页版的发布仓库，推送到 GitHub 后由 Cloudflare Pages 自动构建并发布。
站点为纯静态资源（1 个 HTML + 5 个 MP3），无需构建工具，无需 Node 环境。

- 线上入口文件：`index.html`
- 站点类型：纯静态（Framework preset = None，Build command 留空，Build output directory = `/`）

## 目录结构

```
cf-pages/
├── index.html                        # 网页版主文件（单文件游戏，含全部 HTML/CSS/JS）
├── bgm.mp3                           # 背景音乐 1
├── bgm2.mp3                          # 背景音乐 2
├── bgm3.mp3                          # 背景音乐 3
├── bgm4.mp3                          # 背景音乐 4
├── bgm5.mp3                          # 背景音乐 5
├── _headers                          # Cloudflare Pages 响应头配置（缓存策略）
├── .gitignore                        # 忽略系统/编辑器垃圾文件
├── README.md                         # 本文件：目录用途、文件清单、发版规则
└── Cloudflare_Pages_部署教程.md       # 部署与更新教程
```

## 文件清单

| 文件 | 说明 | 源文件位置 |
| --- | --- | --- |
| `index.html` | 网页版主文件，内容与 `D:\DengXiaShenYuan\output\灯下深渊.html` 完全一致（字节级相同） | `D:\DengXiaShenYuan\output\灯下深渊.html` |
| `bgm.mp3` | 背景音乐 1（4,234,905 字节） | `D:\DengXiaShenYuan\src\bgm.mp3` |
| `bgm2.mp3` | 背景音乐 2（3,072,143 字节） | `D:\DengXiaShenYuan\src\bgm2.mp3` |
| `bgm3.mp3` | 背景音乐 3（2,781,243 字节） | `D:\DengXiaShenYuan\src\bgm3.mp3` |
| `bgm4.mp3` | 背景音乐 4（2,279,221 字节） | `D:\DengXiaShenYuan\src\bgm4.mp3` |
| `bgm5.mp3` | 背景音乐 5（2,305,089 字节） | `D:\DengXiaShenYuan\src\bgm5.mp3` |

约束：

- `index.html` 内部以相对文件名（`bgm.mp3` 等）引用音频，因此 **HTML 与 MP3 必须位于同一级目录**，不要移动到子文件夹。
- 主文件必须叫 `index.html`（全小写）。不要命名为 `灯下深渊.html`，中文文件名在部分环境会导致 URL 编码不一致和 404。
- 单个文件不超过 25 MiB（当前最大 4.2 MiB，符合限制）。

## 每次发版需要替换哪些文件

| 发版类型 | 需要替换的文件 | 不需要动 |
| --- | --- | --- |
| 仅改剧情/代码/样式（最常见） | 只替换 `index.html` | MP3、`_headers`、`README.md` |
| 更换背景音乐 | 替换对应 `bgm*.mp3`；若新增音乐还需在 `index.html` 里同步引用名，并在 `_headers` 里补一条缓存规则 | `index.html` 的其它部分 |
| 调整缓存策略 | 只替换 `_headers` | 其它文件 |

发版三步（GitHub 网页方式最省事）：

1. 打开 GitHub 仓库，进入 `index.html`，点右上角铅笔图标，或 `Add file` → `Upload files` 上传新的 `index.html` 覆盖。
2. 填写提交信息（如 `v1.7 发版`），提交到 `main` 分支。
3. 等待 1–2 分钟，Cloudflare Pages 自动构建完成，刷新线上页面即可（HTML 设置为不缓存，无需手动清缓存；若仍看到旧版，按 `Ctrl+F5` 强制刷新）。

> 本地打包时可先在本目录执行一次自检：确认 `index.html` 与最新输出文件哈希一致，MP3 数量为 5 个且都能播放。

## 缓存策略说明（`_headers`）

- `index.html` 与根路径：`Cache-Control: no-cache`，保证每次发版后用户立即拿到新版。
- `bgm*.mp3`：`Cache-Control: public, max-age=31536000, immutable`，一年长缓存。**替换同名 MP3 后，老用户可能仍读到旧缓存**；如需强更音频，请改用新文件名（例如 `bgm6.mp3`）并在 HTML 中同步引用。

## 相关文档

- 部署、更新、域名、排错、CLI 直传：见 [Cloudflare_Pages_部署教程.md](Cloudflare_Pages_部署教程.md)
*（内容由AI生成，仅供参考）*
