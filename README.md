# YouTube Terminal

**Control YouTube directly from your macOS terminal.**

YouTube Terminal is a lightweight command-line tool that lets you search, play, and control YouTube videos without interrupting your workflow.

Powered by a native macOS player, YouTube Terminal provides seamless switching between normal and always-on-top modes without restarting playback.

This project was built using vibe coding.

## Features

- **YouTube Search** — Search for videos directly from your terminal.
- **Terminal Control** — Control playback using simple CLI commands.
- **Native Player** — A unified macOS player built with Swift and WebKit.
- **Seamless Pin & Unpin** — Toggle always-on-top mode without creating a new window or restarting playback.
- **Dark & Light Mode** — Switch between themes manually.
- **Playback Control** — Play, pause, and resume videos.
- **Resizable Player** — Adjust the player window size.
- **Automatic Cleanup** — Stop playback when the player window is closed.
- **Hide & Show** — Control window visibility without interrupting playback.

## Installation

### Requirements

- macOS
- Python 3
- yt-dlp
- Swift compiler (Xcode Command Line Tools)

### Setup

Install yt-dlp:

```bash
brew install yt-dlp
```

Clone the repository:

```bash
git clone https://github.com/imeziin21/youtube-terminal.git
cd youtube-terminal
```

Run the installation script:

```bash
chmod +x install.sh
./install.sh
```

## Usage

| Command | Description |
|---|---|
| `yt search <query>` | Search for YouTube videos |
| `yt play <index or URL>` | Play a YouTube video |
| `yt next` | Play the next search result |
| `yt prev` | Play the previous search result |
| `yt pause` | Pause playback |
| `yt resume` | Resume playback |
| `yt pin` | Enable always-on-top mode |
| `yt unpin` | Disable always-on-top mode |
| `yt hide` | Hide the player |
| `yt show` | Show the player |
| `yt close` | Close the player |
| `yt dark` | Enable dark mode |
| `yt light` | Enable light mode |
| `yt size 400 300` | Resize the player window |
| `yt help` | Display available commands |

## YouTube Search

Search and play videos without leaving your terminal.

```bash
yt search flutter tutorial
yt play 1
```

## Always on Top

Keep videos visible while coding, browsing, or working in other applications.

```bash
yt pin
```

Return to normal window mode:

```bash
yt unpin
```

Both commands operate on the same native player, preserving the current video and playback position.

## Theme Switching

```bash
yt dark
yt light
```

Your selected theme is saved for future sessions.

## Architecture

```text
Terminal
   |
Python CLI
   |
Local TCP Socket
   |
Swift Native Player
   |
WKWebView
   |
YouTube
```

## Tech Stack

- **Python** — Command-line interface
- **Swift** — Native macOS player
- **AppKit** — Window management
- **WebKit** — Embedded YouTube playback
- **TCP Socket** — Inter-process communication
- **yt-dlp** — YouTube search

## Roadmap

- [x] Native macOS player
- [x] Unified player architecture
- [x] Seamless Pin & Unpin
- [x] Background playback bug fix
- [ ] Netflix support
- [ ] Disney+ support
- [ ] Multi-platform media support

## Platform Support

Currently available for **macOS only**.