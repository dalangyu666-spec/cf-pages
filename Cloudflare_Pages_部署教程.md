---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: fd8f695af6129eb231accbeffed4c292_1e17215cf24311f189f7525400f8a581
    ReservedCode1: sYBA46g0n9OVU3bkoT0t7FfeYelgaXOAFTFHZUM0XRb0zUf0VNTS8Bx39TqPSW7xPi7TrijkWn6Izf8e+hu3rqnM0rQGtYc8QGEY3t/7YWTAW3RHZ4t/tpg4QMqOb7x13kUJTQtYXA+IH5wNmuh7HbMP/RCySFbyaMGYgWiDkz+6aJgRxe24VgSTJpM=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: fd8f695af6129eb231accbeffed4c292_1e17215cf24311f189f7525400f8a581
    ReservedCode2: sYBA46g0n9OVU3bkoT0t7FfeYelgaXOAFTFHZUM0XRb0zUf0VNTS8Bx39TqPSW7xPi7TrijkWn6Izf8e+hu3rqnM0rQGtYc8QGEY3t/7YWTAW3RHZ4t/tpg4QMqOb7x13kUJTQtYXA+IH5wNmuh7HbMP/RCySFbyaMGYgWiDkz+6aJgRxe24VgSTJpM=
---

# 《灯下深渊》Cloudflare Pages 部署教程

适用对象：Windows 10/11，本站点为纯静态资源（`index.html` + 5 个 MP3），无构建步骤。

- 仓库目录：`D:\DengXiaShenYuan\cf-pages`
- 线上入口：`index.html`（必须全小写，且位于仓库根目录）
- 目标效果：推送到 GitHub 后，Cloudflare Pages 自动构建发布，以后改一次 `index.html` 就自动上线

三种上线方式先做个选择：

| 方式 | 需要本地装 Git | 适合场景 | 是否自动更新 |
| --- | --- | --- | --- |
| 方案 A：GitHub 网页上传 | 不需要 | 首次建仓、偶尔发版 | 是（网页提交也算推送） |
| 方案 B：本地 Git 命令行 | 需要 | 频繁发版、想留完整提交历史 | 是 |
| 方案 C：wrangler CLI 直传 | 不需要 Git，需要 Node.js | 紧急修复、不想走 Git | 否（每次手动执行） |

> 说明：本机当前未安装 Git，方案 B 需要先自行安装（见 2.1）。教程中的命令均为 Windows 环境命令，请按代码块原样执行。

---

## 1. 方案 A：GitHub 网页建仓 + 网页上传（无需本地 Git）

### 1.1 新建仓库

1. 浏览器打开 `https://github.com` 并登录。
2. 右上角 `+` → `New repository`。
3. 填写：
   - `Repository name`：`cf-pages`（建议纯英文小写，不要中文、不要空格）
   - `Description`：`灯下深渊 静态站点`
   - 可见性：`Public`（Cloudflare Pages 免费版支持私有仓库，但 Public 更省事）
   - **不要勾选** `Add a README file`、`Add .gitignore`、`Choose a license`（本地已有 README 和 .gitignore，重复会导致冲突）
4. 点 `Create repository`，得到空仓库页面。

### 1.2 上传文件

1. 在仓库页面点 `Add file` → `Upload files`。
2. 打开资源管理器进入 `D:\DengXiaShenYuan\cf-pages`，**全选 10 个文件**后拖入网页上传区域：
   - `index.html`
   - `bgm.mp3`、`bgm2.mp3`、`bgm3.mp3`、`bgm4.mp3`、`bgm5.mp3`
   - `README.md`、`Cloudflare_Pages_部署教程.md`
   - `.gitignore`、`_headers`
3. 注意点开头的两个文件 `.gitignore`、`_headers`：Windows 资源管理器默认隐藏点开头的文件，需要先在「查看」里勾选「隐藏的项目」或「文件扩展名」。若拖拽后没上传成功，用下面的手动创建法：
   - 仓库页 `Add file` → `Create new file`，文件名填 `_headers`，把本地 `_headers` 内容整段粘贴进去，提交；
   - 再重复一次，文件名填 `.gitignore`，粘贴本地内容。
