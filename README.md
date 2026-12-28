<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light.png">
    <img src="docs/images/hero-light.png" width="900" alt="Haikos Clean — Know your disk. Keep what matters. Sample data, not a real Mac.">
  </picture>
</p>

# Haikos Clean

**Know your disk. Keep what matters.**

Haikos Clean is a native Mac app that shows what is actually filling your disk — app and browser caches, chat media, large and duplicate files, old installers, developer build folders, and local AI models — and moves only what you choose to the Trash.

Free to download. Runs natively on Apple silicon and Intel Macs with **macOS 12 Monterey or later**. Built by [HaikoTek Company Limited](https://haikotek.com/en).

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Direct download](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Website](https://haikosclean.haikotek.com) | [Tiếng Việt](README.vi.md)

This repository is for **public releases and issue tracking only**; the source code is not published here.

## Why Haikos Clean

Storage on a Mac fills up quietly, and most of it is not your active work: `node_modules` sitting in old repositories, Xcode `DerivedData` and simulators, package caches, Docker images, chat media, and gigabytes of AI tool data that macOS folds into System Data.

Haikos Clean scans locally on your Mac, organizes findings by source and project, and explains every item in plain language before you touch anything:

- what the item is and which app or tool created it
- how much space it uses
- what happens if you remove it, and whether it rebuilds on its own

Switch between **Everyday** mode for general Mac cleanup and **Dev & AI** mode for developer toolchains and local AI workspaces. Nothing moves until you review and confirm.

## Key features

### Overview, Ask Haikos, Storage Map & Make Room

- **Overview & Live Scan**: See how much space you can clear safely right away, broken down across four clear safety levels (**Rebuildable**, **Session loss**, **Your files**, and **Don't delete**), with live per-source progress and Pause/Stop controls.
- **Ask Haikos**: Ask in plain language (or type `@` and `/`) to find caches, chat media, heavy build folders, or large files — processed locally on your Mac, with no cloud AI.
- **Storage Map**: Interactive treemap showing where your storage went across caches, backups, media, System Data, and projects, with tabs for Cleanable map, Whole disk, Large files, Duplicates, and Make room.
- **Make Room**: Set a target amount of space to free. Haikos prioritizes the safest rebuildable items first and respects anything you previously restored.

### Everyday Mac care

- **Desktop & Downloads**: Triage Desktop and Downloads, spot large files and duplicates, and clear old `.dmg` and `.pkg` installers.
- **Apps & Leftovers**: Uninstall apps from `/Applications` and `~/Applications` along with orphaned leftovers, Group Containers, and user LaunchAgents; check for available updates and manage Login Items.
- **Mac Health**: Keep an eye on live disk, memory, CPU, and Trash vitals in the app and from the menu bar.
- **Undo & Restore**: Every cleaned item moves to the Trash with a receipt so you can put it back in its original folder with one click or `Cmd+Z`. Haikos never empties the Trash on its own.

### Developer toolchains & AI workspaces

- **AI tools & local models**: Review caches, finished worktrees, and saved chat sessions from Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI, and other AI tools; inspect local models from Hugging Face and LM Studio (listed, never pre-selected) and Ollama models with copyable `ollama rm` commands.
- **Projects**: Clear rebuildable folders (`node_modules`, `target`, `.venv`, `.build`, `.next`, `.turbo`, `dist`, `Pods`, `.terraform`) in cooling or dormant projects while leaving source code and open editor sessions alone.
- **Builds, Xcode & Android**: Clean `DerivedData`, SwiftUI Previews, Device Support, unlocked archives, iOS Simulators, Gradle caches, Android NDK, and AVDs.
- **Package caches & Docker**: Clear npm, pnpm, Yarn, Bun, Cargo, pip, CocoaPods, Flutter, and Homebrew caches, and copy official Docker cleanup commands (`Docker.raw` is never moved to the Trash).

## Built for safety

- **Review before cleaning.** Every item shows its path, size, safety level, and how it rebuilds. Nothing changes until you confirm.
- **Strict exclusions.** Source code, `.git` folders, `.env` files, SSH and GPG keys, macOS Keychains, and cloud credentials are never offered for cleaning.
- **Active work stays untouched.** Projects currently open in an editor or coding agent are skipped.
- **Trash first, easy to undo.** Everything moves to the Trash with a receipt so you can restore from Undo history on both Free and Pro plans.
- **Protect.** Detects exposed API keys in files and local AI chat histories using short fingerprints (with optional Touch ID lock) and helps you move keys into macOS Keychain. Key files are never offered for cleaning.

## Screenshots

All screenshots use sample data.

<p align="center">
  <img src="docs/screenshot.png" width="800" alt="Overview: see how much space is safe to clear now across four safety levels before cleaning. Sample data.">
</p>

<p align="center">
  <img src="docs/images/clean-review.png" width="800" alt="Ask Haikos: ask in plain language to find caches, chat media, large files, or heavy build folders locally on your Mac. Sample data.">
</p>

<p align="center">
  <img src="docs/images/projects.png" width="800" alt="Projects: clear rebuildable build folders in idle projects while keeping source code and active workspaces untouched. Sample data.">
</p>

<p align="center">
  <img src="docs/images/ai-tools.png" width="800" alt="AI Tools: review AI assistant caches, saved sessions, and local models from Hugging Face, LM Studio, and Ollama. Sample data.">
</p>

<p align="center">
  <img src="docs/images/restore.png" width="800" alt="Undo history: every cleanup moves items to the Trash with a receipt so you can put them back with one click or Cmd+Z. Sample data.">
</p>

## Installation

**System requirement:** macOS 12 Monterey or later. Free to download.

### Mac App Store

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Direct download

Download the signed and notarized universal `.dmg` (Apple silicon + Intel) from the [latest release](https://github.com/HaikoTek/haikos-clean-app/releases/latest), open it, and drag **Haikos Clean** to Applications. To check for signed updates later, open the **Haikos Clean** menu and choose **Check for Updates…**.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Update with:

```bash
brew upgrade --cask haikos-clean
```

Installing via Homebrew also adds the `haikos` CLI to your `PATH`. Running `haikos clean` prints a dry-run plan and exits without deleting anything; pass `--yes` to execute it. Docker is never included in CLI cleanup plans.

## Free and Pro

Both distribution channels include scanning, Trash-first cleaning, Undo & Restore, protected folders, Protect, Storage Map, Mac Health in the menu bar, and Desktop & Downloads triage.

Pro is a **one-time purchase** with no subscription and no renewal, backed by a **14-day Pro trial** that ends on its own with no automatic charge. Visit the [pricing page](https://haikosclean.haikotek.com/pro) for current details.

| | Mac App Store | Direct download |
| --- | --- | --- |
| Free plan | 3 scans/month, up to 5 GB cleaned per rolling 30 days | 3 scans/month, up to 5 GB cleaned per rolling 30 days |
| Pro price | $19.99 one-time (US price; Apple shows local currency) | $19 one-time |
| License | Every Mac on your Apple Account + Family Sharing (up to 5 members) | Up to 3 Macs, no renewal |
| Trial | 14 days, once per Apple Account | 14 days, once per device |

Purchases are tied to their distribution channel: an App Store purchase unlocks the Mac App Store build, and a Direct license unlocks the Direct / Homebrew build.

## Privacy

Scanning and cleaning run locally on your Mac. Your files, folder paths, and scan results stay on your device. There is no account required, no analytics, no advertising, and no tracking.

The Mac App Store build runs inside Apple's App Sandbox and never requests Full Disk Access. The Direct build connects only for user-initiated license activation and lightweight checks against a static update feed.

Read the full [Privacy Policy](https://haikosclean.haikotek.com/privacy).

## Bug reports & Support

To report a bug, [open an issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) and include your app version (from the **Haikos Clean** menu, choose **About Haikos Clean**), macOS version, install channel (Mac App Store, Direct, or Homebrew), and steps to reproduce. Please do not paste API keys, `.env` contents, license codes, or full chat transcripts.

You can also use **Send feedback** inside the app, visit [Support](https://haikosclean.haikotek.com/support), or email [info@haikotek.com](mailto:info@haikotek.com).

## License

Haikos Clean is proprietary software by **HaikoTek Company Limited** (Công ty TNHH HaikoTek). This repository hosts releases and issue tracking only; it does not contain source code.

The Mac App Store build is licensed under [Apple's Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). The Direct build is governed by our [Terms of Service](https://haikosclean.haikotek.com/terms) and [Refund Policy](https://haikosclean.haikotek.com/refund).

## Links

- [Product website](https://haikosclean.haikotek.com)
- [Latest release](https://github.com/HaikoTek/haikos-clean-app/releases/latest)
- [Guides & Blog](https://haikosclean.haikotek.com/blog)
- [Pricing](https://haikosclean.haikotek.com/pro)
- [Privacy Policy](https://haikosclean.haikotek.com/privacy)
- [Terms of Service](https://haikosclean.haikotek.com/terms)
- [Support](https://haikosclean.haikotek.com/support)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)
- [HaikoTek](https://haikotek.com/en)
- Email: [info@haikotek.com](mailto:info@haikotek.com)
