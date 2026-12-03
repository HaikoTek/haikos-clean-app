# Haikos Clean

A Mac app that finds and cleans the caches, old agent sessions, build folders and local AI models that AI coding tools and developer toolchains leave behind.

You review each item first. Most cleanups go to the Trash, so a wrong pick can come back from Restore.

![Haikos Clean 1.1.0 Home: a Scan this Mac button, a card for caches that rebuild on their own, and Make Room sizes of 10, 20 and 50 GB. Sample data, not a real Mac.](docs/screenshot.png)

Haikos Clean is made by [Haikotek](https://haikotek.com/en). It runs on a **Mac with Apple silicon** and **macOS 12 Monterey or later**. This page describes version **1.1.0**. The app is on the [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912). This repository hosts **releases and issues only**; the source code is not published here.

[Tiếng Việt](README.vi.md)

## What it does

The app scans leftovers from developer and AI coding tools, explains each one, and moves only what you pick. After a scan, Review groups what it found and ticks nothing for you. Every row says what it is, what you lose and whether it comes back. Protected folders are never offered.

**Home, Review and Make Room**

- One Scan button on Home. If caches that rebuild on their own are found, a card offers them and opens the review sheet first.
- Make Room: pick 10, 20 or 50 GB; Haikos ticks the safest items first, and remembers what you put back.
- Old Projects: rebuildable folders such as `node_modules`, `target`, `.venv` and `.build` in projects idle for more than 60 days. Source code stays put.

**AI coding tools and local models**

- Caches, finished worktrees, old chats and orphan hooks from 16 AI coding tools, including Cursor, Claude Code and Codex
- Local AI models from Hugging Face and LM Studio, listed and never pre-ticked
- Ollama models shown by size, with a copyable `ollama rm` command — those models can share files, so they are not deleted by hand

**Xcode and iOS**

- Xcode Deep Clean: DerivedData, SwiftUI Previews, Device Support and archives. Archives of builds you shipped stay locked.
- iOS Simulators, held for 7 days in the Safety Net and restorable until then

**JavaScript and other toolchains**

- `node_modules`, and npm, pnpm, Yarn and Bun caches
- Next.js (`.next`), Turborepo (`.turbo`) and `dist` build output
- Cargo registry cache and Rust `target` folders
- pip cache and Python virtualenvs
- Gradle caches, Android system images, the NDK and Android AVDs
- CocoaPods cache and `Pods` folders
- Flutter pub cache and SDK
- Homebrew cache
- Shared app and tool caches
- Large, old files in Desktop and Downloads, moved only when you pick them

**Disk Map, Project Map, Secrets and Restore**

- Disk Map of what Haikos measured, and Project Map of every code project as a bar you can read at a glance
- Machine status and free space in the menu bar, on every plan
- Secrets: 15 groups of key-file places, shown by a short fingerprint, with an optional Touch ID lock. They are never offered for cleaning.
- Restore timeline with Put back and the days left, plus a Weekly report

Projects that are open in an editor or a coding agent are left alone.

Some tools, such as Docker, cannot be cleaned from inside the App Store sandbox. For those, the app shows the official Terminal command so you can run it yourself. The disk image Docker Desktop uses is never moved to the Trash. On the direct download, unused images can be removed in Pro after you confirm; nothing those commands delete can be put back.

## What it never touches

These are never offered for cleaning:

- Source code
- `.git` folders
- `.env` files
- SSH and GPG keys
- Keychains
- Cloud credentials

## Install

**Requires** a Mac with Apple silicon and macOS 12 Monterey or later. Free to download. The Mac App Store and direct builds are the same app, with a separate purchase for each store.

### Mac App Store

[Download on the Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Direct download

The notarized `.dmg` is not published yet. When it is, it will be on [haikosclean.haikotek.com](https://haikosclean.haikotek.com). Until then, use the Mac App Store.

### Homebrew (coming soon)

The website lists this command, available once the direct `.dmg` and the `haikotek/tap` tap are published:

```bash
brew install --cask haikotek/tap/haikos-clean
```

Until then, use the Mac App Store or the website.

With Homebrew, the `haikos` command is also on your `PATH`. `haikos clean` prints a plan and exits without deleting anything; add `--yes` to run it. Docker is never on that plan.

## Free and Pro

Prices below are from [the pricing page](https://haikosclean.haikotek.com/pro) as of 3 December 2026 (Asia/Saigon). Check that page for the current figures.

Both versions include scan, clean to the Trash, Restore, protected folders, Secrets, the disk forecast in the menu bar, and Desktop & Downloads. Pro is a **one-time purchase**, with a 14-day trial that ends on its own and charges nothing.

| | Mac App Store | Direct download |
| --- | --- | --- |
| Pro price | $19.99 one-time (US price; Apple shows the price for your country) | $19 once (USD; tax or VAT may be added) |
| License | Pro on every Mac signed in to your Apple Account, with Family Sharing for up to 5 family members | One license for up to 3 Macs, no renewal |
| Trial | 14 days, once per Apple Account | 14 days, once per device |
| Free cleaning | Caches that rebuild themselves, without a cap; everything else up to 5 GB every 30 days | No cleaning cap |
| Make Room on Free | 3 runs | The plan is visible; Pro runs it |
| Refund | Through Apple at [reportaproblem.apple.com](https://reportaproblem.apple.com) | Full refund within 30 days: email [info@haikotek.com](mailto:info@haikotek.com) from your receipt address |

Purchases stay in their store: an App Store purchase unlocks the App Store version; a direct license unlocks the direct download.

Pro adds unlimited cleaning, Make Room as often as you like, saved AI chat copies for every project, unlimited Freeze, hiding a found key in place, your own reclaim rules, and a short explanation on each row. Autopilot weekly check, stored weekly plans and Agent Bridge (after you confirm) are Pro features of the direct download only.

## Privacy

Scanning and cleaning run on your Mac. Your files, file names and scan results are never uploaded. There is no account, no analytics, no advertising and no tracking.

The app may download a short product notice in your language, and it sends feedback only if you choose to. The App Store version never asks for Full Disk Access; it asks once for the Home folder. The direct download also does a license check that you start, and a daily check of a version file that contains nothing about you. No project files are sent. App Store purchases are verified by StoreKit on your Mac.

Full details: [Privacy Policy](https://haikosclean.haikotek.com/privacy).

## Reporting bugs

Please [open an issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) on this repository. A short report is enough if it includes:

- App version (Haikos Clean → About Haikos Clean)
- macOS version
- Which build you are using: Mac App Store, direct download, or Homebrew
- Steps to reproduce, and what you expected

Do not paste secret keys, `.env` contents, license codes, or full chat transcripts.

## Feedback

Use **Send feedback** in the app, or email [info@haikotek.com](mailto:info@haikotek.com). Feature ideas and support questions are welcome there too.

## License

Haikos Clean is a proprietary app by HAIKOTEK COMPANY LIMITED (Công ty TNHH Haikotek). This repository hosts releases and issue tracking; it does not contain the source code.

The Mac App Store version is licensed under [Apple's Licensed Application End User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). The direct download is covered by the [Terms](https://haikosclean.haikotek.com/terms) and [Refund Policy](https://haikosclean.haikotek.com/refund) on the product site.

## Links

- [Product site](https://haikosclean.haikotek.com)
- [Guides](https://haikosclean.haikotek.com/blog)
- [Pricing](https://haikosclean.haikotek.com/pro)
- [Privacy Policy](https://haikosclean.haikotek.com/privacy)
- [Terms](https://haikosclean.haikotek.com/terms)
- [Support](https://haikosclean.haikotek.com/support)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)
- [Haikotek](https://haikotek.com/en)
- Email: [info@haikotek.com](mailto:info@haikotek.com)