4. 页面底部 `Commit changes`，提交信息填 `初始化《灯下深渊》静态站点`，选择 `Commit directly to the main branch`，点 `Commit changes`。

### 1.3 校验

回到仓库首页，文件列表应恰好包含 10 项（`.gitignore`、`_headers`、`README.md`、`Cloudflare_Pages_部署教程.md`、`index.html`、5 个 `bgm*.mp3`）。确认：

- `index.html` 在根目录，不是放在任何子文件夹里；
- 5 个 MP3 都在根目录，且文件名与 HTML 内引用一致（`bgm.mp3`、`bgm2.mp3` … `bgm5.mp3`）；
- 单个文件都不超过 25 MiB。

---

## 2. 方案 B：本地安装 Git 后 init / commit / push

### 2.1 安装 Git

1. 下载 `https://git-scm.com/download/win`（Git for Windows 64-bit）。
2. 安装向导全程默认即可（编辑器可保持默认，换行符选项保持 `Checkout Windows-style, commit Unix-style line endings`）。
3. 安装完成后**新开**一个 PowerShell 窗口验证：

```powershell
git --version
```

出现 `git version 2.x.x` 即成功。

### 2.2 全局身份配置（只需一次）

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的GitHub注册邮箱"
git config --global init.defaultBranch main
git config --global core.autocrlf true
```

查看是否生效：

```powershell
git config --global --list
```

### 2.3 初始化并提交

```powershell
cd /d D:\DengXiaShenYuan\cf-pages
git init -b main
git add .
git status
```

`git status` 需要确认：待提交列表包含 `index.html`、5 个 mp3、`README.md`、`.gitignore`、`_headers`、部署教程 md；**不应**包含任何 `temp`、`output`、`.apk`、`.log` 文件。

提交：

```powershell
git commit -m "chore: 初始化《灯下深渊》静态站点"
```

### 2.4 关联远程仓库并推送

先在 GitHub 上按 1.1 建好空仓库，然后：

```powershell
git remote add origin https://github.com/你的用户名/cf-pages.git
git branch -M main
git push -u origin main
```

首次推送会要求认证，两种方式任选：

- **推荐**：安装 Git for Windows 时自带的 Git Credential Manager，会弹出浏览器窗口，登录 GitHub 并授权即可；
- **手动 Token**：GitHub → 头像 → `Settings` → `Developer settings` → `Personal access tokens` → `Tokens (classic)` → `Generate new token`，勾选 `repo` 权限，复制 token，在终端提示 `Password` 时粘贴 token（不是账号密码）。

推送成功后刷新 GitHub 仓库页面，应看到全部文件。

### 2.5 报错处理（方案 B 常见）

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `remote origin already exists` | 已经加过 origin | `git remote set-url origin https://github.com/你的用户名/cf-pages.git` |
| `Authentication failed` / `403` | 用了账号密码，或 token 无 repo 权限／已过期 | 重新生成 PAT，或在「Windows 凭据管理器」删除 `git:https://github.com` 凭据后重推 |
| `failed to push some refs` / `rejected` | 远程已有提交（网页建仓时勾了 README） | `git pull --rebase origin main` 后重新 `git push -u origin main` |
| `LF will be replaced by CRLF` | Windows 换行符提示，非错误 | 忽略即可，或保持 `core.autocrlf true` |
| `src refspec main does not match any` | 还没 commit，或当前分支不是 main | 先 `git add . && git commit -m "init"`，再 `git branch -M main` |
| 上传卡住/超时 | 5 个 MP3 共约 14 MB，网络慢 | 换网络重试；或改用方案 C（wrangler） |

---

## 3. Cloudflare Pages 连接 Git 并首次发布

