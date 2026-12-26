<p align="center"><a href="README.md">Simplified Chinese</a> · <strong>English</strong></p>

<p align="center">
<a href="assets/huiliu-en.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@1402b1c88ad9259650c88a151db9ecbb10db6a4b/assets/huiliu-en.png" width="100%" alt="Codex Huiliu for Windows — switch accounts and track Codex usage"></a>
</p>

<p align="center">
<strong><a href="https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip">Download for Windows x64</a></strong> · <a href="#quick-start">Quick start</a> · <a href="#updates">Updates</a> · <a href="https://github.com/aktansell/codex-huiliu/issues">Report an issue</a>
</p>

**Codex Huiliu** shows the **5-hour quota** and **weekly quota** for each Codex account. Pick an account yourself or let Huiliu switch when a quota runs out.

Requires Windows 10 or 11 x64 and the official Codex desktop app with file-based login storage. The ZIP includes .NET 10.

Huiliu is an independent project with no affiliation to OpenAI.

**Build 1.4.0.12** fixes missed resumes in long chats. Huiliu retries quota checks after a restart. Use the refresh button at the top to check all accounts immediately.

## Quick start

1. Sign in to Codex with your usual account.
2. [Download the Windows ZIP](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip). Extract it and run the only `.exe` in the folder.
3. Click **EN** next to the version number to switch to English.
4. Select **Add account** and sign in through the browser. Your original account stays active.
5. Select a backup account. **Save your work**, then click **Switch**.

Codex restarts with the selected account. Your local projects and settings stay in place. Cloud history and permissions stay separate.

From build **1.4.0.4**, the language button switches between English and Simplified Chinese. Huiliu remembers your choice.

<p align="center"><a href="assets/dark-en.png"><img src="https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@95a32fe013b0acbb5a4a368dcec19b14b57ac4a2/assets/dark-en.png" width="652" alt="Huiliu in English with sample accounts and the language button next to the version"></a></p>

## How Huiliu picks an account

The active account stays at the top. Each bar shows the percentage left. The **5-hour quota** appears above the **weekly quota**.

Choose **Available first · 5-hour ↓** to put usable accounts first. Both quotas must be above zero. The highest 5-hour quota wins. The weekly quota breaks ties.

| Account | 5-hour quota | Weekly quota | Result |
| --- | ---: | ---: | --- |
| A | 0% | 52% | Waiting for a reset |
| B | **80%** | 12% | **Selected** |
| C | 60% | 90% | Less 5-hour quota than B |

