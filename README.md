<p align="center">
  <img src="docs/runo-mark.png" alt="Runo" width="132" />
</p>

<h1 align="center">Runo</h1>

<p align="center">
  <strong>The free audiobook player for Windows that keeps your place, on your computer and on your phone.</strong>
</p>

<p align="center">
  <a href="https://github.com/kurohige/ABPlayer/releases/latest"><img src="https://img.shields.io/github/v/release/kurohige/ABPlayer?label=latest%20release&color=0f766e" alt="Latest release" /></a>
  <a href="https://github.com/kurohige/ABPlayer/releases"><img src="https://img.shields.io/github/downloads/kurohige/ABPlayer/total?color=0f766e" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="Windows 10 and 11" />
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free" />
</p>

<p align="center">
  <a href="https://github.com/kurohige/ABPlayer/releases/latest"><strong>Download for Windows</strong></a>
  &nbsp;·&nbsp; <a href="#features">Features</a>
  &nbsp;·&nbsp; <a href="#runo-on-your-phone">On your phone</a>
  &nbsp;·&nbsp; <a href="#privacy">Privacy</a>
  &nbsp;·&nbsp; <a href="#faq">FAQ</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/library-dark.png" />
    <img src="docs/library-light.png" alt="Runo's library: the book you are listening to at the top, recent books beside it, your shelf below" width="880" />
  </picture>
</p>

## Why Runo

- **It remembers where you are.** Open Runo and the book you were listening to is waiting at the top, at the second you stopped, with every other unfinished book one click away.
- **Your files, your library.** Point it at the folders where your audiobooks live. Single files, folders of MP3 chapters, M4B with chapters: Runo makes them into books, with covers, series and chapters.
- **More than a play button.** Rank what you have heard in tier lists, keep notes and favourite quotes, log books you heard somewhere else, and see how much you listen.
- **Free, with no account and no ads.** Everything stays on your computer. Sync with your phone is there when you want it, through your own Google Drive.

## Features

### Listening

- Plays **MP3, M4A, M4B, MP4 and OGG**, and opens every book where you left it.
- **Chapters from anywhere**: embedded M4B/MP4 and MP3 chapters, `.cue` and `.chapters.txt` files beside the audio, or one chapter per file.
- **Speed** from 0.75× to 3×, a **3-band equalizer** with presets and your own, per-book volume, a **sleep timer**, **A-B repeat** and **bookmarks**.
- A **mini player** that stays on top of your other windows, and **media keys** that work from the keyboard and from Windows' volume overlay.
- **Keyboard shortcuts** for everything you do often (press `?` in the app for the list).

### Your library

- **The Continue card** and **Pick up again** keep your unfinished books in front of you.
- **Search, sort and filter** by title, author, narrator, series, genre, status, collection and tier. Sort by series to see one shelf per series, in order, with the next book marked.
- **A page for every book**: progress, description and details, your notes and quotes, its files and chapters, your bookmarks. Press a bookmark there and the book opens at it.
- **Collections** with colours, **bulk editing**, and **Combine** or **Split** when a book's files were not grouped the way you want.
- **Log a book** you heard elsewhere (a library, another app, a CD) so your history is complete.
- Light and dark themes, six accent colours, a **season** for the dark theme with its own colours and paintings, a text size setting that scales the whole window, and **Reduce motion**.

### Tier lists

- As many lists as you like ("All-time favourites", "This year", "Gothic nights"), each with its own tiers and colours.
- Drag covers between tiers, or rank straight from the library. A book can sit in several lists at different tiers.
- Rate books on your own axes (story, narration, anything you choose).

### Sync with your phone