1. 打开 `https://dash.cloudflare.com` 并登录（没有账号先注册，免费）。
2. 左侧菜单 `Workers & Pages` → `Create` → 切到 `Pages` 标签 → `Connect to Git`。
3. 点 `Connect GitHub`，授权 Cloudflare 访问你的仓库（可选择 `Only select repositories` 只授权 `cf-pages`）。
4. 选中 `cf-pages` 仓库 → `Begin setup`。
5. 填写构建配置（**关键**）：

| 配置项 | 填写值 | 说明 |
| --- | --- | --- |
| Project name | `cf-pages`（或你喜欢的英文名） | 决定默认域名 `cf-pages.pages.dev` |
| Production branch | `main` | 与仓库默认分支一致 |
| Framework preset | `None` | 纯静态，不要选框架 |
| Build command | 留空 | 没有构建步骤；若页面强制要求必填，填 `exit 0` |
| Build output directory | `/` | 站点文件就在仓库根目录 |
| Root directory | 留空 | — |
| Environment variables | 不填 | 无密钥 |

6. 点 `Save and deploy`。构建过程约 10–60 秒，日志会显示没有构建命令、直接上传静态资源。
7. 状态变为 `Success` 后，点页面上的 `https://cf-pages.pages.dev` 访问站点。首次进入需点击页面开始（浏览器禁止自动播放音频，属正常现象）。

> 如果部署成功但打开是 404：见第 6 节「部署成功但访问 404」。

---

## 4. 以后每次更新的三步流程

### 4.1 网页方式（推荐，装不装 Git 都行）

1. 打开 GitHub 仓库，进入 `index.html` → 右上角铅笔图标（或 `Add file` → `Upload files` 上传新文件覆盖）。
2. 底部填提交信息，如 `v1.7 发版`，点 `Commit changes` 提交到 `main`。
3. 等 1–2 分钟，在 Cloudflare Pages 项目的 `Deployments` 里看到最新一次部署为 `Success`，刷新线上页面即可（`index.html` 已设为不缓存，通常无需强刷；若仍是旧版按 `Ctrl + F5`）。

### 4.2 本地 Git 方式（三条命令）

```powershell
cd /d D:\DengXiaShenYuan\cf-pages
git add index.html
git commit -m "v1.7 发版"
git push
```

首次推送后已绑定 `origin/main`，之后直接 `git push` 即可。若这次同时换了音频：

```powershell
git add index.html bgm3.mp3
git commit -m "v1.7 发版，替换 bgm3"
git push
```

### 4.3 发版核对清单

- [ ] 新 `index.html` 已覆盖到 `cf-pages\index.html`，且 HTML 引用的音频文件名与实际文件完全一致（大小写敏感）
- [ ] 若新增音频：文件已放入根目录 + HTML 已引用 + `_headers` 已补缓存规则
- [ ] 提交后 Cloudflare `Deployments` 显示 `Success`
- [ ] 线上页面实际打开验证：标题、音频可播放、无 404
- [ ] 出问题可回滚：`Deployments` 列表里选上一个正常版本 → `Rollback to this deployment`

---

## 5. 绑定自定义域名与国内访问注意

### 5.1 绑定自定义域名

1. 进入 Cloudflare Pages 项目 → `Custom domains` → `Set up a custom domain`。
2. 输入域名，例如 `game.example.com`。
3. 分两种情况：
   - **域名已托管在同一 Cloudflare 账号**：会自动添加 CNAME 记录，直接点确认；
   - **域名在别处（阿里云/腾讯云/GoDaddy 等）**：到域名商 DNS 面板手动添加一条记录：
     - 记录类型 `CNAME`
     - 主机记录 `game`（对应 `game.example.com`）
     - 记录值 `cf-pages.pages.dev`
4. 等待状态由 `Pending` 变成 `Active`，SSL 证书自动签发（通常几分钟，最长 24 小时）。
5. 生效后访问 `https://game.example.com`。建议在 `Custom domains` 中把自定义域名设为主域名，`pages.dev` 仍可访问。

> 提醒：`_headers` 与 `_redirects` 只在 Cloudflare 侧生效，本地双击 `index.html` 打开时看不到缓存头差异，属正常。

