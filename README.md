<div align="center">

<img src="docs/icon.png" width="128" alt="Ilot icon">

# Ilot

**Your music, your day and your tools, in the notch of your Mac.**

<a href="https://github.com/nwarinhooo/Ilot-app/releases/latest/download/Ilot.dmg"><img src="docs/download-en.png" width="300" alt="Download Ilot for Mac"></a>

macOS 15 or later · Apple silicon and Intel · 7 languages

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/home.png"><img src="docs/ilot-en.webp" alt="Ilot in 20 seconds: the notch opens, plays music with lyrics, shows sound and brightness, takes files and places windows"></picture>

</div>

## Watch the video, with sound

https://github.com/user-attachments/assets/ed405f7d-2961-474a-b1c4-4146c7d533da

<sub><a href="docs/ilot-en.mp4?raw=true">Download the video in full quality</a></sub>

## Install in three steps

| 1. Drag | 2. Allow | 3. Follow the guide |
|---|---|---|
| Open **Ilot.dmg** and drag Ilot to **Applications**. | Open Ilot: macOS blocks it. Click **Done**, then **System Settings › Privacy & Security › Open Anyway**. | Pick your language and your permissions. Ilot asks once, then never again. |

Step 2 is needed because Ilot is an internal app that Apple has not notarized. macOS asks only the first time you install it. Only install a file that comes from this page.

**Updating:** Ilot tells you when a new version is out. Click **Update now**: it installs itself and opens again. Your settings and permissions are kept. If your version is older than 1.2.1, download the app once more from here; after that, updates are automatic.

## What it does

<table>
<tr>
<td width="50%"><img src="docs/music.png" alt="Music with synced lyrics"><br><b>Music</b><br>Cover, controls and synced lyrics. Spotify, Music, VLC and browsers.</td>
<td width="50%"><img src="docs/lock.png" alt="Player on the lock screen"><br><b>Lock screen</b><br>The song and its lyrics, even when your Mac is locked.</td>
</tr>
<tr>
<td><img src="docs/calendar.png" alt="Calendar, month view"><br><b>Calendar</b><br>Your month, your day, your reminders, and a button to join calls.</td>
<td><img src="docs/tasks.png" alt="Tasks with due dates"><br><b>Tasks and notes</b><br>Due dates, filters, a trash, and as many notes as you like.</td>
</tr>
<tr>
<td><img src="docs/drop.png" alt="File actions"><br><b>File drop</b><br>Drag a file to the notch: AirDrop, iCloud, compress, convert, cut out, read text.</td>
<td><img src="docs/windows.png" alt="Window zones"><br><b>Windows</b><br>Drag a window to the notch and release it on one of ten zones.</td>
</tr>
<tr>
<td><img src="docs/weather.png" alt="Hourly weather"><br><b>Weather</b><br>Hour by hour, for the city you choose.</td>
<td><img src="docs/focus.png" alt="Pomodoro timers"><br><b>Focus</b><br>Five timers you can adjust and attach to a task or an event.</td>
</tr>
</table>

Also: sound and brightness shown in the notch instead of the macOS display, wellness counters, clipboard history, calculator, translation, Bluetooth batteries, system stats, pull requests, Claude Code sessions.

## Permissions

All optional. Without one, the matching feature simply stays off. Reopen the guide any time from the menu bar icon.

| Permission | Used for |
|---|---|
| Accessibility | Sound and brightness keys, window zones. Text keys are never read. |
| Calendars, Reminders | Showing your day |
| Bluetooth | Batteries, connecting devices |
| Automation | Dark mode button, shuffle in Spotify or Music |
| Full Disk Access | Notifications module only. Broad permission, skip it if unsure. |

## Privacy

No account, no server, no tracking. Only these requests leave your Mac:

- the city you typed, to [Open-Meteo](https://open-meteo.com) (weather);
- title and artist of the song, to [LRCLIB](https://lrclib.net) (lyrics, can be turned off);
- the track ID, to Spotify (cover, only when you use Spotify);
- a request to GitHub, to know if a new version is out (can be turned off);
- GitHub, GitLab or Bitbucket for your pull requests, only if you add a token. Tokens are stored in the Keychain.

## Good to know

- Now playing, brightness and the lock screen rely on private macOS interfaces. A macOS update can break them until the next version of Ilot.
- Lyrics come from a community database; some songs are missing.
- Updates are installed only if they are signed with the same certificate as your copy.

<sub>Weather data by [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0). The images show made-up data.</sub>
