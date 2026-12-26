<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://github.com/aktansell/codex-huiliu/blob/main/assets/overview-14.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@b75630586ce6b540dda9638d6c5a08b29903e210/assets/overview-14.png" width="100%" alt="Codex 汇流 1.4 · 多账号额度管理与自动切换"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip">下载 Windows x64 版</a></strong>　·　<a href="#快速开始">快速开始</a>　·　<a href="#软件更新">软件更新</a>　·　<a href="https://github.com/aktansell/codex-huiliu/releases/tag/v1.4">更新记录</a>　·　<a href="https://github.com/aktansell/codex-huiliu/issues">反馈问题</a>
</p>

**Codex 汇流**在一个窗口里显示多个账号的 **5 小时额度** 和 **每周额度**。你可以自己选账号，也可以让汇流在额度用完时自动切换。

适用于 Windows 10 / 11 x64，已内置 .NET 10。请先安装官方 Codex 桌面版，并使用文件保存登录信息。

汇流是独立的第三方工具，与 OpenAI 无隶属关系。

**1.4.0.12 更新**　修复长对话耗尽额度后漏发“继续”的问题。重启后暂时查不到额度，汇流会自动复查。点击顶部刷新按钮可立即核验所有账号。

## 快速开始

1. 在 Codex 桌面版登录常用账号。
2. [下载 Windows 压缩包](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip)，解压后打开 `Codex汇流.exe`。
3. 点「添加账号」，在浏览器里登录备用账号。Codex 仍使用原账号。
4. 选中备用账号。**保存工作**，再点「确定切换」。

汇流会重启 Codex。本机项目和设置保留，各账号的云端记录和权限相互独立。

从构建 **1.4.0.4** 起，点版本号旁的 **EN** 可切换到英文，点 **中文** 切回。汇流会记住你的选择。

## 哪个账号会排在前面？

当前账号固定在顶部。上方进度条显示 **5 小时额度**，下方显示 **每周额度**。百分比表示还可用多少。

选择「可用优先 · 5 小时降序」后，两项额度都大于 0% 的账号排在前面。先比较 5 小时额度，相同时再比较每周额度。

下例中，A 的 5 小时额度用完了。汇流会选 B。

| 账号 | 5 小时额度 | 每周额度 | 结果 |
| --- | ---: | ---: | --- |
| A | 0% | 52% | 等待恢复 |
| B | **80%** | 12% | **优先切换** |
| C | 60% | 90% | 5 小时额度低于 B |

<p align="center"><a href="assets/switch-14.gif"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@21354e457d708e23f9d7ccc260be2c371fa02041/assets/switch-14.gif" width="100%" alt="A 的 5 小时额度用完后，汇流选择 B 并在切换前提醒。"></a></p>

*动画使用模拟账号并加快了播放速度。实际切换前有 3 秒可暂停。*　[单独查看动画](assets/switch-14.gif)

## 自动切换

「自动切换」默认关闭。开启后，**窗口关闭或空闲 3 秒**，托盘都能检查额度。登录、编辑和手动切换时会等待。检查期间窗口可能暂时无法操作。

### 什么时候查询额度

| 账号状态 | 查询时机 |
| --- | --- |
| 新增账号或缺少缓存 | 自动查询一次额度、套餐和有效期 |
| 正常备用账号 | 显示上次核验值，切换前按需复核 |
| 订阅到期、登录失效或上次未能核验 | 每次重新打开面板时复查一次。排序和切换语言不会重复查询 |
| 点击顶部刷新按钮 | 重新核验所有账号的额度、套餐和可用的有效期信息，包括倒计时中的账号 |
| 额度已耗尽 | 在本地倒计时，归零后再核验 |

开启自动切换后，汇流监听 Codex 桌面端的本地用量事件。收到耗尽提示就在线核验当前账号，正常情况下每小时额外检查一次。若监听不可用，汇流会暂时改为每 15 至 180 秒检查一次。其他设备消耗的额度可能要等到下次核验才会显示。

快照保存在当前 Windows 用户的 `%LOCALAPPDATA%\CodexHuiliu\QuotaSnapshotsV1`，只记录额度、时间、套餐、状态和账号匹配摘要，不含登录令牌或聊天内容。