### 5.2 国内访问注意

- `*.pages.dev` 默认域名在国内部分网络会被干扰或访问极慢，**不要以它作为对外发布地址**。
- 绑定自己的域名后，请求走 Cloudflare 全球网络，通常可访问，但节点在境外（香港/新加坡/美西等），首屏和首个 MP3 可能较慢。
- Cloudflare 中国大陆网络接入（中国网络）需要企业套餐，个人免费版无法使用；面向中国大陆用户长期稳定发布，需使用国内云服务商并进行 ICP 备案 —— 这与使用 Cloudflare Pages 是两条路线，按需选择。
- 体积优化建议（不改内容也能做）：
  - 当前 `index.html` 约 297 KB，5 个 MP3 共约 14 MB，建议 HTML 内音频按需加载（进入对应场景再 `new Audio()`），避免首屏预加载全部音频；
  - 如需进一步减小音频体积，可把 MP3 码率压到 96–128 kbps（音质损失对 BGM 可接受）；
  - 开启浏览器缓存（本仓库 `_headers` 已对 mp3 设置一年缓存），二次访问不再重复下载。
- 分享给他人时优先给自定义域名；移动端微信内打开若提示「非官方网页」，属域名信誉问题，绑定自定义域名并保持稳定访问可缓解。

---

## 6. 常见报错排查

### 6.1 构建失败（Build failed）

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 日志报 `Failed: build output directory not found` 或 `dist not found` | `Build output directory` 填了 `dist`/`public` 等 | 改为 `/` |
| 日志报找不到 `package.json` / `npm: command not found` | 误填了构建命令 | `Build command` 清空 |
| 构建成功但 `Deploying` 阶段失败 | 单文件超 25 MiB 或文件数超限 | 检查是否误传了 apk/视频等大文件 |
| 分支没触发部署 | `Production branch` 与推送分支不一致 | 项目设置里改成 `main`，或把代码推到对应分支 |

### 6.2 部署成功但访问 404

1. 确认 `index.html` 在**仓库根目录**。若上传时带了一层文件夹（如 `cf-pages/index.html`），页面访问根路径就会 404。
2. 确认文件名是 `index.html`（全小写、无空格、不是 `Index.html` 或 `灯下深渊.html`）。
3. 确认 Cloudflare 项目里配置的分支是正确的（`main`），且部署记录里的 commit 就是你刚推的那次。
4. 直接访问完整路径验证：`https://cf-pages.pages.dev/index.html`。若这个能开而根路径不能，说明根目录下缺少 `index.html`。
5. 刚部署完仍 404：等 30 秒并 `Ctrl + F5`，或换无痕窗口（旧页面被浏览器缓存）。

### 6.3 MP3 不加载 / 没声音

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 控制台 404，路径为 `/bgm3.mp3` | 文件名大小写不一致（`bgm3.MP3`、`bgm 3.mp3`）、文件未上传、或音频放在了子目录 | 逐一核对根目录 5 个文件名与 HTML 引用完全一致 |
| 控制台 `Failed to load resource: net::ERR_ABORTED` 或 `decode` 报错 | 文件损坏/上传截断 | 本地播放确认，重新上传该文件（比对字节数与本地一致） |
| 提示 `Uncaught (in promise) DOMException: play() failed` | 浏览器自动播放策略，必须有用户交互 | 正常现象：页面需点击一次后播放；可在首屏加「点击开始」按钮再 `audio.play()` |
| 响应头 `Content-Type` 不是 `audio/mpeg` | 服务器 MIME 判断异常 | 本仓库 `_headers` 已为每个 mp3 指定 `Content-Type: audio/mpeg`，确认 `_headers` 已上传且部署成功 |
| iOS/Safari 播放几秒就停 | 音频不支持 Range 请求 | `_headers` 已加 `Accept-Ranges: bytes`；Cloudflare 默认支持分段，确认头配置生效 |
| 换了 mp3 但听到的还是旧音乐 | 一年长缓存命中 | 强制刷新；长期方案是换新文件名（`bgm6.mp3`）并在 HTML 与 `_headers` 同步 |
| 从 `file://` 双击打开没声音 | 浏览器对本地文件的跨域/自动播放限制 | 用本地服务器测试：`python -m http.server 8000` 后访问 `http://localhost:8000` |

