![Vadana Onliner 3.0](assets/banner.svg)

<p align="center">
  <a href="README.fa.md"><b>راهنمای فارسی</b></a>　·　
  <a href="https://github.com/iArvin0/Vadana-Onliner/releases"><b>Get the latest release</b></a>　·　
  <a href="https://github.com/iArvin0/Vadana-Onliner/issues">Support</a>　·　
  <a href="LICENSE.md">License</a>
</p>



**Vadana Onliner** is an independent Windows app for students using Vadana. Scan your timetable, choose today’s classes and leave the app running in the system tray. It attempts to open each selected meeting on schedule and closes the window it manages at the end.

<p align="center"><b>Windows 10 &amp; 11</b>　·　 Persian &amp; English　·　 Solar Hijri calendar　·　 No browser extension</p>

## From install to your first class

1. Open [Releases](https://github.com/iArvin0/Vadana-Onliner/releases), find **Latest** and expand **Assets**.

| Choose | What to do |
| --- | --- |
| **Setup.exe** · Recommended | Run the installer, then open Vadana Onliner from Start. |
| **Portable.zip** | Extract the entire archive and run **VadanaOnliner.exe** from that folder. |
| **Upgrading?** | After class, open **About & Updates** and check for updates. Quit from the tray before installing manually. |

2. On **Today**, click the server name. Search for your campus or use **Direct link**. Verify the host and term before signing in.
3. Select **Sign in & scan**. Sign in only on the university website. Compare the imported classes with your official timetable.
4. Enable **Auto-join** for today’s classes. Open **Today’s checklist** to review planned entry and exit times, check connectivity and test notifications.

> **Selections reset at midnight in Tehran.** Keep your PC awake, online and running the app. Check attendance with your institution. Opening a meeting does not guarantee credit.

![Today with sample courses](assets/app-en.png)

## Requirements and Adobe Connect

Use 64-bit Windows with .NET Framework 4.8 and [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). For desktop meetings, [install Adobe Connect from Adobe](https://helpx.adobe.com/adobe-connect/connect-downloads-updates.html). **Auto** prefers the installed app. Choose **Web** for rooms that support browser entry.

## What’s new in version 3

| Where | What you can do |
| --- | --- |
| Today | Focus on the current or next class. Pin Mini Mode above other windows. |
| Schedule | Search by course, weekday or time. Set an entry delay, early exit and audio preference per course. |
| Calendar & export | Print the week to PDF, open one event in Google Calendar or export 1–20 weeks as an ICS file. |
| Settings | Enable daily scans, the desktop widget, 5/10/15-minute reminders and sleep prevention during meetings. |
| Activity | Review recent sessions, estimated connection time and errors. Optionally check portal response time every 90 seconds. |

## Explore the app

Expand a section to see the interface with sample data.

<details>
<summary><b>Quick start and privacy</b></summary>

![Quick start and privacy](assets/welcome-en.png)

</details>

<details>
<summary><b>Today’s checklist</b></summary>

![Today’s checklist](assets/check-en.png)

</details>

<details>
<summary><b>Search and course settings</b></summary>

![Search and course settings](assets/schedule-en.png)

</details>

<details>
<summary><b>Solar Hijri calendar</b></summary>

![Solar Hijri calendar](assets/month-en.png)

</details>

<details>
<summary><b>Focus Mode</b></summary>

![Focus Mode](assets/focus-en.png)

</details>

<details>
<summary><b>Mini Mode, desktop widget and tray</b></summary>

<p align="center"><img src="assets/mini-en.png" width="50%" alt="Mini Mode"> <img src="assets/tray-en.png" width="33%" alt="Tray"></p>
<p align="center"><img src="assets/widget-en.png" width="42%" alt="Widget"></p>

</details>

<details>
<summary><b>Campus search and direct links</b></summary>

The [Vadana Map](https://vadamap.ec.iau.ir/#/) directory covers term 4051. Paste the official university link to select another term. Only the active server runs auto-join.

<img src="assets/campus.png" width="49%" alt="Campus search"> <img src="assets/direct.png" width="49%" alt="Direct link">

</details>

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Courses are missing | Clear dashboard filters and rescan. Restore the previous timetable in Settings if needed, then reselect today’s sessions. |
| A class won’t open | Run checks in Activity. Sign in again if the session expired. For manual entry, use **Open Vadana in browser** from the tray. |
| Windows restarted | Enable **Launch on sign-in**. Recovery depends on signing into Windows, a valid university session and time remaining in the selected class. |
| The timetable changed | After the first scan, enable saved sign-in and daily scans. Reselect rescheduled classes. The calendar may include holidays or canceled sessions. |

## Privacy and support

- Turn off saved sign-in on shared computers. WebView2 manages sign-in in a local profile. Schedules and diagnostic logs stay on your device. Clear the account and history in Settings before uninstalling.
- **Activity → Support report** previews warning and error counts before sharing with GitHub. You submit the final [issue](https://github.com/iArvin0/Vadana-Onliner/issues). Your username and text will be public. Never include passwords, student IDs or private class links.
- The installer is unsigned. Use the official release page and compare the SHA-256 digest against the value displayed next to the asset.

Free for personal, non-commercial use under the [application license](LICENSE.md). [Vazirmatn font license](OFL-Vazirmatn.txt) · This public repository hosts distribution materials and documentation. The application source is private.
