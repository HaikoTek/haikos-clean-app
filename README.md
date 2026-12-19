<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light.png">
    <img src="docs/images/hero-light.png" width="900" alt="Haikos Clean — Know your disk. Keep what matters. Sample data, not a real Mac.">
  </picture>
</p>

# Haikos Clean

**Know your disk. Keep what matters.**

Haikos Clean is a native Mac app that shows what fills your disk—app and browser caches, chat media, large and duplicate files, old installers, developer build folders, and local AI models—and moves only what you pick to the Trash.

Free to download. Runs on Apple silicon and Intel Macs with **macOS 12 Monterey or later**. Made by [HaikoTek Company Limited](https://haikotek.com/en).

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Direct download](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Website](https://haikosclean.haikotek.com) | [Tiếng Việt](README.vi.md)

This repository hosts **releases and issue tracking only**; the source code is not published here.

## What it does

A Mac fills up fast, and most of it is not your work: `node_modules` in dormant projects, Xcode `DerivedData` and simulators, package caches, Docker data, chat media, and gigabytes of AI tool leftovers that macOS lumps into "System Data".

Haikos Clean scans locally on your Mac, groups findings by source and project, and tells you in plain words:

- what each item is and which tool created it
- how much space it takes
- what you lose if you remove it, and whether it rebuilds automatically

Nothing moves until you confirm.

**Overview, Ask Haikos, Storage Map & Make Room**

- **Overview & Live Scan**: See **Safe to free now** and **Found in total** at a glance, with live per-source scan progress and Pause/Stop controls.
- **Ask Haikos**: Ask in plain language (or type `@` / `/`) to find caches, chat media, old builds, or large files—processed locally on your Mac.
- **Storage Map**: Interactive treemap showing where your space went across caches, backups, media, System Data, and projects.
- **Make Room**: Pick a target size; Haikos selects the safest rebuildable items first and respects what you previously restored.

**Everyday Mac Care**

- **Library**: Triage Desktop & Downloads, spot large files and duplicates, and clear old `.dmg` / `.pkg` installers.
- **Apps & Leftovers**: Uninstall apps together with orphaned leftover files, check available updates, and manage Login Items.
- **Mac Health**: Live disk, memory, CPU, and Trash vitals in the app and menu bar.
- **Undo & Restore**: Cleaned items move to the Trash with a clear Undo timeline so you can put items back.

**Developer Toolchains & AI Workspaces**

- **AI coding tools & local models**: Caches, finished worktrees, and saved chats from Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI, and other AI tools; local models from Hugging Face and LM Studio (listed, never pre-ticked); Ollama models shown by size with a copyable `ollama rm` command.
- **Projects**: Rebuildable folders (`node_modules`, `target`, `.venv`, `.build`, `.next`, `.turbo`, `dist`, `Pods`) in dormant projects while leaving source code and active editor sessions untouched.
- **Xcode, iOS & Android**: `DerivedData`, SwiftUI Previews, Device Support, unlocked archives, iOS Simulators, Gradle caches, Android NDK, and AVDs.
- **Package caches & Docker**: npm, pnpm, Yarn, Bun, Cargo, pip, CocoaPods, Flutter, and Homebrew caches; official Docker cleanup commands (`Docker.raw` is never moved to the Trash).

## How it keeps your Mac safe

- **Preview first.** Every item shows its path, size, and how it rebuilds. Nothing moves until you confirm.
- **Never offered for cleaning:** source code, `.git` folders, `.env` files, SSH and GPG keys, macOS Keychains, and cloud credentials.
- **Open work is left alone.** Projects open in an editor or coding agent are skipped.
- **Trash, then Restore.** Deletions go to the Trash with a receipt so you can restore from Undo history on every plan.
- **Protect.** Detects exposed API key files and keys in local AI chat histories by short fingerprint (with optional Touch ID lock) and helps move keys into macOS Keychain. Key files are never offered for cleaning.

## Screens

All screens use sample data.

<p align="center">
  <img src="docs/screenshot.png" width="800" alt="Overview: see what is safe to free now and review every item before cleaning. Sample data.">
</p>

<p align="center">
  <img src="docs/images/clean-review.png" width="800" alt="Ask Haikos: ask in plain language to find caches, chat data, large files, or old builds locally on your Mac. Sample data.">
</p>

<p align="center">
  <img src="docs/images/projects.png" width="800" alt="Projects: clean rebuildable developer build folders while keeping source code untouched. Sample data.">
</p>

<p align="center">
  <img src="docs/images/ai-tools.png" width="800" alt="AI Tools: tidy up AI chats, caches, and local models from Hugging Face, LM Studio, and Ollama. Sample data.">
</p>

<p align="center">
  <img src="docs/images/restore.png" width="800" alt="Undo history: everything moves to the Trash first with clear restore options. Sample data.">
</p>

## Install

**Requires** macOS 12 Monterey or later. Free to download.

### Mac App Store

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Direct download

Download the signed and notarized universal `.dmg` (Apple silicon + Intel) from the [latest release](https://github.com/HaikoTek/haikos-clean-app/releases/latest), open it, and drag **Haikos Clean** to Applications. Check for signed updates via **Haikos Clean → Check for Updates…**.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Update with `brew upgrade --cask haikos-clean`.

With Homebrew, the `haikos` CLI is also added to your `PATH`. `haikos clean` prints a plan and exits without deleting anything; add `--yes` to run it. Docker is never included in that plan.

## Free and Pro

Both builds include scanning, Trash-first cleaning, Undo/Restore, protected folders, Protect, Storage Map, Mac Health in the menu bar, and Desktop & Downloads triage.

Pro is a **one-time purchase** with no subscription and no renewal, backed by a **14-day Pro trial** that ends on its own and charges nothing. Check [the pricing page](https://haikosclean.haikotek.com/pro) for current figures.

| | Mac App Store | Direct download |
| --- | --- | --- |
| Free plan | 3 scans/month, up to 5 GB cleaned per rolling 30 days | 3 scans/month, up to 5 GB cleaned per rolling 30 days |
| Pro price | $19.99 one-time (US price; Apple shows local pricing) | $19 one-time |
| License | Every Mac on your Apple Account + Family Sharing (up to 5 members) | Up to 3 Macs, no renewal |
| Trial | 14 days, once per Apple Account | 14 days, once per device |

Purchases stay in their respective store: an App Store purchase unlocks the Mac App Store build, and a Direct license unlocks the Direct / Homebrew build.

## Privacy

Scanning and cleaning run locally on your Mac. Your files, paths, and scan results are not uploaded. There is no account, no analytics, no advertising, and no tracking.

The Mac App Store build runs inside Apple's App Sandbox and never asks for Full Disk Access. The Direct build performs only user-initiated license checks and a lightweight version check against a static update feed.

Full details: [Privacy Policy](https://haikosclean.haikotek.com/privacy).

## Reporting bugs & Support

Please [open an issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) with your app version (**Haikos Clean → About Haikos Clean**), macOS version, install channel (Mac App Store, Direct, or Homebrew), and steps to reproduce. Do not paste API keys, `.env` contents, license codes, or full chat transcripts.

You can also use **Send feedback** in the app, visit [Support](https://haikosclean.haikotek.com/support), or email [info@haikotek.com](mailto:info@haikotek.com).

## License

Haikos Clean is proprietary software by **HaikoTek Company Limited** (Công ty TNHH HaikoTek). This repository hosts releases and issue tracking only; it does not contain source code.

The Mac App Store build is licensed under [Apple's Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). The Direct download is governed by our [Terms](https://haikosclean.haikotek.com/terms) and [Refund Policy](https://haikosclean.haikotek.com/refund).

## Links

- [Product site](https://haikosclean.haikotek.com)
- [Latest release](https://github.com/HaikoTek/haikos-clean-app/releases/latest)
- [Guides & Blog](https://haikosclean.haikotek.com/blog)
- [Pricing](https://haikosclean.haikotek.com/pro)
- [Privacy Policy](https://haikosclean.haikotek.com/privacy)
- [Terms](https://haikosclean.haikotek.com/terms)
- [Support](https://haikosclean.haikotek.com/support)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)
- [HaikoTek](https://haikotek.com/en)
- Email: [info@haikotek.com](mailto:info@haikotek.com)
