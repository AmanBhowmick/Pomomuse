<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo.png" width="104" alt="Pomomuse headphones logo">
  </picture>
</p>

<h1 align="center">Pomomuse</h1>

<p align="center"><strong>A Windows focus timer that keeps your music in step with your breaks.</strong></p>
<p align="center">Windows x64 &nbsp; · &nbsp; Works offline &nbsp; · &nbsp; No account required</p>

<p align="center">
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#music-sync">Music Sync</a> &nbsp; · &nbsp;
  <a href="#focus-history">Focus history</a> &nbsp; · &nbsp;
  <a href="https://github.com/AmanBhowmick/Pomomuse/releases">Releases</a>
</p>

> **Private testing** · There’s no public download yet. Windows builds will appear under [Releases](https://github.com/AmanBhowmick/Pomomuse/releases) when available.

![A three-hour Pomomuse session with 17 minutes and 42 seconds left in the first focus block. The timeline separates focus, short breaks and long breaks.](images/focus.png)

## Plan a session

Tell Pomomuse how much time you have, from one minute to twelve hours. Start with 25 minutes of focus and a five-minute break, or choose **Custom** to set your own rhythm.

- **Edit one block.** Select a colored segment on the timeline to change its duration. **Session total** shows the final length, including breaks.
- **Save a preset.** Keep a favorite schedule for your next study session or workday.
- **Choose when to move on.** Let phases advance automatically or turn on **Confirm each transition**.
- **Pick up where you left off.** After reopening the app, resume a saved session or discard it. Time away stays out of your focus total.

## Music Sync

Let a pause in your music signal the start of a break. Prefer quiet while you work? Choose **Chill** to play music during breaks instead.

![Music Sync with Focus selected, sample playback controls and the volume slider at 47 percent.](images/music.png)

1. Start a track in a player that supports Windows media controls.
2. Open **Music**, select **Refresh**, then choose your player.
3. Turn on **Music Sync**, choose **Focus**, **Chill**, **Continuous** or **Custom**, and select **Save music settings**.

Pomomuse only resumes playback it paused during the session. Available controls depend on the player. Changing a browser’s volume can affect other tabs.

## Focus history

See how much time you spent focusing, including time worked before you skipped or ended a block. Select a day to see individual sessions, or set your own daily goal for a streak.

![The Moonrise theme showing a year of sample activity, a weekly summary and a 25-minute daily streak goal.](images/history.png)

*Screenshots show the Windows app with sample activity and simulated music playback.*

## Make it yours

![Moonrise, Evergreen, Porcelain and Sandstone color palettes alongside the custom colors option.](images/themes.png)

Choose a theme or set your own colors. Customize reminder cards, move them away from your work, and use the tray or optional global shortcuts to control a session.

<details>
<summary><strong>See the floating clock</strong></summary>

Choose local time or the Pomodoro countdown. Turn the clock on, drag it into place, then enable **Lock position** to let clicks pass through. You can also change its opacity, use a transparent background or match the app theme.

<p align="center"><img src="images/clock.png" width="360" alt="Floating clock settings with a transparent Pomodoro countdown, digit size and opacity controls"></p>

</details>

## Installation

Once a build is available, open [Pomomuse Releases](https://github.com/AmanBhowmick/Pomomuse/releases) and choose **one** Windows x64 package under **Assets**. Both packages include the runtime. GitHub’s **Source code** archives contain the page files only.

| Package | How to get started |
| --- | --- |
| **Windows installer** (`.msi`) | Run the installer, follow the prompts, then open **Pomomuse** from the Start menu. |
| **Portable** (`.zip`) | Extract the entire Windows ZIP into a new folder. Open the extracted **Pomomuse** folder and run `Pomomuse.exe`. Keep all the files together. |

**Updating manually?** Pause the timer and exit Pomomuse, including any tray instance. Back up `%LOCALAPPDATA%\MyApp` first. Run the newer MSI or extract the newer portable ZIP to a fresh folder. Both editions share the same local profile, so run only one copy at a time.

## Privacy and help

Your settings, session history and recovery data stay on your PC. The timer works without an internet connection. Music services may require their own accounts or connectivity.

Under **Alerts & Windows → Local diagnostics**, you can turn off logging, clear logs or review a report before saving or copying it. Pomomuse never submits reports automatically.

Open **Help & Support** in the app for troubleshooting, version information and a bug-report template. Copying a draft puts it on your clipboard. It does not send it to anyone.
