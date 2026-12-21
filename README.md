# RebelRadio

Download music and videos from YouTube, SoundCloud and hundreds of other sites as MP3, M4A, FLAC, MP4 and more, with cover art and tags added for you.

**[⬇ Download RebelRadio for Windows](https://github.com/theatomicrage/RebelRadio-releases/releases/latest/download/RebelRadio-win-Setup.exe)**

[All versions and release notes](https://github.com/theatomicrage/RebelRadio-releases/releases)

---

## What's new in 1.1.0

- **Choose from search results:** type a song name and pick from a list, with artwork, channel and length,
  instead of always getting the top match. Select as many results as you like.
- **Preview before you download:** press play next to a result to listen first. YouTube previews take
  about 10 seconds to start.
- **More places to search:** YouTube, YouTube Music and SoundCloud. Switch sites right in the results list.
- **New Search settings:** set the default site and how many results to show, or go back to downloading
  the top result right away.

<details>
<summary>What was new in 1.0.1</summary>

- **Smoother first run:** links you add while RebelRadio is still setting up its tools now wait
  and download once setup finishes, instead of failing with "ffmpeg not found".
- **Update notices:** with updates set to "Check and let me know", you now get a notification and
  a note in the sidebar when a new version is out, with a button to download it.
- **Safer preset sharing:** importing a preset file from someone else removes settings that could run
  commands or read your browser cookies, and tells you which presets were changed.
- **"Download again" in History** re-downloads only the tracks you picked from a playlist, not the whole playlist.
- **Safer tool updates:** yt-dlp, FFmpeg and Deno are only installed after their checksum has been verified.
- **Stability fixes:** the download queue keeps going if saving history fails, the log view no longer
  glitches during downloads, and the tag editor always opens the files you clicked.

</details>

Already using RebelRadio? It updates itself, so nothing to do. To get it right away, open
**Tools & Updates**, click **Check now**, then **Download update**.

---

## Install

1. Download **[RebelRadio-win-Setup.exe](https://github.com/theatomicrage/RebelRadio-releases/releases/latest/download/RebelRadio-win-Setup.exe)**.
2. Run it. RebelRadio installs just for you (no admin password needed) and opens when it's done.
   You'll find it in the Start menu and on your desktop.
3. **First run:** RebelRadio downloads the tools it uses (yt-dlp, FFmpeg and Deno, about 250 MB)
   from their official sites. This happens once and takes a minute or two.

### "Windows protected your PC"

RebelRadio isn't code-signed yet, so Windows SmartScreen may warn you the first time.
Click **More info**, then **Run anyway**.

## Portable version (no install)

Prefer not to install? Download
**[RebelRadio-win-Portable.zip](https://github.com/theatomicrage/RebelRadio-releases/releases/latest/download/RebelRadio-win-Portable.zip)**,
unzip it to a folder you can write to (Desktop, Documents or a USB stick, not Program Files) and run
`RebelRadio.exe`. Settings, history and tools are kept in that folder, so you can move it to another PC.

## Finding music

- **Have a link?** Paste it on the **Download** page. You can add several, one per line.
- **No link?** Type a song or artist name and click **Search**. Preview the results, tick the ones you want
  and click **Download**.

Search covers YouTube, YouTube Music and SoundCloud. For any other supported site, paste a link.
Some SoundCloud tracks are copy-protected or only available as 30-second samples.

## Updates

RebelRadio updates itself. New versions download quietly in the background and install the next time
you close the app; a notification lets you restart right away instead. You can change this in
**Tools & Updates**. yt-dlp, FFmpeg and Deno are kept up to date there too.

## Requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit
- Microsoft Edge WebView2 Runtime. It's already part of Windows 11 and up-to-date Windows 10;
  if it's missing, RebelRadio tells you and links to Microsoft's download page.
- An internet connection

## Uninstall

Open **Settings → Apps → Installed apps**, find **RebelRadio** and choose **Uninstall**.
This also removes its settings, history and downloaded tools. Your downloaded music and videos are not touched.
For the portable version, just delete its folder.

## Problems?

- **A download fails:** open **Tools & Updates** and update yt-dlp. Sites change often and a new yt-dlp usually fixes it.
- **Something else:** [open an issue](https://github.com/theatomicrage/RebelRadio-releases/issues) and describe what happened.

## Credits and licenses

Developed by **Atomicrage** with [Claude Code](https://claude.com/claude-code).

RebelRadio uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org)
([builds by BtbN](https://github.com/BtbN/FFmpeg-Builds)) and [Deno](https://deno.com), which it downloads
from their official releases, plus [.NET](https://dotnet.microsoft.com), WebView2,
[TagLibSharp](https://github.com/mono/taglib-sharp), [Velopack](https://velopack.io) and the
Windows Community Toolkit. Full license texts are in `THIRD-PARTY-NOTICES.txt` next to the app
(or **Settings → About → Third-party licenses**).

Only download content you have the right to.
