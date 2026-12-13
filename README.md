<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light.png">
    <img src="docs/images/hero-light.png" width="900" alt="Haikos Clean, a disk cleaner for developers on macOS. The Home screen after a scan shows 28.3 GB that can be freed safely. Sample data.">
  </picture>
</p>

# Haikos Clean

Haikos Clean is a Mac app that frees up disk space for developers. It finds the caches, build folders, old AI agent sessions and local AI models that tools like Cursor, Claude Code, Codex, Xcode, npm and Docker leave behind, shows you what each one is, and moves only what you pick to the Trash.

Version 1.1.3. Free to download. Runs on Apple silicon and Intel Macs with macOS 12 Monterey or later. Made by [Haikotek](https://haikotek.com/en).

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Direct download](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Website](https://haikosclean.haikotek.com) | [Tiếng Việt](README.vi.md)

This repository holds the releases and the issue tracker. The app's source code is not published here.

## Why developers use it

A Mac used for coding fills up fast, and most of it is not your work. It is `node_modules` in projects you have not opened in months, Xcode DerivedData, simulators, package caches, Docker data and gigabytes of AI tool leftovers. macOS lumps much of this into "System Data", which tells you nothing.

Haikos Clean scans for these files, groups them by project and tool, and tells you in plain words:

- what each item is and which tool made it
- how big it is
- what you lose if you remove it
- whether it comes back on its own

Nothing moves until you confirm.

## What it cleans

**AI coding tools**

- Caches and logs, finished worktrees, old chats, and orphan hooks and MCP entries from Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI, Qwen Code and other AI coding tools
- Local AI models from Hugging Face and LM Studio, listed but never ticked for you
- Ollama models, shown by size with an `ollama rm` command to copy, because Ollama models share files

**Xcode and iOS**

- DerivedData, SwiftUI Previews, Device Support, archives and iOS Simulators
- Archives of builds you shipped stay locked
- Simulators and archives wait 7 days in the Safety Net before they are removed

**JavaScript, Python, Rust and mobile**

- `node_modules` in idle projects, plus npm, pnpm, Yarn and Bun caches
- Build output such as `.next`, `.turbo` and `dist`
- pip cache and Python virtual environments (`.venv`)
- Cargo registry cache and Rust `target` folders
- Gradle caches, Android system images, the NDK and Android emulators
- CocoaPods cache and `Pods` folders, Flutter pub cache, Homebrew cache

**Docker**

- Shows how much space Docker uses and the official Docker commands to free it
- `Docker.raw`, the disk image Docker Desktop uses, is never moved
- Docker deletes images itself, so they can't be put back. The app asks every time.

**Desktop and Downloads**

- Large, old files and installers you no longer need, moved only when you pick them

## How it keeps your Mac safe

- **Preview first.** A review sheet lists every item with its full path, its size and how it comes back. Nothing moves until you confirm.
- **Never offered for cleaning:** source code, `.git` folders, `.env` files, SSH and GPG keys, Keychains and cloud credentials.
- **Open work is left alone.** Projects open in an editor or a coding agent are skipped.
- **Trash, then Restore.** Cleaned items go to the Trash with a receipt. Put a whole clean back, or one item, from Undo history. Restore is free on every plan.
- **Chats are handled with care.** An AI chat can't be rebuilt, so the app offers to save a copy first, with keys masked.
- **Keys stay private.** Protect lists key files and keys pasted into AI chats by a short fingerprint, never the value. You can lock the list with Touch ID.

## Screens

All screens use sample data.

<p align="center">
  <img src="docs/screenshot.png" width="800" alt="Home after a scan: 28.3 GB can be freed safely, with a disk bar and cards for other files, rarely used apps and Mac health. Sample data.">
</p>

<p align="center">
  <img src="docs/images/projects.png" width="800" alt="Projects screen: 8 projects on this Mac, 34.3 GB left behind by tools, with build folders such as node_modules, target and .venv listed by path and size. Sample data.">
</p>

<p align="center">
  <img src="docs/images/ai-tools.png" width="800" alt="AI tools screen: 12.3 GB from 12 AI tools, with caches, finished worktrees, old chats and orphan hooks for Cursor, Claude Code, Codex and others. Sample data.">
</p>

<p align="center">
  <img src="docs/images/clean-review.png" width="800" alt="Review before cleaning: frees about 28.3 GB, destination is the Trash, each item explains how it rebuilds, with Cancel and Move to Trash buttons. Sample data.">
</p>

<p align="center">
  <img src="docs/images/restore.png" width="800" alt="Undo history: 10.5 GB cleaned in the last 30 days, each clean with a Put back button and the days left in the Safety Net. Sample data.">
</p>

## Install

**Requirements:** macOS 12 Monterey or later, on an Apple silicon or Intel Mac.

### Mac App Store

[Get Haikos Clean on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912). The App Store version never asks for Full Disk Access. It asks you once to choose your Home folder.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Update with `brew upgrade --cask haikos-clean`, remove with `brew uninstall --cask haikos-clean`.

### Direct download

Download the signed and notarized `.dmg` from the [latest release](https://github.com/HaikoTek/haikos-clean-app/releases/latest), open it and drag Haikos Clean to Applications. The app checks for updates itself (Haikos Clean > Check for Updates) and installs only updates signed by Haikotek.

The App Store version and the direct download are the same app. Each store has its own purchase.

## Command line

When you install with Homebrew, the `haikos` command is on your `PATH`.

```bash
haikos scan            # list what it finds
haikos clean           # print a plan and exit, nothing is deleted
haikos clean --yes     # run the plan
```

Docker is never on that plan. `haikos mcp` lets a coding agent ask what is safe to clean through four read-only tools. The agent can ask, but it cannot delete.

## Free and Pro

The app is free to download. The Free plan includes 3 full scans a month and 5 GB of cleaning every 30 days, on both the App Store and the direct download. Your first clean always runs in full. Restore, protected folders, the Secrets list and the disk forecast in the menu bar stay free.

Pro removes the limits and adds features such as Docker and pnpm prune, saved chat copies for every project, and Autopilot on the direct download. Pro is a one-time purchase, not a subscription, and every copy can try it free for 14 days. See [pricing](https://haikosclean.haikotek.com/pro) for current prices.

## Privacy

Scanning and cleaning run on your Mac. Your files, file names and scan results are never uploaded. There is no account, no analytics and no tracking. Settings > Network lists every connection the app makes. Read the [Privacy Policy](https://haikosclean.haikotek.com/privacy).

## FAQ

**What is Haikos Clean?**
A Mac cleaner for developers. It finds caches, build folders, AI tool leftovers and local models that coding tools leave behind, and moves the ones you pick to the Trash.

**Is it safe to delete `node_modules` with Haikos Clean?**
Yes, for projects you are not working on. It goes to the Trash, and `npm install` brings it back when you open the project again. Projects open in an editor are skipped.

**Can I clear Xcode DerivedData?**
Yes. DerivedData is Xcode's build folder. Xcode makes it again on the next build, which takes a little longer that one time.

**Will it delete my code, `.git` or `.env` files?**
No. Source code, `.git` folders, `.env` files, SSH and GPG keys, Keychains and cloud credentials are never offered for cleaning.

**I cleaned, but my free space didn't change. Why?**
Items in the Trash still use space. Empty the Trash when you are sure. After that, they can't be restored.

**Does it upload my files?**
No. Everything runs on your Mac.

**Is Pro a subscription?**
No. Pro is a one-time purchase on both the Mac App Store and the direct download.

**Is it open source?**
No. Haikos Clean is a proprietary app. This repository hosts releases and issues only.

## Report a bug

[Open an issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) and include:

- the app version (Haikos Clean > About Haikos Clean)
- your macOS version
- where you got the app: Mac App Store, direct download or Homebrew
- the steps to reproduce it, and what you expected

Please do not paste keys, `.env` contents, license codes or full chat transcripts.

For questions and ideas, use Send feedback in the app or email [info@haikotek.com](mailto:info@haikotek.com).

## Links

- [Website](https://haikosclean.haikotek.com)
- [Guides](https://haikosclean.haikotek.com/blog)
- [Support](https://haikosclean.haikotek.com/support)
- [Pricing](https://haikosclean.haikotek.com/pro)
- [Privacy Policy](https://haikosclean.haikotek.com/privacy)
- [Terms](https://haikosclean.haikotek.com/terms) and [Refund Policy](https://haikosclean.haikotek.com/refund)
- [Release notes for 1.1.3](docs/releases/v1.1.3.md) and [all releases](https://github.com/HaikoTek/haikos-clean-app/releases)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

## License

Haikos Clean is proprietary software by HAIKOTEK COMPANY LIMITED. The Mac App Store version is covered by [Apple's Licensed Application End User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). The direct download is covered by the [Terms](https://haikosclean.haikotek.com/terms) on the website.
