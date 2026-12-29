![Vadana Onliner 2.1 for Windows](assets/banner.svg)

<p align="center">
  <a href="README.fa.md"><b>راهنمای فارسی</b></a>　·　
  <a href="https://github.com/iArvin0/Vadana-Onliner/releases"><b>Releases</b></a>　·　
  <a href="https://github.com/iArvin0/Vadana-Onliner/issues">Report an issue</a>
</p>

**Vadana Onliner** is an independent Windows app for students using Vadana. Scan your timetable, turn on **Auto-join** for today’s classes, and keep the app in the system tray. At class time it opens the selected meeting and manages the scheduled exit.

<p align="center"><b>498 campuses</b>　 /　 <b>59 numbered servers</b>　 /　 <b>Persian &amp; English</b></p>

![Today’s classes in dark mode with sample data](assets/app-en.png)

## New in 2.1

![Mini Mode with sample classes](assets/mini-en.png)

Choose **Mini** on Today to see the next class and toggle Auto-join. **Expand** restores the previous window size.

- **Daily scan** checks for new or rescheduled classes while the app is running. Enable saved sign-in and scan once first. Review your selections after time changes. If courses appear to be missing, the previous schedule stays in place until you scan manually.
- **Reminders** appear 5, 10 or 15 minutes before selected classes. Use the alert to view the class or open its course page.
- **Keep awake** optionally prevents automatic sleep during a managed session. It cannot wake a sleeping PC.
- **About & Updates** shows release notes before installation.

## Install or update

Open **[Releases](https://github.com/iArvin0/Vadana-Onliner/releases)** and expand **Assets** under **Latest**.

| Choose | What to do |
| --- | --- |
| **Setup.exe** · Recommended | Quit the running app from the tray, then run the installer. |
| **Portable.zip** | Extract the entire archive and launch **VadanaOnliner.exe** from that folder. |
| **Already installed?** | Open **About & Updates → Check for updates** after your meeting ends. |

Requires Windows 10 or 11 (x64), .NET Framework 4.8 and [Microsoft WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). No browser extension is required.

## Connect your campus

1. On **Today**, click the server name next to **Sign in & scan**.
2. Search by campus, province or server number. Alternatively, choose **Direct link**, paste your numbered Vadana URL and review the destination.
3. Sign in on the university page. After the scan, check the session times and enable **Auto-join** for each class you want today.

| Find your campus | Use a direct link |
| :---: | :---: |
| ![Searching campuses by province](assets/campus.png) | ![Previewing the server and term](assets/direct.png) |

The directory uses [Vadana Map](https://vadamap.ec.iau.ir/#/) for term **4051**. Campuses can share a server. Sign-in profiles, schedules and diagnostics are separated by server. Only the active server runs auto-join. To use another term, paste its official URL, for example `https://vadana02.ec.iau.ir/4051`, with the correct term number. Electronic campus and national courses open through separate external links.

## During class

<img align="right" src="assets/tray-en.png" width="225" alt="System tray shortcuts">

- **Auto** prefers the installed [Adobe Connect desktop app](https://helpx.adobe.com/adobe-connect/connect-downloads-updates.html). Install it separately for desktop meetings.
- **Web** uses the built-in browser when the room supports it.
- **Settings** lets you adjust the retry interval, mute audio, minimize meetings and back up preferences without credentials.
- Keep Windows awake and online. Click the tray icon for the countdown and shortcuts. Turn off Auto-join to stop a managed session.

<br clear="all">

> Selections reset daily using Tehran time. Connection duration is an estimate. Only your university can confirm attendance.

## Troubleshooting

<details>
<summary><b>My class does not open</b></summary>

Run **Activity → Run checks** to check the selected portal, GitHub connectivity and Adobe installation. Confirm the server and term, sign in again and rescan. If the room requires the desktop app, choose it in Settings.

</details>

<details>
<summary><b>How do I share a diagnostic report?</b></summary>

Open **Activity → Support report → Latest issue**. Review the preview, copy only the relevant lines and open a [GitHub issue](https://github.com/iArvin0/Vadana-Onliner/issues). Reports are not sent automatically. Never post your student ID, password, cookies or private meeting links.

</details>

## Privacy and license

Use saved sign-in only on your own PC. WebView2 manages saved credentials locally. This public repository distributes the app and documentation. The application source is private.

Free for personal, non-commercial use under the [license](LICENSE.md). [Vazirmatn font license](OFL-Vazirmatn.txt).
