# Karaoke Maker 3000 — Codex plugin

[Karaoke Maker 3000](https://karaokemaker3000.art/) is a web app that turns an MP3 or a YouTube link into a karaoke video. It removes lead vocals, syncs the lyrics to the music, and exports an MP4 with syllable highlighting.

This official Codex plugin connects to the web app through MCP. Start a free draft with an MP3 or one public YouTube video up to ten minutes long that you are authorized to use. A third-party service imports the YouTube audio. Review the price, choose a background, edit the lyrics and follow the same project to the finished MP4 in Codex.

## Install in Codex

```sh
codex plugin marketplace add https://github.com/croked91/karaoke-maker-3000-plugins.git
codex plugin add karaoke-maker-3000@karaoke
```

Complete browser sign-in for the bundled connection with your existing Karaoke
Maker account when prompted, then start a new chat. If Codex Desktop has not loaded
the new skills or tools, fully quit and reopen the app. Try a request like this.

> Create karaoke from this MP3 with a snowy forest background and blue accents.

The plugin includes its MCP connection. Do not add a duplicate standalone MCP server.
Installation and sign-in are free. The service shows the current quote and
requires your confirmation before creation starts.

If this marketplace is already configured, open the plugin with
`codex://plugins/install/karaoke-maker-3000?marketplace=karaoke`.

## Links

- Setup: https://karaokemaker3000.art/agents
- Website: https://karaokemaker3000.art
- Privacy: https://karaokemaker3000.art/privacy.html
- MCP endpoint: https://karaokemaker3000.art/mcp

This repository distributes only the public Codex plugin, skills and metadata.
The application, processing workers and production credentials are hosted separately.
The native manifests follow the Codex marketplace layout. Portable manifests are
deliberately excluded from this distribution so Codex uses the bundled OAuth settings.
