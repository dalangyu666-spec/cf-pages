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

# 灯下深渊 · 静态站点与发布仓库

本仓库同时承担两件事：**网页版（Cloudflare Pages 静态站点）** 与 **安卓应用内更新的分发源（version.json + APK）**。纯静态资源，无构建步骤、无 Node 环境。

- 线上地址：`https://www.dalangyu.top`（自定义子域，CNAME → `cf-pages-9is.pages.dev`）
- 默认域名：`https://cf-pages-9is.pages.dev`
- 仓库：`https://github.com/dalangyu666-spec/cf-pages`（分支 `main`）
- 根域 `dalangyu.top` 因未备案暂不可用（DNSPod 不允许未备案域名配置 URL 转发）
- 当前版本：`v1.8`（versionCode `10` / versionName `1.8`）

## 目录结构

```
cf-pages/
├── index.html                  # 网页版主文件（= output\灯下深渊.html，字节一致）
├── bgm.mp3                     # 唯一 BGM《灯下深渊》（v1.8 起去掉 bgm2~bgm5）
├── version.json                # 应用内更新清单，客户端启动 2.5 秒后拉取
├── apk/dxsy.apk                # 安卓安装包（ASCII 路径，供下载）
├── _headers                    # Cloudflare Pages 响应头与缓存策略
├── .gitignore
├── README.md                   # 本文件
└── 灯下深渊 发布与更新教程.md    # 完整教程：发版、验证、排错
```

## 文件清单（v1.8 实测）

| 文件 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- |
| `index.html` | 网页版主文件（单文件游戏，含全部 HTML/CSS/JS） | 291,515 字节 | `F5C3B3A0FE150E33B0152DB6F2D7C4ED41F34EC7D9A89E05BBF3358727DEA6EB` |
| `bgm.mp3` | 唯一 BGM《灯下深渊》，80 kbps，全局单曲循环 | 2,646,870 字节 | `FA4A94DC0736F3EBAB56A7872354CEB7AB666D08665D7AE91BDAB5F98813922B` |
| `version.json` | 应用内更新清单（versionCode / apkUrl / size / sha256） | 696 字节 | `6CCD9D6746C0824AF98AAADA63E97142E94D99C977CFDDBBAE77E7925B726084` |
| `apk/dxsy.apk` | 安卓安装包（v1.8 = versionCode 10） | 2,630,562 字节 | `84D3A0BB8C765E9FBEF26AAD5413862532A23A051081C3830B5E63F80F0BDF8C` |
| `_headers` | Cloudflare Pages 响应头与缓存策略 | 2,130 字节 | `5E494406D77C3265E9820FC2E60C176FCD0EB3A9BAE40C18B54B5F5A95EAADBB` |

## 发版要点（详细流程见教程）

1. 改版本号：`apk\src\com\dengxia\shenyuan\MainActivity.java` 的 `APP_VERSION_CODE / APP_VERSION_NAME` + `apk\AndroidManifest.xml` 的 `android:versionCode / versionName`
2. 构建：`python D:\DengXiaShenYuan\apk\build_apk2.py`（输出 `output\灯下深渊.apk`，自动签名）
3. 同步本仓库：`index.html`、`bgm.mp3`（如变）、`apk/dxsy.apk`、`version.json`（`size` / `sha256` / `publishedAt` / `notes` 全量对齐）
4. **同一次提交**：`git add -A && git commit -m "vX.Y：..." && git push origin main`
5. Pages 自动部署（约 1 分钟）后真机验证启动与更新链路

> 铁律：`version.json` 与 `apk/dxsy.apk` 必须在同一提交内更新，否则会提示「发现新版本」却下载到旧包。

## 约束与限制

- `index.html` 以相对文件名引用 `bgm.mp3`，两者必须同级；主文件必须叫 `index.html`（全小写，中文名会 404）
- Cloudflare Pages 单文件上限 25 MiB（当前最大 `bgm.mp3` 2.5 MiB、APK 2.5 MiB）
- `index.html`、`/`、`version.json` 均为 `no-cache`；`bgm.mp3` 为一年长缓存（替换同名音频老用户可能读缓存，需强更改文件名）
- 签名必须沿用 `apk\keystore\dengxia.keystore`，签名不一致会导致覆盖安装失败

## 相关文档

- 完整发布与更新教程：[灯下深渊 发布与更新教程.md](<灯下深渊 发布与更新教程.md>)
*（内容由AI生成，仅供参考）*
