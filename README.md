<!-- The banner and buttons are drawn by art/ in github.com/ZacharySF/ZacharySF. -->
<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="rika!: a home for your beautifully tangled mind. The rika! cat looks out of its box beside the name. On the right is the Brain view, a brain made of thousands of glowing threads in coral, apricot and sky, one point for everything you've written, studied and planned."></picture>
</p>

<p align="center">
  Your notes, documents, studying and plans, in one desktop app.<br>
  They're kept on your own computer, and you don't need an account.<br>
  This is where you download it.
</p>

<p align="center">
  <a href="#download"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#updates-and-your-data">Updates and your data</a> ·
  <a href="#a-look-around">A look around</a> ·
  <a href="#keys-worth-knowing">Keys</a> ·
  <a href="#about-this-repository">About</a>
</p>

## Download

<p>
  <a href="https://github.com/ZacharySF/rika/releases/latest"><picture><source media="(max-width: 600px)" srcset="docs/assets/download-linux-phone.svg"><img src="docs/assets/download-linux.svg" width="512" alt="Download for Linux: AppImage or .deb, for Ubuntu 22.04 and newer"></picture></a>
  <a href="https://github.com/ZacharySF/rika#which-file"><img src="docs/assets/download-nixos.svg" width="158" alt="NixOS: run the AppImage with appimage-run"></a>
  <a href="https://github.com/ZacharySF/kitty"><img src="docs/assets/see-source.svg" width="158" alt="Source: MIT licensed, at ZacharySF/kitty"></a>
</p>

## What rika! is

The thing you're looking for is always in the other app. The note is in one place, the reading is in another, and the deadline they both belong to is on a calendar that has never heard of either.

rika! keeps them together. A paragraph can belong to a project, a question and next Tuesday's study session all at once, and **home shows you what's next**:

<img src="docs/screenshots/home.jpg" width="100%" alt="The rika! home dashboard on black: today's schedule with a line for now, a quick note and a focus timer on the left; up next and an agent session in the middle; and the Rika panel on the right with three drafted replies waiting for Send.">

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/brain.jpg" width="100%" alt="The Brain view: a glowing neural-network brain threaded in red, orange, yellow, green and blue, above a legend counting calendar, applications, jobs, reminders and flashcards."><br><b>See all of it at once.</b> Every record and every edit is a point in the Brain, and a flat map shows how the sections connect.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/calendar.jpg" width="100%" alt="The calendar's week view: the Calendar title as a menu, one row with the range, Today, and Day, Week, Month, Agenda, Year and Plan; a hairline grid of grey events and today's date in a filled circle; a small month, the week's hours and the selected day's agenda on the right."><br><b>Give it a time.</b> A calendar, tasks and goals, with flashcards beside what you're learning.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/rika.jpg" width="100%" alt="Rika's page: the conversation with three drafted email replies on the left, and on the right four coding agents with their task, context, tokens, cost and state."><br><b>Hand off the loose ends.</b> Rika drafts replies and watches your coding agents. You press Send.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/edit.jpg" width="100%" alt="Edit mode on the Find jobs page: a clock and a quick note dragged onto the page, a dashed outline with a grip around the quick note, and a small bar at the bottom with Widgets, Parent, Remove widget, Reset page and Done."><br><b>Move anything.</b> Drag a block, stretch it, drop in a clock or a quick note, on any page.</td>
  </tr>
</table>

<p align="center"><sub>These show a demo workspace with made-up data.</sub></p>

## Install

<img align="right" src="docs/screenshots/welcome.jpg" width="330" alt="The rika! welcome card: the words Welcome to rika!, a greyed-out Continue with Google button and a white Start locally button.">

1. Press **Download for Linux** above and pick a file from the latest release.
2. Install the `.deb` with your software installer, or run the AppImage.
3. Open rika! from your launcher and choose **Start locally**. That's it.

Nothing needs Google sign-in. It stays greyed out unless you set up a Google client of your own.

<br clear="both">

### Which file?

| Your system | Download | How |
| --- | --- | --- |
| Ubuntu 22.04+ and compatible Debian-based desktops | `kitty_<version>_amd64.deb` | Open it in your software installer and approve. It brings its own dependencies and a **rika!** menu entry. |
| Other Linux desktops (x86_64, glibc 2.35+) | `kitty_<version>_amd64.AppImage` | Keep it in a writable folder such as `~/Applications`, allow it to run as a program, and double-click it. Needs FUSE (`libfuse2` on Ubuntu 22.04). |
| NixOS | the AppImage | Run it through `appimage-run`, which keeps signed self-updates working. |

The files still carry the project's old name, `kitty`. The app installs as **rika! Workspace** (package `rika-workspace`) and has nothing to do with the `kitty` terminal. There's no ARM, Windows or macOS build yet.

<br>

## Updates and your data

**Updates are signed.** Use **Check for updates** in the app or the tray menu, then **Download update** and **Install and restart**. The app checks every installer against the key built into it before it touches anything.

**Your workspace isn't part of the app.** Notes, databases and settings stay in `~/.local/share/kitty/workspace`. Updating, replacing or uninstalling rika! leaves them alone.