### 自动切换条件

| 情况 | 汇流会怎么做 |
| --- | --- |
| 任一项额度低于 1% | 按上面的规则查找备用账号。手动排序不会改变自动选择。 |
| 某项额度恰好为 1%，或查不到 | 这一项不会触发切换。汇流不会把未知值当成 0%。 |
| 没有可用的备用账号 | 保持当前登录，稍后再查。 |
| 找到可用的备用账号 | 先在托盘提醒。你有 3 秒可以右键托盘图标暂停切换。 |

切换前，汇流会再次检查额度、登录状态和进程归属。切换后，汇流会重启 Codex 并核对登录结果。

**原任务会继续吗？**

- 只有一项待续任务时，汇流会在重启前尝试把「继续」放入原对话的消息队列。Codex 桌面端打开对话后处理这条消息。
- 你取消了任务或开始了新任务，汇流就会跳过旧任务。手动切换账号不会发送消息。
- 长对话也会向前查找任务起点。重启后，汇流会核对当前登录和原对话的新轮次。额度暂时查不到时会自动复查。
- 换号已核验且原对话可读取时，汇流会等候约 3 分钟。如果没看到续接启动，会归档为未确认。请查看原对话和队列，汇流不会重复发送。账号不匹配时仍会暂停。

> [!IMPORTANT]
> 切换账号会重启 Codex，可能中断工作。自动续接可能把原对话内容带到新账号。请只在允许共享这些内容的账号之间启用。

## 读懂账号状态

<p align="center"><a href="assets/status-14.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@21354e457d708e23f9d7ccc260be2c371fa02041/assets/status-14.png" width="100%" alt="额度恢复倒计时、订阅到期与连接异常示例"></a></p>

<p align="center">截图使用模拟账号　·　<a href="light.png">浅色界面</a>　·　<a href="dark.png">深色界面</a></p>

| 提示 | 建议 |
| --- | --- |
| 额度用完 | 查看灰色行的恢复倒计时。倒计时结束后，汇流会重新查询额度。 |
| Plus / Pro 到期日已过 | 悬停查看日期来源。请到账单页确认是否已续费。 |
| 登录失效 | 按提示在官方页面重新登录。 |
| 连接异常 | 检查网络、代理、证书或工作区权限，再刷新。 |

<details>
<summary><strong>倒计时和订阅日期怎么算？</strong></summary>

先列出 5 小时额度的倒计时，再列出每周额度的倒计时。组内越早恢复越靠前。两项都用完时，以较晚的恢复时间为准。

**订阅日期**优先采用服务本次返回的日期，其次是手动记录，最后是上次登录记录。历史日期不能证明续费状态。

如果记录的到期日已过，同时又收到 401，汇流只显示到期提示。只有服务明确返回账号状态时，汇流才会显示停用、暂停、删除或封禁。

</details>

## 软件更新

从构建 **1.4.0.3** 起，点标题旁的 **1.4 ↓** 就能检查更新。同为 1.4 时，汇流会比较构建号。

1. 默认在打开管理窗口时检查更新。确认已是最新版后，下次检查在 12 小时后。
2. 发现新版后，汇流会自动下载，并核对文件大小和 SHA-256。
3. 点「安装并重启」才会安装。关闭提示可继续使用当前版本。

更新只替换原目录里的汇流主程序。账号、登录缓存、备注、订阅日期、线路和偏好都会保留。Codex 保持运行。

汇流会先备份旧程序。如果新程序自检失败，汇流会尝试恢复旧版。

<p align="center"><a href="assets/update.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@95a32fe013b0acbb5a4a368dcec19b14b57ac4a2/assets/update.png" width="452" alt="更新窗口中的自动下载开关和检查更新按钮"></a></p>

<details>
<summary><strong>旧版没有更新按钮，怎么升级？</strong></summary>

