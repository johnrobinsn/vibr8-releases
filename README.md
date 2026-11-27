# vibr8

**Talk to your coding agents.** vibr8 is a voice-first home for Claude Code on your Mac: start sessions, watch them work, approve what they want to do, and steer them by speaking, from the Mac or from your phone across the room.

> **Now available for macOS** (Apple silicon).
> **Linux is coming soon.**

[**Download the latest release →**](../../releases/latest)

---

## What it does

### Run Claude Code sessions in one place
- Start a session in any folder, pick the model, and follow its work as it streams in: messages, tool calls and results.
- Run several sessions side by side and switch between them from the sidebar.
- Choose how much the agent may do on its own: **Auto**, **Accept Edits**, or **Plan**. Shift+Tab cycles through them.
- When the agent asks for permission to run a command or edit a file, the request shows up right away. Approve it with a click or by voice.

### Ring0: an assistant that drives your sessions
Ring0 is a Claude-powered orchestrator that sits above your sessions. Ask it in plain language and it acts for you:
- "Start a session in my api project and have it fix the failing test."
- "What is the frontend session doing?"
- "Approve that." / "Stop it."
- "Rename this session." / "Switch it to Plan mode."

Ring0 starts, messages, interrupts, renames and reconfigures sessions, reads their output and answers permission requests. When you type into a session yourself, Ring0 steps back until you're done, so the two of you never collide.

### Voice, on your Mac
- **Hands-free conversation.** Speak and vibr8 answers out loud. It hears when you've finished a thought instead of waiting for a fixed pause.
- **Speech stays on your Mac.** Speech recognition (Parakeet) and the spoken replies (Phonon) run on-device on Apple silicon. Only the text goes to Claude.
- **A guard word keeps it from overhearing you.** By default vibr8 only acts when you start with **"vibr8"**, so a conversation in the room doesn't become a command.
- **Voice commands**, all starting with "vibr8":

  | Say | What happens |
  |---|---|
  | "vibr8 listen" / "vibr8 off" | Turn listening on or off |
  | "vibr8 guard" | Toggle the guard word |
  | "vibr8 quiet" / "vibr8 speak" | Mute or unmute spoken replies |
  | "vibr8 note" … "vibr8 done" | Dictate a longer voice note, sent as one message |
  | "vibr8 ring zero on" / "off" | Route your voice to Ring0, or straight to the session |

- **Nothing is recorded.** vibr8 doesn't save your audio or transcripts.

### A native Mac app
- Lives in the menu bar, with quick controls for listening and audio.
- Runs as a background service, so your sessions keep going when the window is closed, and it starts at login.
- Ring0 can put text and images on your clipboard, and read it, when you ask.
- Signed and notarized by Apple.

### Use it from your phone or iPad
Turn on **LAN Access** in the menu bar and open vibr8 in a browser on any device on your home network, voice included. It's off by default. Other devices sign in with the password you choose during setup.

---

## Requirements

- A Mac with **Apple silicon** (M1 or later)
- **macOS 14 Sonoma** or later
- **Claude Code**, installed and signed in on this Mac. vibr8 uses your existing Claude Code login. If you haven't set it up yet, install it from [claude.com/claude-code](https://claude.com/claude-code) and run `claude` once in Terminal to sign in.
- About **4 GB** of free disk space. The first launch downloads about 1.4 GB of on-device voice models.

## Install

1. Download the `.dmg` from the [latest release](../../releases/latest).
2. Open it and drag **vibr8** into **Applications**.
3. Open vibr8 from Applications. It walks you through setup: choosing a password and downloading the voice models.
4. When macOS asks, allow **Microphone** access (for voice) and the **Login Items** background item (for the vibr8 service).

## Coming soon

- **Linux**
- More of what vibr8 already does in development: an editor, a terminal, scheduled tasks, git worktrees for parallel sessions, desktop sharing, and more.

---

<sub>vibr8 is in early release. This repository hosts the installers. Bug reports and feedback are welcome in [Issues](../../issues).</sub>
