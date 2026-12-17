<p align="center">
  <img src="assets/logo.svg" width="112" height="112" alt="RenClip logo">
</p>

<h1 align="center">RenClip</h1>

<p align="center">
  <b>Long video in · Best moments picked · Vertical clips out</b>
</p>

<p align="center">
  A Windows desktop app that turns long videos (YouTube, Twitch, Google Drive or a file on your computer)<br>
  into vertical clips for TikTok, Shorts and Reels, rendered on your own GPU.
</p>

<p align="center">
  <a href="https://github.com/mwahyuk/renclip-releases/releases/latest"><img src="https://img.shields.io/github/v/release/mwahyuk/renclip-releases?label=latest&color=0a0a0a&style=for-the-badge" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-64--bit-1d4ed8?style=for-the-badge" alt="Windows 64-bit">
  <a href="https://github.com/mwahyuk/renclip-releases/releases"><img src="https://img.shields.io/github/downloads/mwahyuk/renclip-releases/total?label=downloads&color=047857&style=for-the-badge" alt="Total downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/mwahyuk/renclip-releases/releases/latest"><b>Download RenClip for Windows</b></a>
</p>

---

## How it works

| 1. Source | 2. Clips | 3. Render |
| --- | --- | --- |
| Paste a YouTube link, a Twitch VOD or clip, a Google Drive link, or pick a video file. Choose the AI engine and how long the clips should be. | RenClip reads the audience retention heatmap and the transcript, then ranks the best moments by virality score, each with a hook, title and caption idea. | Pick the clips you want. Auto Clipper crops them to vertical, keeps the speaker in frame, adds captions, and renders them all in one batch. |

The sidebar shows which step you are on, how many clips are ready, and whether a newer RenClip is waiting.

## Main features

- **Any long video:** YouTube, Twitch VODs and clips, Google Drive links, or a local file. YouTube cookies can be added for videos that need a signed-in account.
- **Choose the AI:** Google Gemini, OpenRouter, or any OpenAI-compatible endpoint picks the clips. Add a focus prompt (for example "funny moments" or "controversial takes") to steer it.
- **Clip list:** ranked by virality score with the reason for each pick, shown on the retention heatmap. Trim on a timeline, preview, download the raw cut, or copy timestamps.
- **Export the analysis** as Markdown, JSON or SRT, and reopen past analyses from history.
- **Auto Clipper:**
  - Layouts: 9:16 full, square, 4:3, letterbox, and streamer facecam presets.
  - Face tracking that keeps the speaker in frame.
  - Word-level animated captions with style presets and custom fonts.
  - Title banner, background music, hook sound effect, voice boost and watermark.
- **Fast batch render** with NVENC, AMF or QSV (x264 on the CPU), a render cache, and one ZIP download.
- **Clean look** with light and dark themes in English and Indonesian, plus **signed updates** you install with one click.

## Install

1. Open the [latest release](https://github.com/mwahyuk/renclip-releases/releases/latest) and download `RenClip_<version>_x64-setup.exe`.
2. Run the installer. If **"Windows protected your PC"** appears, click **More info**, then **Run anyway**. The installer is not code-signed yet.
3. Open RenClip, add your API keys on the Source page, and paste a link.

The installer sets RenClip up for the Windows user who is signed in, needs no admin rights, and brings its own Python, FFmpeg and Deno.

### Requirements

- Windows 10 or 11, 64-bit.
- An NVIDIA, AMD or Intel GPU for fast rendering. The CPU works too, only slower.
- An API key for the AI engine you choose: Gemini (free at aistudio.google.com), OpenRouter, or any OpenAI-compatible service.
- For videos without captions, a Groq key for transcription (free at console.groq.com).

Want to look around first? Type `mock` as the Gemini API key to run a demo analysis without any key.

## Updates

RenClip checks for a new version a few seconds after it opens and a few times a day after that. When one is out, a card in the sidebar offers **Update now**: RenClip downloads it with a progress bar, closes, installs, and opens again on the new version. Clips that are rendering stop, so pick a quiet moment. The check button next to the version number looks right away.

Updates are signed, and RenClip refuses an installer whose signature does not match.

## Data and privacy

| What | Where |
| --- | --- |
| Rendered clips | `Videos\RenClip` |
| Settings, cache and logs | `%APPDATA%\com.renclip.app` |

- API keys and YouTube cookies stay on your computer.
- To pick clips, RenClip sends the transcript and video details to the AI engine you chose (Gemini, OpenRouter or your own endpoint). For transcription with Groq, the audio goes to Groq. Rendering happens on your computer.
- Videos are downloaded with yt-dlp from the sites you paste links from.

## Release notes

Notes for every version are on the [Releases](https://github.com/mwahyuk/renclip-releases/releases) page. Inside the app, open **Release notes** in the sidebar. After an update, RenClip shows what changed since the version you had.

## Support

RenClip is built on [Cheat Clip PRO](https://github.com/galihjuansaputra/cheat-clip-pro) by Galih Prastya Juansaputra. You can support the original author at [tako.id/johansa](https://tako.id/johansa) and the RenClip customisation at [p.way.web.id/cheers](https://p.way.web.id/cheers).

## License

MIT. The installer also ships Python (PSF license), FFmpeg (GPL) and Deno (MIT); their license texts are in the `licenses` folder of the install.

---

<p align="center">
  <sub>This repository only holds release files. The app checks it for updates.</sub>
</p>
