# Windows 工具箱

> 结束占内存的进程，顺手把网络问题查清楚。

**中文** · [English](#english)

---

## 中文

一个单文件的小工具，两个功能：**进程清理**和**网络诊断**。不用安装、不用运行库、不要管理员权限也能跑。

Windows 10 / 11 · 64-bit · 免安装 · 约 66 MB

### 下载

**[⬇ 下载最新版本](https://github.com/Lwithlll/windows-toolbox/releases/latest)**

下载后双击 `Windows Toolbox.exe` 即可，不需要解压或安装；首次打开需要用邮箱验证码登录。

<!-- 发布时把下面这行替换成你的 VirusTotal 链接
[VirusTotal 报告](https://www.virustotal.com/gui/file/<sha256>) · SHA-256: `<hash>`
-->

> 程序未做代码签名，详见 [杀毒软件](#杀毒软件)。

### 截图

![进程清理](docs/img/clean.png)

### 它做什么

**一、进程清理**

1. 扫描当前用户下的所有进程，列出名称、PID、私有内存、所属账户、完整路径；
2. 按内存排序，支持搜索进程名/路径/PID，以及「全部 / 用户 / 系统」三档筛选；
3. 勾选后点「开始清理」，二次确认后调用 Windows 接口结束进程（含子进程）。

内置保护名单：系统关键进程、Windows 目录下的进程、系统账户（SYSTEM / LOCAL SERVICE / NETWORK SERVICE）下的进程，一律锁定不可勾选。你也可以把自己的进程名写进 `%LOCALAPPDATA%\ProcessCleanerWpf\whitelist.txt`，一行一个。

**二、网络诊断**

35 项检查，分四组：

| 分组 | 查什么 |
|---|---|
| 连接 | 网卡型号/速率、IP 配置、回环、网关连通与 ARP、默认路由、DNS 可达与响应、公网出口、TLS 握手、IPv6 出口 |
| 配置 | hosts 记录、DNS 服务器、代理设置、**PAC 链路**、防火墙状态、VPN/虚拟网卡、网络服务 |
| 质量 | 丢包、延迟与抖动、DNS 解析耗时、TCP 握手、连接数与 TIME_WAIT、网卡错误计数、**端口封锁 53/853/80/443**、**路径 MTU** |
| 系统 | 时间同步、路由表、监听端口、MTU |

诊断完给出健康度评分、需要关注的项，以及每一项的原始数据和处理建议。结果可以导出成 txt 报告。

**三、网络测速**

下载/上传/延迟/抖动，实时曲线 + 仪表盘，显示测速节点和归属地。跑过测速后，数据会自动并入导出的报告；没跑就不会出现在报告里。

### 它不做什么

- **诊断全程只读**：读取网卡、IP、路由、DNS、代理、hosts、防火墙状态，不修改任何系统设置，不清理缓存，不上传数据。
- **清理需要二次确认**：确认框会写明将结束多少个进程，不点确认不会动手。
- **不改注册表、不写系统目录、不开机自启、不装服务。**
- **不做后台驻留**：关掉窗口进程就结束。

### 账号与登录

首次使用需要用**邮箱验证码**登录：填邮箱 → 收一封六位验证码 → 输入即可。验证码 2 分钟内有效，且只能用一次。

- **密码不上传。** 密码用 PBKDF2-SHA256（120k 次迭代 + 随机盐）哈希后，只存在本机 `%LOCALAPPDATA%\ProcessCleanerWpf\account.json`。
- **服务器只收到：** 你的邮箱地址，以及"请求了一个验证码"。没有进程列表、没有诊断结果、没有设备信息。
- **服务器不存长期数据。** 验证码写在临时文件里，用过或过期即删除。
- **没有埋点、没有遥测、没有第三方 SDK。**
- 验证码邮件通过 QQ 邮箱发出，因此腾讯会经手该邮件并能看到收件地址。

> 登录是硬性前置：不开网络或用不了服务器时，程序无法进入主界面。

### 关于联网

登录之外，只有下面几处会发请求（检查更新除外，它在启动 4 秒后也会静默查一次，失败不打扰）：

- **登录**：向 `https://toolbox-auth.wwh.us.ci` 发送邮箱、换取验证码（全程 HTTPS）。
- **网络诊断**：向网关、DNS 服务器、公共 DNS 和常见网站发起 ping / DNS 解析 / TCP 连接 / HTTP 请求，用来判断通不通。
- **网络测速**：向测速节点下载/上传数据，用量取决于带宽（实测约 250 MB），用来测速。
- **检查更新**：访问 GitHub raw 拉取 `update.json`，只在有更新时提示。
- **公网 IP 归属地**：诊断时会向 `ipip.net` / `3322.net` / `pconline` 查询出口 IP 的归属地，**对方能看到你的公网 IP**。

### 杀毒软件

程序**未做代码签名**，且是单文件自解压结构，两者都会让启发式引擎警觉，Windows Defender、火绒、360 等可能报毒。这是打包方式导致的误报。

加白方法：

- **Windows Defender** —— Windows 安全中心 → 病毒和威胁防护 → 管理设置 → 排除项 → 添加或删除排除项 → 文件
- **火绒** —— 托盘图标 → 信任区 → 添加文件
- **360 / 电脑管家** —— 弹窗点「添加信任」，或从隔离区恢复

### 常见问题

**需要管理员权限吗？**
不需要也能用，但普通权限下部分进程会结束失败（日志里会标 FAIL）。点击顶部的「普通权限 · 点击以管理员身份重启」可以提权。

**会误杀吗？**
默认会勾选所有可清理进程，**请逐项核对再点开始清理**。系统进程、Windows 目录下的进程、系统账户下的进程不会出现在可勾选范围里。

**能撤销吗？**
不能。被结束的进程不会自动重启，未保存的文档、聊天记录、下载进度会丢失。

**报告能发给别人吗？**
报告包含计算机名、系统版本、网卡型号、MAC 地址、IP、网关、DNS 等设备与网络信息。发给 AI 或第三方前请自行检查。

**测速消耗多少流量？**
约 100 MB，取决于你的带宽和节点。

### 从源码构建

需要 .NET 8 SDK：

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

产物在 `bin/Release/net8.0-windows/win-x64/publish/`。

### 免责声明

本工具按「现状」提供。结束进程可能造成数据丢失、文件损坏或工作中断，请在点击「开始清理」前逐项核对勾选列表。本项目与 Microsoft Corporation 无任何关联。

联系邮箱：Aflyers@outlook.com

---

## English

A single-file Windows utility with two jobs: **free memory by ending processes**, and **figure out why the network is slow**.

Windows 10 / 11 · 64-bit · no installer · no runtime · ~66 MB

### Download

**[⬇ Download the latest release](https://github.com/Lwithlll/windows-toolbox/releases/latest)**

Run `Windows Toolbox.exe`. No unzip, no install. The first launch asks for an email verification code.

> The executable is not code-signed. See [Antivirus](#antivirus).

### Screenshot

![Process cleanup](docs/img/clean.png)

### What it does

**1. Process cleanup** — scans every process under the current user (name, PID, private memory, owner, full path), sorts by memory, filters by name/path/PID, and ends the ones you tick after a confirmation dialog. A built-in guard list locks system processes, anything under `C:\Windows`, and anything running as SYSTEM / LOCAL SERVICE / NETWORK SERVICE. Your own exclusions go in `whitelist.txt`.

**2. Network diagnostics** — 35 read-only checks across four groups (connection, configuration, quality, system), producing a health score, a list of things worth attention with advice, and a plain-text report you can export.

**3. Speed test** — download, upload, ping and jitter with a live chart and gauge, node and location. Results are folded into the exported report only if you actually ran a test.

### What it won't do

- Diagnostics are **read-only** — no settings are changed, nothing is cleaned, nothing is uploaded.
- Cleanup always asks first, and tells you how many processes it will end.
- No registry writes, no services, no autostart, no background process.

### Account &amp; sign-in

The first launch requires an **email verification code**: enter your address, receive a six-digit code, type it in. The code is valid for two minutes and works once.

- **Your password never leaves the machine.** It is hashed with PBKDF2-SHA256 (120k iterations, random salt) and stored only in `%LOCALAPPDATA%\ProcessCleanerWpf\account.json`.
- **Our server receives:** your email address, and the fact that a code was requested. No process list, no diagnostic results, no device details.
- **Nothing permanent is stored server-side.** Codes live in a temporary file and are deleted once used or expired.
- **No analytics, no telemetry, no third-party SDK.**
- The mail is relayed through QQ Mail, so Tencent handles it and can see the recipient address.

> Sign-in is mandatory: without a working connection to the server, the main window will not open.

### Network access

Apart from sign-in, requests are limited to: diagnostics (ping / DNS / TCP / HTTP probes), the speed test (a few hundred MB, depending on bandwidth), the update check (GitHub raw, also once silently 4 s after launch), and public-IP geolocation lookups (`ipip.net` / `3322.net` / `pconline`) — **those services see your public IP**. Sign-in posts your email address to `https://toolbox-auth.wwh.us.ci` over HTTPS.

### Antivirus

The exe is unsigned and unpacks native modules at launch — both trip heuristic scanners, so Defender, Huorong or 360 may flag it. That is a packaging artefact, not behaviour.

### Build

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

Requires the .NET 8 SDK.

### Disclaimer

Provided as-is. Ending processes can lose unsaved work — review the list before clicking Start. Not affiliated with Microsoft Corporation.

---

Copyright © 2026. All rights reserved.
Binary redistribution is permitted. Re-uploading this build as your own work is not.
