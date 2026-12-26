<p align="right">English · <a href="README.fa.md">فارسی</a></p>

<h1 align="center">Nahan</h1>
<p align="center"><b>Your private, encrypted drive, on your own Telegram.</b></p>

<p align="center"><img src="images/files.jpg" alt="Nahan's file list with photos, a video, a spreadsheet, a song and documents" width="820"></p>

> **Nahan** (نهان, *na-HAAN*) is Persian for "hidden".
> Here it means a place only you can open: your files are locked on your own device before they are stored.

Files go into a private Telegram channel that belongs to you. Nahan sets no storage limit of its own.

**This is the first version (1.0).** If something doesn't work, [tell us](../../issues/new/choose).

## Start here

1. **[Make your Nahan](INSTALL.md)** ([watch the video](https://make-nahan.pages.dev/guide-en.mp4)). It takes a few minutes, and you need a free Cloudflare account and Telegram.
2. Get the app for your device from **[Releases](../../releases/latest)**, or just use the website.

## Which file is for me?

| Your device | File in Releases |
|---|---|
| Windows 10 and 11 | `Nahan-Setup-….exe` |
| Windows 7, 8 and 8.1 (experimental) | `Nahan-Setup-old-windows-….exe` |
| Mac with macOS 13 or newer | the file ending in `.dmg` |
| Mac with macOS 10.13 to 12 (experimental) | the older-Mac file ending in `.zip` |
| Android 7 or newer | the file ending in `.apk` |
| iPhone, iPad, Linux | no app needed: open your Nahan address in the browser and add it to your home screen |

`apps.json` in the list is for the apps themselves, so they can find their updates. You don't need it.

The editions for older Windows and older Macs are experimental: they have been tried on fewer devices. They use an older engine that no longer gets security updates. Use a newer device for very private files.

## What it does

**[The full guide](GUIDE.md)** explains every part: backup, sharing, security, the editors and more.

- Opens photos, videos, music, PDF, Word, Excel, PowerPoint and books, with no other program
- Edits documents, spreadsheets, PDFs, photos and code
- Share links with a password, an end date and a view limit
- Search, notes, and files kept for offline use
- Two-step sign-in, approval of new devices, and a recovery key
- English and Persian, light and dark

<p align="center"><img src="images/pdf.jpg" alt="A PDF open in Nahan" width="405"> <img src="images/photo.jpg" alt="A photo open in Nahan" width="405"></p>
<p align="center"><img src="images/files-dark.jpg" alt="Nahan in dark mode" width="560"> <img src="images/phone.jpg" alt="Nahan on a phone" width="190"></p>

## How your files are kept

- A file and its name are locked on your device (AES-256) and only then sent. Telegram and Cloudflare hold locked pieces.
- Your password never leaves your device. Without your password or your recovery key, nobody can open your files, and we can't either.
- Everything runs on your own accounts. We don't have your files, your password or your keys, so we can't get them back for you.
- What isn't hidden: how many files you have, their sizes, and when they were added.
- A few optional features send content out, only when you use them. Things you send through your Telegram bot reach Telegram unlocked before Nahan locks them, and an AI you connect can read what you allow.

## Good to know

- Keep another copy of important files, as you would with any storage.
- Nahan is independent and isn't run by Telegram or Cloudflare. Changes to their rules or limits can affect it.
- Using Nahan means you accept the [terms](TERMS.md).

## Help and problems

- [Report a problem or suggest something](../../issues/new/choose)
- Found a security hole? Please [tell us privately](SECURITY.md), not in a public issue.

---

Idea and design: Farzad · Code written with the help of Claude · [Software by others](THIRD-PARTY.md)
