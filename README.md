<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://github.com/aktansell/codex-huiliu/blob/main/assets/overview-14.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@b75630586ce6b540dda9638d6c5a08b29903e210/assets/overview-14.png" width="100%" alt="Codex 汇流 1.4 · 多账号额度管理与自动切换"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip">下载 Windows x64 版</a></strong>　·　<a href="#快速开始">快速开始</a>　·　<a href="#软件更新">软件更新</a>　·　<a href="https://github.com/aktansell/codex-huiliu/releases/tag/v1.4">更新记录</a>　·　<a href="https://github.com/aktansell/codex-huiliu/issues">反馈问题</a>
</p>

**Codex 汇流**把多个账号的 **5 小时余量、每周余量和恢复时间** 放在同一个窗口里。你可以手动挑选下一个账号，也可以让汇流在额度耗尽时自动切换。

Windows 10 / 11 x64 · 内置 .NET 10 · 需要官方 Codex 桌面版和文件式登录缓存。汇流是独立开发的第三方工具，与 OpenAI 无隶属关系。

**界面语言**　从构建 **1.4.0.4** 开始，点击版本号旁的 **EN** 切换到英文，点击 **中文** 切回简体中文。汇流会在本机记住选择，无需退出 Codex。

## 快速开始

1. **解压运行**　先在官方 Codex 桌面版登录常用账号。下载并解压 [Windows 压缩包](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip)，打开 `Codex汇流.exe`。
2. **添加备用账号**　点「添加账号」，在浏览器的官方页面完成登录。此时桌面端仍使用原账号。
3. **选中并切换**　查看两条进度条，选中可用账号。保存工作后点「确定切换」，汇流会退出并重启 Codex，沿用本机项目和设置。

切换后，各账号的云端记录和权限仍相互独立。请勿分享登录文件、验证码、授权链接或整个用户目录。

## 软件更新

