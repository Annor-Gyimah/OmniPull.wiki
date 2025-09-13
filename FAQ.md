❓ Frequently Asked Questions (FAQ)

Here are answers to some of the most common questions about OmniPull.


***


🔹 General

 Q: What is OmniPull?
    
 A: OmniPull is a cross-platform download manager with support for multiple engines (aria2c, yt-dlp, curl), a modern UI, queue scheduling, file    conversion, and cloud integration.

 Q: Which platforms are supported?
 
 A: OmniPull runs on Windows, Linux (Debian/Ubuntu/Mint + AppImage), and macOS.

Q: Is OmniPull free?
A: Yes, OmniPull is free and open source.


***


🔹 Downloads

Q: Can I resume interrupted downloads?

A: Yes. OmniPull supports resuming downloads when the source server allows it. For YouTube DASH streams, resuming may re-download partially.

Q: Does OmniPull support playlists?

A: Yes. With the yt-dlp engine, you can download entire playlists or select individual videos.

Q: Can I limit download speed?

A: Yes. Speed limits can be configured via each of the download engine's settings


***


🔹 File Conversion

Q: Can I convert video to audio?

A: Yes. The built-in converter can transform formats like MP4 → MP3.

Q: Do I need to install FFmpeg?

A: Windows (Standalone installer) – FFmpeg is included.

   Windows (Portable/Lite) – Place ffmpeg.exe in the same folder as OmniPull.

   Linux/macOS – Install FFmpeg via package manager.

***


🔹 Browser Integration

Q: Which browsers are supported?

A: Currently Firefox and Microsoft Edge are supported via extensions.

Q: Why isn’t my browser sending links to OmniPull?

A: Make sure the integration is enabled in OmniPull’s settings.


***


🔹 Troubleshooting

Q: My app freezes after clicking Download. What should I do?

A: Try and see if you can restart the app.

Q: Why does a torrent show 100% but not actually download?

A: That was a bug in older versions. Update to the latest release for proper GID detection.

Q: Why is the icon missing on Linux?

A: Set QT_QPA_PLATFORM=xcb before launching OmniPull, or update your .desktop entry.


***


🔹 Development

Q: Can I contribute?

A: Yes! See the Contributing
 page for guidelines.

Q: Where can I report bugs?

A: Open an issue on [GitHub Issues](https://github.com/Annor-Gyimah/OmniPull/issues)