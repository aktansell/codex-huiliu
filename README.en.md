<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
<a href="assets/huiliu-en.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@1402b1c88ad9259650c88a151db9ecbb10db6a4b/assets/huiliu-en.png" width="100%" alt="Codex Huiliu for Windows — switch accounts and track Codex usage"></a>
</p>

<p align="center">
<strong><a href="https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip">Download for Windows x64</a></strong> · <a href="#quick-start">Quick start</a> · <a href="#updates">Updates</a> · <a href="https://github.com/aktansell/codex-huiliu/issues">Report an issue</a>
</p>

**Codex Huiliu** is a Windows account switcher and quota monitor for Codex. Compare 5-hour and weekly balances, see when limits reset, and choose which account to use next.

Requires Windows 10 or 11 x64 and the official Codex desktop app with file-based login storage. The ZIP includes the .NET 10 runtime.

**Language** · Starting with build **1.4.0.4**, click **EN** beside the version to use English. Click **中文** to switch back. Huiliu remembers your choice on this PC. Codex stays open.

<p align="center"><a href="assets/dark-en.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@95a32fe013b0acbb5a4a368dcec19b14b57ac4a2/assets/dark-en.png" width="652" alt="Huiliu in English with sample accounts and the language button next to the version"></a></p>

Huiliu is an independent third-party project with no affiliation to OpenAI.

## Quick start

1. **Launch.** Sign in to Codex first. Extract the Windows ZIP and run `Codex汇流.exe`.
2. **Add an account.** Select **Add account** and complete sign-in on the official login page. Your original Codex account stays active.
3. **Switch.** Save your work, choose an account with quota, and click **Switch**. Codex restarts with the selected account. Your local projects and settings stay in place. Cloud history and permissions remain separate.

Keep your login files, verification codes and authorization links private.

## Updates

**Upgrading from a build without the version button?** Download the [latest Windows ZIP](https://github.com/aktansell/codex-huiliu/releases/latest) once. Exit the manager and its tray worker. Replace only `Codex汇流.exe` in the original folder. Reopen Huiliu and check your auto-switch preference. You can leave Codex open.

From build **1.4.0.3**, click **1.4 ↓** beside the title to check manually or turn off automatic checks and downloads. Huiliu checks GitHub when the manager opens and periodically while open. After a successful check with no update, the next check is due in 12 hours. The build number can increase within the same release tag.

- Update requests use the system network and send no Huiliu account names, login files or usage records.
- Huiliu checks the signed release information, downloads a newer package and verifies its size and SHA-256 digest. Click **Install & restart** to install. Closing the dialog leaves the current version in place.
- Only the running Huiliu executable is replaced. Huiliu keeps a backup and attempts to roll back if the new executable fails its self-test. Codex stays open. Saved accounts, notes, subscription dates, network preferences and local projects are preserved.

[Update dialog](assets/update-en.png) · [Release notes](https://github.com/aktansell/codex-huiliu/releases/tag/v1.4)

## How Huiliu picks an account

The top bar shows the remaining 5-hour quota. The bottom bar shows the remaining weekly quota. The current account stays at the top. With **Available first · 5-hour ↓**, accounts with both balances available come first. The higher 5-hour balance wins, with weekly balance as the tiebreaker.

When A runs out, B has 80% left for the 5-hour window and C has 60%. Both have weekly quota, so B wins even though C has more weekly quota.

![Illustration of an automatic switch from A to B with sample balances](https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@42f0798b1eb16319394c870e4a7dda4d702c032b/assets/switch-14-en.gif)

*Accelerated illustration using sample accounts. The actual pause window is 12 seconds.*

## Automatic switching

**Auto-switch** is off by default. Turn it on and close the manager window to let the tray worker check quotas. Reopening the manager pauses checks. Right-click the tray icon to check its status, pause or turn it off.

- A verified balance below 1% in either window triggers a check. Exactly 1% and unknown balances do not trigger it.
- The worker ranks accounts as described above regardless of the manual list order. If no backup qualifies, it keeps the current account. Otherwise, you have 12 seconds to pause before Huiliu rechecks the quota, login and running processes.
- After a successful restart, Huiliu may send “继续” (continue) once when it identifies one unfinished desktop conversation. It checks that the same turn is still eligible. It will not automatically resume a task you canceled.

> [!IMPORTANT]
> Switching accounts restarts Codex and may interrupt work. Automatic continuation can carry conversation context to another account. Enable it only when both accounts may use that context.

## Account status

[Light theme](assets/light-en.png) · [Dark theme](assets/dark-en.png) — screenshots use sample accounts.

- **Quota exhausted.** Gray rows show the time until reset. A 5-hour countdown comes before a weekly countdown. If both are empty, the later reset determines when to recheck.
- **Subscription date passed.** Hover over the date for its source. A service date takes precedence over a manual note, followed by the login record. Check billing to confirm a renewal. When a recorded paid period has passed, the date takes precedence over a simultaneous 401.
- **Login or network issue.** Follow the row's guidance. An unverified account cannot be selected automatically. Network errors alone do not establish account suspension.

<details>
<summary><strong>Manage accounts and troubleshoot switching</strong></summary>

Use the pencil to edit a local label and the trash icon to remove a backup login. Click the subscription date to enter a correction if no date is available from the service. The list menu also lets you sort by either balance in ascending or descending order.

Save your work before switching. Huiliu may force-close remaining processes it identifies as belonging to the Codex desktop instance. Separate CLI or editor sessions can block a switch. If you see **Review**, check the active login and conversation before resetting the switch. Avoid submitting the same task twice.

</details>

<details>
<summary><strong>Network and PAC settings</strong></summary>

Open **Auto route**. Choose automatic, system, manual or direct mode and select **Test** to test. Automatic mode checks Windows and PAC settings before using proxy environment variables. System mode honors system routing, including direct access. Manual mode accepts HTTP, HTTPS or SOCKS5 without embedded credentials. Direct mode skips app-level proxies.

Sign-in, quota requests and Codex instances launched by Huiliu use the selected route. Previously opened clients, VPNs and upstream routing may affect the exit IP. Update checks use a separate system connection.

</details>

<details>
<summary><strong>Local commands</strong></summary>

Close the manager window first. Run these commands in PowerShell from the app folder. A recommendation does not switch accounts.

~~~powershell
$app = (Get-Item -LiteralPath '.\Codex汇流.exe').FullName
& $app --ai-guide | ConvertFrom-Json | Select-Object -ExpandProperty data
& $app --recommend | ConvertFrom-Json | Select-Object -ExpandProperty data
~~~

The `issues` array reports quota errors and suggested actions. Use `--auto-status` to inspect the worker, `--auto-start` to enable it or `--auto-stop` to disable it. Stop automatic switching before requesting a manual switch from the CLI.

</details>

## Verify the download

Choose **Codex-Huiliu-1.4-Windows.zip**. GitHub's source archives contain only documentation and images. Compare the ZIP's SHA-256 digest with the value below.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Codex-Huiliu-1.4-Windows.zip'
~~~

`4368f753ba2a68fa134b39a3d34e5c5f5a12dc118ede20e27f8e66697ea12211`
