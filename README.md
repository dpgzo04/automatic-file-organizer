# Automatic File Organizer: How They Work, What They Cost, and Which One Fits Your Setup

A Downloads folder with 2,000 files in it doesn't get that way because you're lazy. It gets that way because sorting files by hand is boring, repetitive work that always loses to the next task. An automatic file organizer fixes this at the root: it watches the folders you choose and sorts every new file the moment it arrives, using rules you define once. Set it up on a Sunday evening, and the folder takes care of itself from then on.

This guide covers how these tools actually work, which safety features separate the good ones from the reckless ones, what each credible option costs in December 2026, and which one makes sense for your specific setup — Windows, Mac, or both.

If you've already read enough comparisons and just want the pick: **File Arbor** is the best value for most people. It runs on Windows and macOS, costs $24.99 once (no subscription), and has a genuinely useful free tier so you can test it before paying. You can check the current plans and download it here: 👉 [File Arbor plans and download](https://www.creem.io/affiliate?code=AFFPITIGS8RX)

## How an automatic file organizer actually works

Every tool in this category follows the same skeleton, and the differences are in the details:

1. **Folder watching.** The app monitors one or more folders — typically Downloads, Desktop, and Documents, including nested subfolders if you allow it.
2. **Rule matching.** Each file gets checked against your rules: extension, name pattern (often with full regex), file size, age, source folder, or in the more capable tools, the text *inside* the file — a PDF, a scan, even EXIF photo metadata.
3. **Actions.** Move, copy, rename, tag, compress to ZIP, send to trash, or run a shell command. Good tools let you chain several actions per rule.
4. **The safety net.** This is where quality shows. A preview or dry run that shows exactly what *will* happen before anything moves. An undo that actually reverses a run. Sensible handling of name clashes so nothing gets silently overwritten.

That last point matters more than any feature list. You're handing a program permission to move your files around unattended. If it can't show you a preview and undo its own work, it doesn't belong on your machine.

There's one mechanical detail worth knowing: a file that's still downloading isn't ready to be moved. Decent organizers wait until the download is actually finished before touching it, so you don't end up with half a PDF in your Documents folder.

## File Arbor: the pick for Windows and Mac

File Arbor (version 1.5, Windows 10/11 and macOS 11+) hits the combination most people want: real-time sorting, flexible rules, honest safety features, cross-platform support, and a one-time price instead of a subscription.

Here's the full plan lineup as shown on the official site:

| Plan | Price | Billing | What you get | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | Forever | 1 watched folder, 2 rules, 100 files on day one then 20/day, extension filter only, Move to Recycle Bin + Rename actions, manual mode only | [Download](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |
| Pro | $24.99 | One-time, lifetime updates | Unlimited folders & rules, Auto Mode + scheduled runs, all filters (regex, size, date), values-from-documents naming, subfolder scanning, shell commands, permanent delete, priority support, 30-day refund guarantee | [File Arbor Pro — $24.99 once](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |

What earns Pro its price, specifically:

- **Auto Mode.** Files get sorted the instant they appear, not on a schedule you have to remember.
- **Conditional rules.** Combine conditions in one rule — "name starts with IMG *and* extension is .jpeg" — instead of stacking one filter per rule.
- **Values from documents.** This is the standout feature. Pro can read a date, a number, or a total from inside a PDF, Word file, or scan, and use it in the file name or folder path. You teach it by clicking the value once on a sample document; scans and photos are processed locally on your computer. For invoices and receipts, this turns "scan_0042.pdf" into something you can actually find six months later.
- **Token-based folder structures.** Build destinations from the date, parts of the filename, or a photo's camera and capture date, and the app creates the subfolders itself.
- **Action History with per-item undo.** Every move, rename, deletion, and command run is logged, and you can undo a single action straight from the history — not just the whole last run.
- **Shell commands.** Trigger your own scripts when a rule matches, so the organizer plugs into workflows you already have.

Privacy posture: everything runs locally, files never leave your computer, and the app sends only anonymous usage statistics — never file names or contents.

One honest limitation of the free plan: it's extension-filter-only and manual-mode-only, with a 100-files-on-day-one cap. That's enough to verify the tool does what you need on a test folder, but real automatic sorting — the entire point — requires Pro. Given that Pro is $24.99 once with lifetime updates and a 30-day refund guarantee, the decision isn't a hard one.

## If you're Mac-only, two strong alternatives

**AutoShelf** ($29.99 Pro in-app purchase, currently $14.99 with code TIDYDESKTOP until January 10; requires macOS 14 Sonoma or later) goes deeper on *content* than anything else in this list. Its Pro rules can match files by the text inside images, PDFs, and scans (via Live Text and OCR), and by EXIF photo metadata — camera, lens, ISO, aperture, shutter speed, GPS. It converts media formats, compresses images, sends photos straight into your Photos library, and even ships a built-in MCP server so you can drive it from AI agents or the command line. The free tier gives you one rule plus 79 ready-made templates, and a new "Suggested Rules" feature learns from rules you've already built — though it deliberately never copies rules that delete files or run scripts. If your messy folders are full of screenshots, scanned documents, and photos, AutoShelf's content-aware matching is the reason to pick it over File Arbor.

**Hazel** ($42 one-time) is the veteran of the category and deliberately uses no AI. You write the rules yourself, and it runs them reliably forever — with deep macOS integration that includes tagging and Spotlight. It's the right choice if you enjoy building automation and want the most battle-tested Mac tool, and the wrong choice if you want a friendly interface that sets up in ten minutes. There's a 14-day free trial.

## Windows, dead simple: Automatic Folder Organizer

If you don't want rules and regex at all — just "PDFs go to Documents, videos go to Videos, stop asking me" — Heren Labs' **Automatic Folder Organizer** on the Microsoft Store does exactly that. It watches multiple folders, sorts new files on arrival, organizes into subfolders by type, extension, year, or month, runs silently in the system tray, offers a one-click "Organize Now" for folders that are already a mess, and lets you undo any move from its History tab. It's fully local: no account, no internet connection, no telemetry, and the executable is about 6 MB. It's less configurable than File Arbor, but for pure set-and-forget tidying it may be all you need.

## Free and open-source options

If $24.99 is a hard no, or you simply prefer open source:

- **S-Organizer** (free, Apache 2.0, Python 3.10+, Windows installer or `pip install s-organizer`) monitors folders in real time, matches by extension, name pattern, size, age, or content keywords inside PDF, DOCX, XLSX, CSV, TXT, and image EXIF data, and keeps an undo history that persists across sessions. Rules are plain JSON files, which means you can version-control them — a genuinely nice touch. It's an alpha-stage project, so expect rougher edges than a commercial product.
- **Simple Organizer** (free, open source, Windows and Linux — no macOS) sorts folders into category folders like Images, Documents, and Videos, with a preview-first workflow where nothing moves until you confirm, staging mode, multi-level undo covering your last 20 manual and 20 automatic runs, and a duplicate finder. It's feature-complete as of v3.6.0 and now receives bug fixes only.
- **DropIt** (free, Windows) is capable but effectively unmaintained — the latest version, 8.5.1, dates back to February 2018. It works, but I'd hesitate to build a long-term workflow on it.
- **Organize** (free, open source, all platforms, v3.4.0 from November 2026) is a command-line tool with YAML rules and an `organize sim` preview command. Powerful and scriptable, but there's no graphical interface at all and no built-in real-time monitoring — you'd pair it with something like fswatch or Task Scheduler. Only for people comfortable in a terminal.

## A word on AI-powered organizers

Tools like **Sortio** (free plan; Pro at $14.99/month or $99/year) and MacPaw's **Eney** (available through Setapp, 14-day trial with 10,000 AI credits, requires an M-series Mac on macOS 15+) sort and rename files using AI, which is genuinely handy when you don't want to define rules at all. But note the pricing model difference: an AI subscription costs $99–$119+ per year, indefinitely, while File Arbor and AutoShelf are one-time purchases. If your sorting needs follow predictable patterns — and most people's do — rules are cheaper and more deterministic. AI earns its cost when your files are genuinely unpredictable.

## Before you commit to any of them: the safety checklist

Whatever you pick, run it through these five questions. Every serious tool in this category passes; anything that fails one deserves suspicion.

1. **Can you preview before it acts?** A dry run showing exactly which files a rule will touch should be standard.
2. **Can you undo?** Not "undo the last batch" as your only option — ideally per-action undo from a history log.
3. **What happens on a name clash?** The answer should never be "silently overwrites."
4. **Does it wait for downloads to finish** before moving files?
5. **Where does your data go?** The best tools here are all local-first: File Arbor works offline and sends only anonymous stats, AutoShelf makes no network requests of its own, and Automatic Folder Organizer has no internet connection at all. Your files should never be a cloud upload requirement.

## Quick answers

**Will this mess up my files?** With preview plus undo, the realistic worst case is a file in the wrong folder, which you reverse in one click. Back up anything irreplaceable before the first run anyway — that's true of every tool, including the ones I recommend.

**Do I need the paid version?** For File Arbor, yes, if you want automatic sorting at all — the free plan is manual mode with an extension filter. For AutoShelf, the free tier (one rule, 79 templates) is usable, but OCR and EXIF matching are Pro.

**One-time or subscription?** File Arbor ($24.99 once), AutoShelf ($29.99 once), and Hazel ($42 once) all cost the same in year five as they do today. Sortio's Pro runs $99/year. Over five years that's roughly a $470 difference for similar core functionality.

**Can it read what's *inside* my files?** File Arbor Pro extracts a date, number, or total from PDFs, Word files, and scans for naming. AutoShelf matches text inside images and PDFs via OCR and reads photo EXIF metadata. S-Organizer searches content keywords. Basic store tools match file names and types only.

If the cross-platform, pay-once, keep-it-forever description fits how you like to buy software, start with File Arbor's free plan on a test folder, and upgrade when it's earned it: 👉 [File Arbor — plans and download](https://www.creem.io/affiliate?code=AFFPITIGS8RX)
