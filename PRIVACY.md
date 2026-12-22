# Data and privacy

*[Lire en français](CONFIDENTIALITE.md)* — Updated: 22 December 2026

**StarTrace works on your PC.** It has no account, no advertising, no
analytics and no server of its own. Your logs, telemetry and statistics are
never sent to us.

## What StarTrace does

StarTrace helps you understand a Star Citizen incident, displays your live
session and prepares a support file that you may choose to share. It does not
modify game files and sends no commands to the game.

Its limits: findings are cautious and can be wrong, and some features depend
on what the game writes or transmits.

## What it reads

| Data | When | What is kept |
| --- | --- | --- |
| Game and launcher logs, latest crash report | When you run a diagnostic; the launcher log and crash report are also read on startup | The diagnostic result, not the logs |
| PC configuration (DxDiag) | When you request it | The full report, which contains your PC name |
| Local game telemetry: ship, character, mission, connection, and personal data such as handle, balance, location or CrimeStat | If you enable it in the game and connect the Companion, which can then reconnect by itself if you save the passphrase | Nothing, unless you enable statistics |
| Play statistics: time, ships, travel, locations, balance, contracts, deaths, CrimeStat, server quality | Only if you enable recording | The history, without your handle |
| Telemetry passphrase | When you enter it | In Windows Credential Manager, if the "remember" box is ticked |

Personal data is hidden by default in the Companion.

## Where it is kept, and for how long

Everything is in `%APPDATA%\StarTrace` on your PC, except the passphrase,
which is entrusted to Windows. Data stays until you erase it or a new report
replaces it. StarTrace does not encrypt it: anyone with access to your Windows
session can read it.

## What goes over the Internet

- **Updates**: StarTrace reads a file on GitHub to find the latest version, on
  startup or on request. You can turn this off in Settings. The installer is
  downloaded only if you click.
- **Service status**: StarTrace reads the public Roberts Space Industries
  status page, on startup or when you refresh it.
- **News** (since version 1.16.0): StarTrace reads the public feed of the
  official Star Citizen YouTube channel, only when you open the "Statut RSI"
  screen or refresh it.

As with any website, GitHub, Roberts Space Industries and YouTube (Google)
then see your IP address. StarTrace sends them nothing else about you or your game.

## What you share

A support file is created only at your request, on your PC. It is anonymised
by default, but no anonymisation is perfect: **review it before sending it.**
The full, non-anonymised export warns you before it is created. Telemetry and
statistics are never included.

## Erasing everything

**Paramètres → Mes données → Tout effacer** (Settings → My data → Erase all)
removes history, statistics, the PC report and the passphrase (since version
1.14.0). Your settings and files already exported to `Documents\StarTrace`
remain: delete them yourself if needed.

Do this **before uninstalling**: uninstalling may leave this data on your PC.

## Contact

For support, questions or requests about your data:
**contact@33011digital.com**

Your message and address are used only to reply to you, and are deleted on
request. Please do not attach non-anonymised logs. Data controller:
Rooot3301, author of StarTrace. Because StarTrace sends us nothing, we cannot
view or erase the data on your PC remotely.

---

StarTrace is an independent fan-made tool, neither endorsed by nor affiliated
with Cloud Imperium Games or Roberts Space Industries.
