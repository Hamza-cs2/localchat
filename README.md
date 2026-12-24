<p align="center">
  <img src="assets/icon.png" width="96" alt="">
</p>
<h1 align="center">LocalChat</h1>
<p align="center">An AI chat app that runs completely on your own PC. No account, no subscription, nothing leaves your computer.</p>

<p align="center">
  <a href="https://github.com/Hamza-cs2/localchat/releases/latest/download/LocalChat-Setup.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-LocalChat--Setup.exe-4f8cff?style=for-the-badge&logo=windows&logoColor=white" alt="Download LocalChat for Windows" height="44"></a>
</p>
<p align="center">
  <a href="https://github.com/Hamza-cs2/localchat/releases"><img src="https://img.shields.io/github/v/release/Hamza-cs2/localchat?style=flat-square&label=newest%20version&color=2b2d33" alt="newest version"></a>
  <a href="https://github.com/Hamza-cs2/localchat/releases"><img src="https://img.shields.io/github/release-date/Hamza-cs2/localchat?style=flat-square&label=released&color=2b2d33" alt="release date"></a>
</p>

## Getting started

1. Click **Download for Windows** above and run `LocalChat-Setup.exe`. No admin rights needed.
2. Windows may show *"Windows protected your PC"* because the app is not signed: click **More info** → **Run anyway**.
3. In the setup, choose where LocalChat goes and **which drive the AI models are stored on** (they are big: 2–40 GB each).
4. In the app, install the engine, then pick a model or a ready-made team package under **Models**.

Prefer no installer? [Download just `LocalChat.exe`](https://github.com/Hamza-cs2/localchat/releases/latest/download/LocalChat.exe) and run it from any folder.

LocalChat **updates itself**: new versions are downloaded in the background and used from the next start.

## What it can do

- **Chat** with open models (Qwen, gpt-oss, Gemma, Mistral, …) on your graphics card, with optional thinking
- **Automatic model choice** – a coding model for code, a photo model for pictures; if a model refuses, an unrestricted one answers
- **Photos, PDFs and Word files** – ask about what you attach, or press **Ctrl+Alt+Space** to ask about your screen
- **Knowledge folders** – it looks things up in your own docs and notes before answering
- **Projects** – plans a program, writes it file by file, runs it and fixes errors itself
- **Images** – create pictures from text, fully offline
- **Read aloud** with natural voices, **web search** only when you allow it
- Team mode, compare mode, personas, chat folders, message versions, export

## Requirements

- Windows 10 or 11 (64-bit)
- An NVIDIA graphics card is recommended (8 GB or more); it also runs on the CPU, just slower
- Disk space for models: about 2–40 GB each (you pick the drive in the setup, and can move them later in Settings)

Chats and settings live in `%LOCALAPPDATA%\LocalChat`, created images in `Pictures\LocalChat`. Downloads can be paused and resumed, also after closing the app.