1. [下载最新版 Windows 压缩包](https://github.com/aktansell/codex-huiliu/releases/latest)。
2. 退出汇流管理窗口和托盘后台。Codex 可以保持运行。
3. 解压后，只替换原目录里的 `Codex汇流.exe`。
4. 重新打开汇流，检查「自动切换」开关。无需重新导入账号。

</details>

可以在更新窗口关闭「自动检查并下载新版本」。更新检查通过系统网络访问 GitHub，不发送账号名称、登录文件或额度记录。

## 常用设置与排查

<details>
<summary><strong>管理账号、排序和窗口</strong></summary>

- 点铅笔修改本机备注。点垃圾桶移除备用账号的本机登录记录。
- 服务未提供订阅日期时，点日期区域手动记录。
- 有两个或更多备用账号时，可按 5 小时额度或每周额度升序、降序排列。用滚轮或键盘浏览列表。
- 界面跟随 Codex 的浅色或深色设置。取消勾选「切换成功后退出汇流」，手动切换后窗口会保留。

</details>

<details>
<summary><strong>切换被阻止，或托盘显示「待核对」</strong></summary>

**无法退出 Codex**　汇流会先请求桌面端正常退出。必要时，它会强制关闭已确认属于该实例的残留进程。

独立命令行、编辑器或归属不明的进程可能阻止切换。请先保存工作，退出相关客户端后重试。

**待核对**　先检查当前账号和原对话，避免重复提交任务。关闭自动切换后再开启，按提示确认结果。汇流会归档上次操作记录。

</details>

<details>
<summary><strong>配置系统代理和 PAC 智能分流</strong></summary>

点击右上角的线路按钮，选择模式，再点「检测连接」或「保存线路」。更换节点或端口后请刷新。

| 模式 | 线路选择 |
| --- | --- |
| 自动 | 优先使用 Windows 代理和 PAC。未配置时，依次检查 `HTTPS_PROXY`、`ALL_PROXY`、`HTTP_PROXY`。都为空时直连。 |
| 系统 | 遵循 Windows 对目标地址的分流规则，包括直连。 |
| 手动 | 输入可信的 HTTP、HTTPS 或 SOCKS5 地址和端口。请勿填写用户名和密码。 |
| 直连 | 跳过应用层代理。系统 VPN 和虚拟网卡仍可能影响出口。 |

汇流不会修改系统代理。无法自动识别代理入口时，请手动填写。

Windows 会分别解析登录、ChatGPT 和 API 服务的 PAC 规则。每个地址取第一条首选规则。结果冲突时，请手动指定同一入口。

添加账号时，汇流会打开 Edge 或 Chrome 隐私窗口。登录、额度查询和由汇流启动的 Codex 共用线路设置。已经打开的客户端不受影响。

连接检测只检查三个服务能否访问，不携带账号信息。未登录的 API 请求可能返回 401。检测通过不代表登录一定成功，也不能保证出口 IP 相同。

</details>

<details>
<summary><strong>用 PowerShell 查询额度和推荐账号</strong></summary>

关闭管理窗口，在解压目录运行以下命令。查询推荐不会切换账号。

~~~powershell
$app = (Get-Item -LiteralPath '.\Codex汇流.exe').FullName
& $app --ai-guide | ConvertFrom-Json | Select-Object -ExpandProperty data
& $app --recommend | ConvertFrom-Json | Select-Object -ExpandProperty data
~~~

`issues` 会列出额度查询失败的原因、处理建议和日期来源。

| 命令 | 用途 |
| --- | --- |
| `--auto-status` | 查看后台状态 |
| `--auto-start` | 开启自动切换 |
| `--auto-stop` | 关闭自动切换 |

手动执行切换命令前，请先关闭自动切换并保存工作。

</details>

请勿分享登录文件、验证码、授权链接或整个用户目录。

## 下载校验

下载 [Codex-Huiliu-1.4-Windows.zip](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip)。GitHub 自动生成的 Source code 压缩包只含介绍页和配图。

在下载目录运行以下 PowerShell 命令。输出应与下方 SHA-256 一致。如果不一致，请勿运行。

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Codex-Huiliu-1.4-Windows.zip'
~~~

`2375da30198fa68cb6483f4f60eefc1d5e637762956b9ae467eae01e9624f86f`
