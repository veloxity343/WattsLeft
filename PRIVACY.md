# Privacy

WattsLeft shows your devices' battery levels. Everything it learns about you and your devices stays on your PC. It has no accounts, no analytics and no crash reporting, and it never sends your data anywhere.

## What it reads

WattsLeft reads your devices' names, battery levels and charging state. It reads Bluetooth addresses to tell devices apart, and it only ever reads from devices; it never changes their settings.

## What it stores on your PC

| What | Where | Kept for |
|---|---|---|
| Battery history: each device's name and battery readings | `%LOCALAPPDATA%\WattsLeft\battery.csv` | 90 days |
| A readable log of changes, for bug reports | `%LOCALAPPDATA%\WattsLeft\history.log` | 30 days |
| Errors, if any | `%LOCALAPPDATA%\WattsLeft\error.log` | Newest 1 MB |
| "Still running" time, to close history neatly after a crash | `%LOCALAPPDATA%\WattsLeft\battery.alive` | Overwritten every 30 seconds |
| Battery levels for other apps, only if you turn on **Share battery levels** | `%LOCALAPPDATA%\WattsLeft\status.json` | Deleted when you turn it off |
| The last diagnostics report, only if you make one | `%LOCALAPPDATA%\WattsLeft\diagnostics.txt` | Replaced each time |
| Settings, including device names you've given | Registry: `HKEY_CURRENT_USER\Software\WattsLeft` | Until you change them |

These are ordinary files in your Windows account's own folder. `status.json` is there for other apps on your PC to read, such as a Rainmeter skin; it isn't sent anywhere.

A diagnostics report is only shared if you choose to attach it to a bug report yourself. Bluetooth addresses in it are partly masked.

## What goes online

Only the update check, and only if you turn it on. WattsLeft asks the first time it starts, and you can change your answer any time with **Check for updates** in Settings.

- **While it's on**, WattsLeft makes one HTTPS request a day to github.com, to find out which release is the latest. The request carries nothing about you or your devices. GitHub sees your IP address, as it would for any website; see [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **An update** is downloaded from WattsLeft's release on GitHub, only after you say yes.
- **While it's off**, WattsLeft makes no connections at all.

## Removing your data

Exit WattsLeft, then delete the folder `%LOCALAPPDATA%\WattsLeft` and the registry key `HKEY_CURRENT_USER\Software\WattsLeft`. **Open folder**, under **Your data** in Settings, opens the folder for you. [Uninstalling](docs/wiki/getting-started.md#uninstalling) has the full steps.

## Questions

Ask in [Discussions](https://github.com/veloxity343/WattsLeft/discussions). Any change to this page can be seen in [its history](https://github.com/veloxity343/WattsLeft/commits/main/PRIVACY.md).