**You can take it with you.** **Settings › Backup** saves the whole workspace to one file and restores it into a new, empty folder (from v0.3.42). Device sync between two computers carries notes only, not attachments, calendar, study, jobs or settings, and both have to be on.

**Extra parts come when you ask.** The Brain, Themes, Voice, Math and the rest download as packs from the same release, checked against a signed list and their SHA-256 before they're used.

**Cloud AI is optional.** Rika thinks through [OpenRouter](https://openrouter.ai) on your own key, so what you ask her, and what she reads to answer, goes there. Without a key she still runs simple commands.

<br>

## A look around

This is the short version. [The full tour](https://github.com/ZacharySF/kitty#a-look-around) is with the source.

<details>
<summary><b>Writing.</b> Blocks, links between them, documents, PDFs and canvases.</summary>

Write in blocks. Link a page with `[[wiki]]` links, or point at one exact passage with `((block))` references.
Documents, PDFs, canvases, mind maps and floating quick notes live in the same workspace.

</details>

<details>
<summary><b>Rika.</b> She reads what changed overnight and drafts the replies.</summary>

She tells you what happened in a few lines and drafts the replies; **you** press Send. Her own page shows the coding
agents working for you, and **Ctrl + R** docks her beside any page.

</details>

<details>
<summary><b>Looking for work.</b> It finds jobs and fills in the forms. It never presses Submit.</summary>

Turn on ApplyAI and **Career** keeps the search in one place: **Find**, **Saved** and **Track**. Tick the jobs and press
Fill: rika! fills in the forms and stops before Submit, every time.

<img src="docs/screenshots/jobs.jpg" width="100%" alt="Career's Find jobs page: Find, Saved and Track across the top with More on the right, Ready to apply beside Progress and Add a job link, a list of ranked jobs with two ticked, and a small bar at the bottom offering Save, Change, Check and Fill in 2 forms.">

</details>

<details>
<summary><b>Your own layout.</b> Eighteen home templates, and every page can be rearranged.</summary>

Press **Ctrl + Shift + Space** on any page. Drag a block where you want it, pull an edge to resize it, and open
**Widgets** to drag in a clock, a quick note or your goals.

</details>

<details>
<summary><b>Themes.</b> Black by default. Seventeen more when you want them.</summary>

rika! opens in **Black**: white type, hairlines, nothing glowing. Turn Themes on for seventeen more, and press
**Ctrl + Y** to slide through them live. Turn Animations on if you want pages to turn instead of blink.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/kitty.jpg" width="100%" alt="The Kitty theme: the same home in heavy capitals and tube yellow over a green, grainy film still of a corridor, with the page's name running down the edge."><br><b>Kitty.</b> The same home on a different night.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/themes.jpg" width="100%" alt="The theme carousel: five theme cards in a row over a blurred, blossom-pink preview of the page, with Blossom raised in the middle and the hint 'Ctrl + Y next · Enter keep · Esc undo' beneath."><br><b>Ctrl + Y.</b> Sliding through them, with Blossom up next.</td>
  </tr>
</table>

</details>

<details>
<summary><b>Only the parts you want.</b> Switch the rest off. Their data stays.</summary>

Keep the workspace, add a terminal when you're building, turn on ApplyAI when you're looking for work, or download the
Brain, Themes and Animations. Disabled modules disappear from the menus.

<img src="docs/screenshots/modules.jpg" width="72%" alt="Settings › Modules: switches for ApplyAI, Workspace, Math, LearnHarness, Terminal, Voice, Brain, Themes, Animations and Icons, each with one line saying what it does.">

</details>

<br>

## Keys worth knowing

| Keys | What they do |
| --- | --- |
| <kbd>Ctrl</kbd> <kbd>Space</kbd> or <kbd>Ctrl</kbd> <kbd>K</kbd> | Search commands, sections and jobs |
| <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>Space</kbd> | Edit the page you're on |
| <kbd>Ctrl</kbd> <kbd>R</kbd> | Rika beside the page; again or Esc to close |
| <kbd>Ctrl</kbd> <kbd>J</kbd> | Ask Rika from anywhere but a terminal |
| <kbd>Ctrl</kbd> <kbd>O</kbd> | Every open tab as a card: arrows or 1–9, Enter to open |
| <kbd>Ctrl</kbd> <kbd>Tab</kbd> · <kbd>Ctrl</kbd> <kbd>T</kbd> · <kbd>Ctrl</kbd> <kbd>W</kbd> | Next tab · new tab · close tab |
| <kbd>Ctrl</kbd> <kbd>Y</kbd> | Slide through your themes live |
| <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F</kbd> | Fill the window with the focused panel |
| <kbd>?</kbd> | Every shortcut for the screen you're on |

<br>

## About this repository

It holds the official installers, module packs and signed update metadata. The code is public at [ZacharySF/kitty](https://github.com/ZacharySF/kitty), under MIT. The LearnHarness pack includes its corresponding source and licences.

**Please never put your workspace, credentials, resumes or private database in an issue.**
