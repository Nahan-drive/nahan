<p align="right">English · <a href="GUIDE.fa.md">فارسی</a></p>

# Everything Nahan can do

Not set up yet? Start with [Make your Nahan](INSTALL.md).

**[Files](#files)** · **[Open](#open-files)** · **[Edit](#edit-files)** · **[Share](#share-and-receive)** · **[Backup](#backup-and-recovery)** · **[Security](#sign-in-and-security)** · **[Devices](#several-devices)** · **[Offline](#offline)** · **[Notes](#notes-and-dates)** · **[Search](#search)** · **[Music and video](#music-video-and-links)** · **[Downloader](#downloader)** · **[Telegram bot](#telegram-bot)** · **[AI](#connect-an-ai)** · **[Control panel](#control-panel)** · **[Settings](#look-language-and-speed)**

## Files

- **Add:** press **New**, or drop files and folders on the page. You can upload a file or a whole folder, make a folder, document, spreadsheet, text file or blank PDF, scan with the camera, take a photo or video, or record sound.
- **Big files** are cut into pieces. If your internet drops, the upload goes on from where it stopped.
- **A file's menu** (the three dots, or right-click) has rename, move, download, star, details and the rest. Select several files to do one thing to all of them.
- **Versions:** upload a file again with the same name and the old one is kept under its versions. You can go back to it.
- **Bin:** deleted files stay in the bin for 30 days. Change this in Settings.
- **Space** shows what takes room, the biggest files and duplicates.

## Open files

Photos (iPhone HEIC too), video, music, PDF, Word, Excel, PowerPoint, EPUB books, ZIP, text and code open inside Nahan. Books, PDFs and videos continue from where you stopped.

- **PDF:** search, bookmarks, notes on a page and paper or night colours. Scanned pages get selectable text.
- **Light copies** of big photos and videos open fast on a slow line. The original stays as it is.
- **Accurate copy** of a Word file, when tables or layout don't look right. This uses your own GitHub: it converts the file there for a few minutes and then deletes it.

## Edit files

| File | What you can do |
|---|---|
| Document | Write, format, tables, pictures. Save as Word or PDF |
| Spreadsheet | Cells, formulas and formatting |
| PDF | Draw, write, highlight, fill and sign, rearrange pages, lock with a password |
| Photo | Crop, rotate, adjust, filters, text, blur, resize, convert |
| Sound and video | Cut, change volume and speed, remove silence |
| Text and code | Colours, a web page preview and running Python |

A light edit keeps the original. A full save makes a new version.

## Share and receive

**Send a file or folder:** open its menu and choose **Share**. You can set:

- a name for the link
- view only, or download and print as well
- how long it works, and how many views and downloads are allowed
- a password, a watermark, and the countries it opens in

The key is after the `#` in the link, so copy the whole link. You can change, pause or remove a link later in **Shared**, and see its visits.

**Receive files:** **New › Request files** makes a link that lets others upload to you. They see nothing else in your Nahan.

**Your links have an address of their own**, on another domain from your Nahan. People who get a link don't see where you sign in.

## Backup and recovery

Your files are in your Telegram channel. The list of files, folders and notes, and the locked keys, are in your Cloudflare database. **You need both**, so keep a backup of the list.

| | Weekly backup, by itself | Backup you download |
|---|---|---|
| Where to turn it on | Settings › Backup | Settings › Backup › **Download backup** |
| Where it goes | Your Telegram channel. The last 4 are kept | Your device |
| How it opens | Only with your **recovery key** | With the password you had then |
| Works with Nahan closed | Yes | No |

We suggest turning on the weekly one and downloading one now and then.

**To get everything back** on a new Nahan:

1. [Make a new Nahan](INSTALL.md).
2. On its first page press **Restore from a backup instead** and choose the backup file.
3. Paste the token of the **same bot** and pick the **same channel**.
4. Sign in with your old password.

Links you sent before don't open on a new Nahan. Make them again.

**Also useful:**

- **Second copy channel** keeps every file in two Telegram channels.
- **Check every file** makes sure all the pieces are still in Telegram.
- **Export everything** downloads all your files, unlocked, as ZIPs.

These three are in the Control panel.

**If you forget your password:** press "Forgot password?" on the sign-in page and enter your recovery key. All devices are signed out. You can make a new recovery key in Settings.

## Sign-in and security

- **PIN** for quick unlocking on one device.
- **Two-step sign-in** with a code from an app like Google Authenticator.
- **Approval of new devices:** even with the right password, a new device waits until you approve it.
- **Automatic lock** after some minutes without use.

In **Security** you also find:

- a security check that says what would make it stronger
- the devices that are signed in, and the sign-in history
- alerts in your Telegram for new sign-ins and wrong passwords
- sign-in only from certain countries or internet addresses
- blurring Nahan when you switch apps, and asking for the PIN before sharing or deleting
- **Emergency lock:** signs out every device and pauses every link. Your files stay safe

Your home internet address can change. If you allow only certain addresses, you may lock yourself out. Your recovery key opens it again.

## Several devices

Use the website or the apps for Windows, Mac and Android. On iPhone, iPad and Linux, add the page to your home screen.

**Settings › Link a new device** shows a QR code. Scan it with the new device, check that both show the same 4 numbers, and approve. No password is typed there.

**To open another Nahan in an app**, use **Settings › Leave this Nahan**. The app signs out, removes what it kept on the device and goes back to its first page. Your files in Nahan stay safe.

## Offline

Choose **Keep offline** in the menu of a file or folder. It opens at once and without internet. Changes wait until you're back online.

## Notes and dates

- Quick notes in topics, and longer pages with headings, lists, tables, pictures and files.
- Pin, tag, search and export notes.
- **Note, tags and date** in a file's menu lets you add a description, tags and a reminder, such as the end of a contract. Reminders can come to your Telegram.

## Search

Search looks in names, tags and descriptions. You can also turn on searching **inside** documents, PDFs and text files, and inside scans and photos. The reading is done on your own device.

## Music, video and links

- Playlists, a floating player, a sleep timer, speed and repeat.
- Subtitles, other sound tracks and formats such as MKV.
- **Play a link:** paste the address of a video, a live stream or a channel list and it plays without being saved.
- The Windows, Mac and Android apps can also play files on your device without uploading them.

## Downloader

Give it a link. Nahan saves the file on your device or in your Nahan. For fast downloads that don't use your internet, [connect your GitHub](INSTALL.md#part-5-fast-downloads-with-github-optional).

## Telegram bot

**Settings › Connect my Telegram.** Send your bot a file, photo or text and it goes to Nahan, even when Nahan is closed.

- Write `#folder` in the caption to choose the folder.
- For files bigger than 20 MB use **New › Split for Telegram**.
- Only your own Telegram account can use the bot.
- What you send this way reaches Telegram unlocked, and Nahan locks it afterwards.

## Connect an AI

In **Settings** you can connect ChatGPT, Claude or another AI. It can list, search, read and save files and notes. You choose what it may do, and it can ask you each time.

What the AI reads goes to that company. Don't share its secret address with anyone.

## Control panel

**Settings › Control panel** shows the health of your bot, channel and database, today's use of Cloudflare's free limits, and what happened lately. It also has cleaning up unfinished uploads and making thumbnails for old photos.

## Look, language and speed

- English and Persian, the Gregorian or Persian calendar, light and dark, glass and an accent colour.
- The number of upload connections, an upload speed test, and smaller photos before upload.
- [Updating the apps and your server](INSTALL.md#updating).

Something missing or not clear? [Tell us](../../issues/new/choose).