- **Continue on your phone where you stopped on the computer**, and back.
- **Or on another Windows computer.** Two computers connected to the same Google account keep your place between them the same way, free and with no phone needed. Each computer needs its own copy of the audiobook's files.
- Your places, your list of books, and each book's details, tags, ratings, tier lists and collections stay in step across your devices. Notes and quotes stay on the device where you wrote them.
- When you listened to the same book on both since they last synced, Runo takes the latest place, or asks you, as you prefer.
- **Open to everyone.** Choose Settings → Sync and connect your Google account; no invitation is needed any more. The phone app itself is [still in testing](#runo-on-your-phone). Everything else in Runo works without sync.

#### How sync works

- **Where it goes**: Runo writes a few small files to a hidden Runo folder in your Google Drive. You can't see that folder in Drive, and Runo can't see anything else there. Each device writes its own files: its place in each book, its list of books (titles and lengths, never file names or paths), each book's details, tags, ratings, tier lists and collections, and small covers. Audio never leaves your computer. Notes, quotes, bookmarks, settings and statistics stay on the device.
- **When your place is saved to Drive**: when you pause, every minute while a book plays, and when you close Runo. Changes to details, tags, ratings, tier lists and collections are sent when you make them. Without internet, everything waits and is sent later.
- **When Runo checks for your other device's place**: when it starts, when its window comes back into focus, and when you press play. On play it waits at most 4 seconds for Drive. It doesn't wait if you paused that book on this computer less than a minute ago, or if there's no connection. If the answer arrives later, Runo moves to the newer place and offers Undo, or asks you at the next pause.
- **If both devices played the same book**: Runo takes the most recent place and offers Undo, or asks you, depending on your choice in Settings. If one device played without knowing about the other's place, Runo always asks, and nothing is picked for you.
- **Turning it off**: turning sync off removes this computer's files from Drive and keeps everything on your computer. Settings → Sync can also delete everything Runo stored in Drive. Removing Runo's access in your Google account deletes the folder too.

### Languages

English, Spanish (Español), Czech (Čeština) and Finnish (Suomi). Runo follows your Windows language, and you can change it in Settings.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/player-dark.png" />
        <img src="docs/player-light.png" alt="The player: cover, waveform, transport and listening controls beside the chapter list" />
      </picture>
      <p align="center"><sub><b>The player</b>: chapters, bookmarks and how you are listening, side by side</sub></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/tiers-dark.png" />
        <img src="docs/tiers-light.png" alt="A tier list: covers ranked from S to C, with the unranked books below" />
      </picture>
      <p align="center"><sub><b>Tier lists</b>: drag covers between tiers</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/book-details.png" alt="A book's page: progress, description, details, notes, quotes and files" />
      <p align="center"><sub><b>A book's page</b>: details, notes and favourite quotes</sub></p>
    </td>
    <td width="50%">
      <img src="docs/series.png" alt="The library sorted by series, with one shelf per series and the next book marked" />
      <p align="center"><sub><b>Series shelves</b>: in order, the next book marked</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/settings-sync.png" alt="Settings, Sync: the Google account, this computer's name and your other devices" />
      <p align="center"><sub><b>Sync</b>: your devices, and what happens when both moved</sub></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/mini-player.png" />
        <img src="docs/mini-player-light.png" alt="The mini player: cover, title, chapter, time and transport in a small window" />
      </picture>
      <p align="center"><sub><b>The mini player</b>: always on top, out of your way</sub></p>
    </td>
  </tr>
</table>

<sub>The books in these pictures are public-domain classics with covers drawn for the screenshots. Runo plays your own files.</sub>

## Download

In Runo, open **Settings → About → Check for updates**. When a new version is available, a Runo you set up with the installer can update itself: press **Update now**, and Runo downloads the new version, closes, installs it and opens again where you were. Nothing is downloaded or installed until you press it. You can also read the release notes or choose a download in your browser, and the portable version is updated that way. **Check daily** is optional and off by default. **Remind me later** hides the notice for 24 hours.

Runo 2.2.0 and older have no **Update now**: install the newest version yourself one last time.

You can also get the latest version from the **[Releases page](https://github.com/kurohige/ABPlayer/releases/latest)**. There are two files; pick one:

| File | What it is |
|---|---|
| `Runo_<version>_x64-setup.exe` | **Installer** (recommended). Adds Runo to the Start menu, with an uninstaller. |
| `Runo_<version>_portable.exe` | **Portable**. One file, nothing to install; run it from anywhere. |

A third file, `latest.json`, is what **Update now** reads. You do not need it.

- **Needs** Windows 10 or 11, 64-bit.
- **Windows SmartScreen** may warn the first time, because the app is not code-signed. Choose **More info**, then **Run anyway**.
- **SHA-256**: each release lists a fingerprint for both files. To check that your download is exactly the file published here, run `Get-FileHash .\Runo_<version>_x64-setup.exe` in PowerShell and compare the result with the one on the release page.
- **Antivirus warnings**: a few antivirus programs flag unsigned installers based on guesswork. You'll see names containing "Gen", "Heur" or "Adware". Runo contains no adware or tracking: on [VirusTotal](https://www.virustotal.com/gui/file/c4986805eeb953a3490a91196d50b3eab3ece248e4e836302d75d1f5d6011eb2), only 1 of about 70 engines flags the 2.0.0 installer, with a generic name. If your file's SHA-256 matches the release page, it's the one published here. Download Runo only from this page, because copies on other download sites may be repackaged.
- **Coming from ABPlayer?** Install Runo over it; there is no need to uninstall ABPlayer first. Runo uses ABPlayer's data folder, so your library, places, bookmarks, ratings and tier lists are there when it opens.

## Runo on your phone

<p align="center">
  <img src="docs/phone-player.png" alt="Runo for Android: the player" width="220" />
</p>

**Runo for Android is in testing and coming to Google Play.** It plays the same audiobooks from your phone's storage and, with sync on, picks up each book where you stopped on the computer. Until it is public, the phone app is open to invited testers.

## Privacy

- Runo keeps your library, places, notes and settings **on your computer**. It has no account, no ads and no analytics.
- **With sync on**, Runo uses only **Google Drive's hidden app folder** for Runo (the `drive.appdata` permission). It cannot see, open or change any other file in your Drive. No audio and no file paths leave your computer, and nothing goes to a server of ours: there is none.
- **Sync is off until you turn it on**, and Settings → Sync can delete everything Runo stored in your Drive.
- Runo's typefaces and icons are built into the app. Update checks ask GitHub for the latest public release only when you check or enable daily checks. **Update now** downloads the installer from GitHub, only when you press it, and installs it only if it carries Runo's own signature. Neither request includes library data, account details or device identifiers.

## FAQ

**Is Runo free?**
Yes. No trial, no ads, no account. If you want to support it, there is a coffee button [below](#support).

**Is Runo open source?**
Not any more. Its predecessor, ABPlayer, was published with its source up to version 1.7.0, and that code is still here under the MIT licence ([below](#the-code-in-this-repository)). Runo 2.0 and later are free to use, but their source is not published.

**Does it need the internet?**
No. Your audiobooks play from your own disk. Sync and update checks use the internet when you choose to use them.

**I use ABPlayer. Will my library carry over?**
Yes. Install Runo over ABPlayer. Runo uses ABPlayer's data folder, so your library, places, bookmarks, ratings and tier lists are there when Runo opens.

**Does it run on macOS or Linux?**
Not yet. Runo is built and tested for Windows 10 and 11.

**Where do I report a problem or ask for a feature?**
In [Issues](https://github.com/kurohige/ABPlayer/issues). Say which version you have (Settings → About) and what you did.

## Support

Runo is made by **jhidalgo_dev**. If it makes your listening better, you can buy me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jhidalgo_dev)

A heartfelt thank you to everyone who has supported ABPlayer and Runo. Your support keeps this project going, and it means a lot.

- Mike B
- u/Amonfide
- Iron-panda666

## The code in this repository

This repository holds **ABPlayer 1.7.0**, Runo's open-source predecessor: a Tauri v2 and Svelte 5 audiobook player for Windows. Its code is **frozen at 1.7.0** and released under the **[MIT licence](LICENSE)**. From now on this repository changes only its README, its screenshots and its licence file.

Runo 2.0 and later grew from it, but their code is not published: the Releases page carries the app itself. The "Source code" archives GitHub adds to every release are this 1.7.0 code.

<details>
<summary><strong>Building ABPlayer 1.7.0 from source</strong></summary>

<br />

**Prerequisites**: [Node.js](https://nodejs.org/) 18+, [Rust](https://www.rust-lang.org/tools/install) (stable), and the [Tauri v2 prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri dev        # run it
npm test                 # vitest
cd src-tauri && cargo test
npm run tauri build      # build it
```

The build writes `src-tauri/target/release/abplayer.exe` (portable) and `src-tauri/target/release/bundle/nsis/ABPlayer_*_x64-setup.exe` (installer).

How 1.7.0 works inside (the audio pipeline, chapter parsing, library indexing, the security model) is described in [its README at the v1.7.0 tag](https://github.com/kurohige/ABPlayer/blob/v1.7.0/README.md).

</details>

---

<p align="center">
  <a href="https://jhidalgo.dev">jhidalgo.dev</a>
  &nbsp;·&nbsp; <a href="https://github.com/kurohige/ABPlayer/releases/latest">Download</a>
  &nbsp;·&nbsp; <a href="https://github.com/kurohige/ABPlayer/issues">Issues</a>
  &nbsp;·&nbsp; <a href="LICENSE">MIT licence (ABPlayer 1.7.0 code)</a>
</p>