**旧版没有更新按钮？** 请先手动下载一次[最新版 Windows 压缩包](https://github.com/aktansell/codex-huiliu/releases/latest)。退出汇流管理窗口和托盘后台，解压后只覆盖原目录里的 **Codex汇流.exe**。重新打开并检查自动切换开关。无需退出 Codex，也不用重新导入账号。

从构建 **1.4.0.3** 开始，点击标题旁的 **1.4 ↓** 可以手动检查，也可以关闭「自动检查并下载新版本」。打开管理窗口时检查 GitHub 正式版，若已是最新，12 小时后再检查。即使版本标签不变，汇流也能通过构建号识别更新。

- 更新检查通过系统网络访问 GitHub，不发送汇流的账号名称、登录文件或额度记录。
- 有更新时，汇流会验证签名、下载更新包并校验大小和 SHA-256。点击 **安装并重启** 才会安装。关闭提示可继续使用当前版本。
- 只替换当前运行路径下的汇流主程序。安装前保留旧程序备份，新程序自检失败时尝试回退。账号、登录缓存、备注、订阅日期、线路和其他偏好均保留，Codex 不重启。

<p align="center"><a href="assets/update.png"><img width="452" src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@95a32fe013b0acbb5a4a368dcec19b14b57ac4a2/assets/update.png" alt="汇流软件更新窗口，可关闭自动下载或手动检查版本"></a></p>

## 哪个账号会排在前面？

每行上方是 **5 小时剩余**，下方是 **每周剩余**。当前账号固定在顶部。选择「可用优先 · 5 小时降序」后，汇流先筛选两项都有余量的账号，再比较 5 小时余量，同分时看每周余量。

例如，A 的 5 小时额度用完了。B 剩 **80%**，C 剩 **60%**，两者周额度都还有余量。即便 C 的周余量更多，汇流也会优先选择 **B**。

<p align="center">
  <a href="https://github.com/aktansell/codex-huiliu/blob/main/assets/switch-14.gif"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@b75630586ce6b540dda9638d6c5a08b29903e210/assets/switch-14.gif" width="100%" alt="示意动画：A 额度耗尽，汇流选中 B，提前提醒后重启并核验登录。"></a>
</p>

*这是使用模拟数据的加速演示。实际切换前有 12 秒可暂停。*　[单独查看动画](https://github.com/aktansell/codex-huiliu/blob/main/assets/switch-14.gif)

## 自动切换

顶部开关默认关闭。开启后，**关闭汇流管理窗口**，后台才会检查。再次打开窗口会暂停检查。右键托盘图标可以查看状态、暂停或关闭。

- **何时切换**　当前账号任一已核实余量低于 1% 时开始查找备用账号。恰好 1% 不触发。读不到额度也不会当成零。
- **怎样选择**　按上图的可用优先规则选择，独立于列表的手动排序。没有可用账号时保留当前登录，等待复查。
- **如何续接**　切换前会再次核对额度、登录和进程归属。重启并核验成功后，能确认最近且唯一未完成的桌面对话时，尝试发送一次「继续」。没有任务时只换号。如果同一轮任务在查询备用账号时因额度耗尽停止，汇流会继续核验。用户取消或出现新任务时不会续接原任务。

> [!IMPORTANT]
> 自动切换会重启 Codex，可能中断工作。自动续接可能将原对话上下文带到新账号，请只在允许共享这些内容的账号之间启用。

## 读懂账号状态

<p align="center">
  <a href="https://github.com/aktansell/codex-huiliu/blob/main/assets/status-14.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@b75630586ce6b540dda9638d6c5a08b29903e210/assets/status-14.png" width="100%" alt="灰色行显示额度恢复倒计时，套餐到期和服务停用有独立提示，网络异常单独说明。"></a>
</p>

<p align="center">界面截图使用模拟账号　·　<a href="https://github.com/aktansell/codex-huiliu/blob/main/light.png">浅色原图</a>　·　<a href="https://github.com/aktansell/codex-huiliu/blob/main/dark.png">深色原图</a></p>

<details>
<summary><strong>额度用完、套餐到期和登录失效有什么区别？</strong></summary>

- **额度用完**　先列 5 小时倒计时，再列周倒计时。组内越早恢复越靠前。两项都耗尽时，按较晚的重置时间计算。倒计时结束后，汇流会重新核对余量。
- **Plus / Pro 到期日已过**　悬停查看日期来源。汇流依次采用本次返回的有效期、手动标注、上次登录记录。历史日期无法确认是否续费，请以账单为准。已过记录日期时遇到 401，只显示到期提示。
- **登录失效**　没有到期依据时，按提示通过官方页面重新登录。只有服务明确通知，汇流才会显示账号停用、暂停、删除或封禁。
- **连接异常**　按该行提示检查网络、代理、证书或工作区权限。未能核实的账号不会被自动选中。

</details>

## 常用设置与排查

<details>
<summary><strong>管理账号、排序和窗口</strong></summary>

- 铅笔修改本机备注，垃圾桶移除备用登录。服务未提供有效期时，可点击日期手动补录。
- 有两个以上备用账号时，可以选择按 5 小时或每周余量升序、降序排列。滚轮和键盘均可翻页。
- 界面跟随 Codex 的浅色或深色设置。左下角「切换成功后退出汇流」控制手动切换后的窗口行为。

</details>

<details>
<summary><strong>切换被阻止，或托盘显示「待核对」</strong></summary>

汇流会请求桌面端退出，必要时强制关闭已确认归属的残留进程。独立命令行、编辑器集成或无法确认的进程可能阻止切换。保存工作，退出相关客户端后重试。

看到「待核对」时，请先确认当前账号和原对话。关闭开关后再次点击，确认已核对才会归档旧记录并重新开启。需要交互授权的步骤仍需手动完成。

</details>

<details>
<summary><strong>配置系统代理和 PAC 智能分流</strong></summary>

点击右上角的 **自动线路**，选择模式后点 **检测连接** 或 **保存线路**。更换节点或端口后点刷新。汇流不会改写系统代理，也没有预设的代理目录、节点或端口。

| 模式 | 入口选择 |
| --- | --- |
| 自动 | 优先读取 Windows 设置和 PAC。系统未配置时依次查找 `HTTPS_PROXY`、`ALL_PROXY`、`HTTP_PROXY`，均为空时直连。 |
| 系统 | 只使用 Windows 对目标地址给出的分流结果，包括明确的直连规则。 |
| 手动 | 指定可信的 HTTP、HTTPS 或 SOCKS5 地址和端口。地址不支持用户名和密码。 |
| 直连 | 跳过应用层代理。系统 VPN 和虚拟网卡仍可能影响出口。 |

Windows 按登录、ChatGPT 和 API 服务分别解析 PAC。每个地址取第一条首选规则。结果冲突时会提示改用手动入口。汇流可识别系统、PAC 或环境变量提供的本机入口，并尝试显示常见代理软件的名称。代理软件没有公布入口时请手动填写。

添加账号使用 Edge 或 Chrome 的独立隐私窗口。登录组件、浏览器、额度查询和汇流重启的 Codex 使用同一份线路配置。已有窗口和从开始菜单单独启动的客户端不受控制。企业策略、客户端版本和代理节点的二次分流可能影响实际出口。

检测会向三个服务发送无账号信息的 HTTPS 请求。API 在未登录时返回 401 属正常现象。检测只确认网络可达性，无法证明账号能登录或所有请求的出口 IP 一致。

</details>

<details>
<summary><strong>用本机命令行查询余量和推荐账号</strong></summary>

图形窗口关闭后，可在解压目录用 PowerShell 查看操作说明和推荐结果。查询推荐不会切换账号。

~~~powershell
$app = (Get-Item -LiteralPath '.\Codex汇流.exe').FullName
& $app --ai-guide | ConvertFrom-Json | Select-Object -ExpandProperty data
& $app --recommend | ConvertFrom-Json | Select-Object -ExpandProperty data
~~~

推荐结果中的 `issues` 列出未能读取额度的原因、处理建议和日期来源。

使用 `--auto-status` 查看后台状态。`--auto-start` 和 `--auto-stop` 分别开启和关闭自动切换。执行手动换号命令前请先停用自动切换，确认已保存工作。

</details>

## 下载校验

请选择 **[Codex-Huiliu-1.4-Windows.zip](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip)**。GitHub 自动生成的 Source code 压缩包只包含介绍页与配图。

在下载目录运行以下 PowerShell 命令，核对输出与下方 SHA-256 是否一致。若来源或校验值无法确认，请暂停运行。

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Codex-Huiliu-1.4-Windows.zip'
~~~

`4368f753ba2a68fa134b39a3d34e5c5f5a12dc118ede20e27f8e66697ea12211`