### 6.4 中文文件名问题

- **症状**：链接乱码、404、微信内打开白屏、部分浏览器下载而非打开。
- **原因**：中文文件名在浏览器/服务器间要经过 URL 百分号编码（如 `灯下深渊.html` → `%E7%81%AF%E4%B8%8B...`），不同环节编码不一致就会 404。
- **本仓库已规避**：主文件命名为 `index.html`，音频为 `bgm*.mp3`，仓库名 `cf-pages`，全部 ASCII。
- **继续保持**：
  - 仓库名、分支名、项目名用英文小写；
  - 站点内文件不要用中文名，含空格也不要（用 `-` 或 `_`）；
  - 如需中文页面标题，写在 HTML 的 `<title>` 里，不要体现在文件名上；
  - 教程文档这类非站点文件可以是中文名，但不要被 HTML 引用。

### 6.5 其它

- **网页上传漏了 `.gitignore` / `_headers`**：Windows 默认隐藏点开头文件，先在资源管理器开启「隐藏的项目」，或用 `Create new file` 手动新建。
- **GitHub 推送 403 / 认证失败**：重新生成 PAT（勾 `repo`），或在 Windows「凭据管理器」删除 `git:https://github.com` 后重试。
- **国内打不开 `pages.dev`**：见 5.2，绑定自定义域名。
- **CDN 缓存旧页面**：Cloudflare 后台 `Caching` → `Purge Everything`（仅当确实需要，`index.html` 已设不缓存）。

---

## 7. 备选：wrangler CLI 直传（不走 Git）

适合"没有 Git、不想在网页上点"的紧急发布。需要先装 Node.js（`https://nodejs.org`，LTS 版本）。

```powershell
node -v
npm -v
npm install -g wrangler
```

登录（会打开浏览器授权，需先有 Cloudflare 账号）：

```powershell
wrangler login
```

首次创建项目（已有同名项目可跳过）：

```powershell
wrangler pages project create cf-pages --production-branch=main
```

发布：

```powershell
cd /d D:\DengXiaShenYuan\cf-pages
wrangler pages deploy . --project-name=cf-pages --branch=main
```

命令结束会输出预览地址和 `https://cf-pages.pages.dev`。注意：

- 直传只发布文件，**不会**产生 Git 提交；如果项目已连接 Git，后续 Git 推送会覆盖直传的内容，两者不要混用；
- 单次上传有文件数量与单文件 25 MiB 限制，本仓库（约 14 MB / 10 个文件）完全满足；
- CI 环境（无浏览器）可用 API Token：

```powershell
$env:CLOUDFLARE_API_TOKEN="你的Token"
$env:CLOUDFLARE_ACCOUNT_ID="你的AccountID"
wrangler pages deploy . --project-name=cf-pages --branch=main
```

> 长期维护仍建议用方案 A 或方案 B：Git 一推送就自动部署，且每次发布都有历史记录可回滚。

---

## 附录：首次上线检查清单

1. 本地目录 `D:\DengXiaShenYuan\cf-pages` 内共 10 项：`index.html`、5 个 mp3、`README.md`、`.gitignore`、`_headers`、`Cloudflare_Pages_部署教程.md`
2. `index.html` 与 `D:\DengXiaShenYuan\output\灯下深渊.html` 内容一致（SHA256 相同）
3. GitHub 仓库里文件都在根目录，无多余子文件夹
4. Cloudflare Pages 构建参数：Framework `None` / Build command 空 / Output directory `/`
5. 访问 `*.pages.dev` 正常，点击后音乐可播放，浏览器控制台无 404
6. 已绑定自定义域名并 `Active`，对外分享使用自定义域名
*（内容由AI生成，仅供参考）*
