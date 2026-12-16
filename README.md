# RenClip releases

RenClip turns long videos (YouTube, Twitch, Google Drive, or a file on your computer) into vertical clips for TikTok, Shorts and Reels, with word-level captions, face tracking, titles, music and a watermark, rendered on your own GPU.

This repository only holds the Windows installers. The app checks it for updates.

## Download

Open the [latest release](https://github.com/mwahyuk/renclip-releases/releases/latest) and run `RenClip_<version>_x64-setup.exe`. It installs for your Windows user only and needs no admin rights.

The installer is not code-signed yet, so Windows SmartScreen may stop it. Choose **More info**, then **Run anyway**.

## Updates

When a new version is out, RenClip asks to update the next time you open it. Updates are signed; the app refuses an installer whose signature does not match.

## Requirements

- Windows 10 or 11, 64-bit
- An NVIDIA, AMD or Intel GPU for fast rendering (the CPU works, slower)
- An API key for the AI engine you choose (Gemini, OpenRouter or any OpenAI-compatible service) and, for videos without captions, a Groq key for transcription

## Where things go

| What | Folder |
| --- | --- |
| Rendered clips | `Videos\RenClip` |
| Settings, cache and logs | `%APPDATA%\com.renclip.app` |

## License

MIT. RenClip is based on [Cheat Clip PRO](https://github.com/galihjuansaputra/cheat-clip-pro) by Galih Prastya Juansaputra. The installer also ships Python (PSF license), FFmpeg (GPL) and Deno (MIT); their license texts are in the `licenses` folder of the install.