![Auto-switch from A to B with sample quotas](https://cdn.jsdelivr.net/gh/aktansell/codex-huiliu@42f0798b1eb16319394c870e4a7dda4d702c032b/assets/switch-14-en.gif)

*This demo uses sample accounts and runs at a faster speed. You have 3 seconds to pause a real switch.*

## Automatic switching

**Auto-switch** is off by default. Once enabled, the tray app can check quotas when the manager is **closed or idle for 3 seconds**. It waits for sign-in, edits and manual switches to finish. Controls may be briefly unavailable during a check.

### When Huiliu checks quotas

| Account state | Check frequency |
| --- | --- |
| New account or missing snapshot | Once to fetch quotas, plan and subscription dates |
| Healthy standby account | Shows the last verified values. Checks again before switching as needed |
| Expired subscription, invalid sign-in or incomplete result | Once each time you reopen the manager. Sorting and language changes do not trigger another check. |
| Click the refresh button at the top | Check quotas, plans and available subscription dates for every account, including accounts waiting for a reset. |
| Quota exhausted | Uses a local countdown and checks again at reset |

With auto-switch enabled, a local usage-limit event from Codex Desktop triggers an online check of the active account. Huiliu also checks once an hour as a fallback. If the listener is unavailable, it checks every 15 to 180 seconds instead. Usage on other devices may only appear after the next check.

Snapshots in `%LOCALAPPDATA%\CodexHuiliu\QuotaSnapshotsV1` contain quota values, dates, plan, status and an account matching digest. They contain no login tokens or chat content.

### When a switch happens

| Condition | What happens |
| --- | --- |
| Either quota falls below 1% | Huiliu looks for a backup using the rule above. Manual sorting has no effect. |
| One quota is exactly 1% or unknown | That quota alone cannot trigger a switch. |
| No backup qualifies | You stay signed in. Huiliu checks again later. |
| A backup qualifies | A tray alert gives you 3 seconds to pause. Right-click the tray icon to do so. |

Huiliu rechecks both quotas, your login and running processes before switching. After restart, it verifies the new login.

**Will my task resume?**

- If exactly one task needs to resume, Huiliu tries to queue one request to continue in Chinese before restarting Codex. The desktop app processes the request when it opens the original chat.
- Canceling a task or starting a different one stops the handoff. Manual switches never send messages.
- Huiliu looks farther back for the start of long tasks. After a restart, it verifies the account and the new turn in the original chat. It retries quota checks if the service is temporarily unavailable.
- After a verified switch, Huiliu waits about three minutes for the original chat to resume if its history is available. If no new turn is detected, the attempt is archived as unconfirmed. Check the chat and queue. Huiliu will not resend the request. An account mismatch still pauses switching.

> [!IMPORTANT]
> Switching restarts Codex and may interrupt your work. Resuming a task can share conversation context with another account. Enable this only if both accounts may access that content.

## Account status

[Light theme](assets/light-en.png) · [Dark theme](assets/dark-en.png) · Sample accounts

| Status | What to do |
| --- | --- |
| Quota exhausted | Check the countdown in the gray row. If both quotas run out, the later reset applies. |
| Plus or Pro date passed | Hover over the date to see its source. Check billing to confirm renewal. |
| Login expired | Follow the prompt to sign in again. |
| Connection error | Check the network, proxy, certificate or workspace access shown in the row. |

5-hour countdowns appear before weekly countdowns. Earlier resets come first within each group.

Date sources, in order of priority, are the service, your manual entry and the last login record. A past date takes precedence over HTTP 401.

Huiliu only reports a ban or suspension when the service confirms it.

## Updates

From build **1.4.0.3**, click **1.4 ↓** to check for updates. Huiliu compares build numbers even when the release tag stays the same.

1. By default, Huiliu checks GitHub when you open the window. If you are up to date, the next check is due in 12 hours.
2. Huiliu downloads a newer build and checks the file size and SHA-256 hash.
3. Click **Install & restart** to install. Close the dialog to keep using your current build.

Only Huiliu restarts. Your accounts, login data, notes, dates and settings stay in place.

Huiliu backs up the old executable first. If the new build fails its startup test, Huiliu tries to restore the backup.

[Update dialog](assets/update-en.png) · [Release notes](https://github.com/aktansell/codex-huiliu/releases/tag/v1.4)

**No version button?** [Download the latest ZIP](https://github.com/aktansell/codex-huiliu/releases/latest). Quit Huiliu and its tray app. Replace only the executable in the original folder, then reopen Huiliu.

You can disable automatic checks and downloads in **Updates**. Update checks use the system connection. They send no account names, login files or quota records to GitHub.

## Settings and troubleshooting

<details>
<summary><strong>Manage accounts and the window</strong></summary>

- Use the pencil to edit a local label. Use the trash icon to remove a saved backup login.
- Click the subscription date to enter one if the service has no date.
- With at least two backups, you can sort by either quota in ascending or descending order.
- Huiliu follows the Codex light or dark theme. Clear **Quit after switching** to keep the window open after a manual switch.

</details>

<details>
<summary><strong>A switch is blocked or the tray shows Review</strong></summary>

Huiliu asks Codex to quit first. It may force-close remaining processes that it can link to that desktop instance.

Separate command-line sessions, editor integrations or unidentified processes can prevent switching. Save your work and close the relevant clients before retrying.

If you see **Review**, check the active login and original conversation. Turn **Auto-switch** off and back on, then confirm the previous result. Avoid submitting the task twice.

</details>

<details>
<summary><strong>Network and PAC settings</strong></summary>

Click the route button, choose a mode, then click **Test** or **Save**.

| Mode | How Huiliu connects |
| --- | --- |
| Auto | Uses Windows proxy and PAC settings first. If absent, checks `HTTPS_PROXY`, `ALL_PROXY`, then `HTTP_PROXY`. Falls back to a direct connection. |
| System | Follows Windows rules for each destination, including direct connections. |
| Manual | Accepts a trusted HTTP, HTTPS or SOCKS5 address and port. Omit credentials. |
| Direct | Skips application proxies. A VPN can still affect routing. |

Windows evaluates PAC rules for sign-in, ChatGPT and the API separately. Choose a manual route if the results conflict.

Huiliu uses the selected route for browser sign-in, quota checks and Codex instances it launches. Existing clients keep their previous settings.

The test checks connectivity without account credentials. HTTP 401 can occur during this test. A successful check cannot guarantee sign-in or a shared exit IP.

</details>

<details>
<summary><strong>Local PowerShell commands</strong></summary>

Close the Huiliu window. Run the following in PowerShell. Paste the full path to the extracted Huiliu executable when prompted.

~~~powershell
$app = (Read-Host 'Full path to the Huiliu executable').Trim('"')
& $app --ai-guide | ConvertFrom-Json | Select-Object -ExpandProperty data
& $app --recommend | ConvertFrom-Json | Select-Object -ExpandProperty data
~~~

The guide is in Chinese. Recommendations never switch accounts. See `issues` for quota errors and suggested actions.

| Command | Action |
| --- | --- |
| `--auto-status` | Show the current tray status |
| `--auto-start` | Enable automatic switching |
| `--auto-stop` | Disable automatic switching |

Save your work and turn off automatic switching before requesting a manual switch from the command line.

</details>

Keep login files, verification codes and authorization links private.

## Verify the download

Choose [Codex-Huiliu-1.4-Windows.zip](https://github.com/aktansell/codex-huiliu/releases/download/v1.4/Codex-Huiliu-1.4-Windows.zip). GitHub's source archives contain only documentation and images.

Run this command in the download folder. Compare the output with the SHA-256 hash below. If they differ, do not run the executable.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Codex-Huiliu-1.4-Windows.zip'
~~~

`2375da30198fa68cb6483f4f60eefc1d5e637762956b9ae467eae01e9624f86f`
