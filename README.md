# Doogin

A Discord music bot with voice-command control. Join a voice channel, queue
songs by search term (pulled via `yt-dlp`), skip/play/leave with text
commands, or trigger playback hands-free by saying "play [song] bot" —
speech is captured from the mic and transcribed with Google's speech
recognition API.

## Features

- `!play <search>` — searches YouTube audio and queues it
- `!skip` / `!join` / `!leave` — standard playback controls
- `!listen` / `!stop_listening` — continuous voice-command mode: say
  "play \<song> bot" or "skip" to control playback without typing
- Auto-joins/leaves voice channels as members enter/exit

## Stack

- `discord.py` (bot framework, voice)
- `yt-dlp` (audio search/extraction)
- `SpeechRecognition` (voice command capture)
- `ffmpeg` (audio streaming)

## Setup

```bash
pip install discord.py pynacl yt-dlp SpeechRecognition
```

Set your bot token in `musicbot.py` (replace `'TOKEN'`), then:

```bash
python musicbot.py
```
