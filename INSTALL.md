<p align="right">English · <a href="INSTALL.fa.md">فارسی</a></p>

# Make your Nahan

<p align="center"><a href="https://make-nahan.pages.dev/guide-en.mp4"><img src="images/video-en.jpg" alt="Watch the video: make your Nahan" width="640"></a><br><sub>Watch all the steps in under two minutes · Voice: elevenlabs.io</sub></p>

You need a computer or phone with a browser, a free [Cloudflare](https://dash.cloudflare.com/sign-up) account and Telegram. It costs nothing.

If you already use Cloudflare for other projects, make a separate free account for Nahan. The key below can change every Worker, Pages site and D1 database on its account.

## Part 1. Put Nahan on your account

1. Open **[make-nahan.pages.dev](https://make-nahan.pages.dev)**.

   <img src="images/make-1.png" alt="The Make your Nahan page asking for a Cloudflare key" width="560">

2. **Get the key.**
   - Press **Open Cloudflare** and sign in. The **Create token** page opens with everything already filled in. Don't change anything.
   - Check that **Token expiration** says **No expiration**. The key then keeps working for later updates.
   - Scroll to the bottom and press **Continue to summary**.
   - You should see the four lines in the table below. Press **Create Token**.
   - Copy the key. Cloudflare shows it only once.

   | Right | What it's for |
   |---|---|
   | Workers Scripts: Edit | Puts Nahan's server on your account and updates it |
   | D1: Edit | Makes the database for Nahan's settings and the list of your files |
   | Cloudflare Pages: Edit | Makes a separate address for your share links, so they never show where you sign in |
   | Account Settings: Read | Finds your account. It can't change anything there |

   If Cloudflare shows another page after you sign in, go back and press **Open Cloudflare** again.
3. Paste the key in the page, pass the "I'm not a robot" check, and press **Next**.
4. Your address always starts with `nahan`. If you like, add something after it, for example `nahan-7kq2mx`, so that nobody can guess it. The page shows how the address will look. Then press **Make it**.

   <img src="images/make-2.png" alt="Choosing a name" width="560">

5. When it's ready, press **Open my Nahan**. Use this full link the first time: only this link can set your Nahan up, so don't share it.

   <img src="images/make-3.png" alt="Nahan is ready, with its link" width="560">

Your key goes through this page to Cloudflare, only for the steps you press. The page doesn't save it and doesn't send it to the people who made Nahan or to anyone else.

If you leave the box ticked, the page hands the key to your own new Nahan, so you don't have to paste it again. Leave the page open until you have chosen your password in Part 3.

## Part 2. Connect Telegram

1. **Make a bot.** In Telegram open [@BotFather](https://t.me/BotFather), send `/newbot`, and give it a name and a username that ends in `bot`. BotFather sends you a long token.
2. **Make a channel.** In Telegram choose New Channel and set it to **Private**.
3. **Add the bot to the channel.** Open the channel's settings › Administrators › Add administrator, choose your bot, and allow **Post messages** and **Delete messages**.
4. Send any message in the channel, like "hi".
5. In Nahan, paste the token and press **Check bot**. Press **Find channels** and pick yours.

   <img src="images/setup.png" alt="Nahan's setup: bot, channel and password" width="620">

Never give the bot's token to anyone, and don't delete messages from the channel: they are your files.

## Part 3. Password and recovery key

1. Choose a password of at least 12 characters.
2. Nahan shows a **recovery key**. Write it down or save it somewhere outside Nahan.

If you lose both the password and the recovery key, your files can't be opened by anyone.

### Your Cloudflare key and updates

If you opened Nahan with the button and left the box ticked, your key is already saved in it, and your Nahan server updates by itself.

If not, you can save it once at any time:

1. In your Nahan open **Settings** and go to **Updates**.
2. Under "Server version", press **Keep a Cloudflare key for automatic updates**.
3. Paste the key from Part 1 and press **Save**.

**Who can use this key?** Only you.

- It is used for one thing: updating your own Nahan server. When a new version is out, this happens by itself while you are signed in to Nahan.
- It is locked with your password on your device before it is saved, and only the locked copy is kept, in your own database.
- Nobody else can open it, and that includes the people who made Nahan.
- During an update it is unlocked on your device and goes through your own server to Cloudflare. It isn't kept there.

To take it out, press **Remove the Cloudflare key** in the same place.

If you'd rather not keep the key, delete it in your Cloudflare profile › API tokens. Nahan works without it, but it can't update by itself: you make a new key for each update.

## Part 4. Install the app (optional)

Get your file from [Releases](../../releases/latest), then type your Nahan address the first time it opens. You can also paste the whole link of a new Nahan there.

The apps aren't signed by Microsoft or Apple, because that costs money every year. So you see a warning the first time:

| Device | What to do |
|---|---|
| Windows | On "Windows protected your PC", press **More info**, then **Run anyway** |
| Mac (`.dmg`) | Drag Nahan into Applications and open it. If the Mac stops it, go to System Settings › Privacy & Security, scroll down and press **Open Anyway** |
| Older Mac (`.zip`) | Open the zip, move Nahan into Applications, then right-click it and choose **Open** |
| Android | Open the `.apk` and allow your browser to install apps when it asks |
| iPhone and iPad | In Safari: Share › **Add to Home Screen** |

Download Nahan only from this page.

## Part 5. Fast downloads with GitHub (optional)

Give Nahan a link and your own GitHub downloads the file, locks it and sends it to your Nahan. Your internet isn't used, and your device can be off. You need a free [GitHub](https://github.com/signup) account.

In your Nahan open **Downloader** and, at the bottom, **Fast download through GitHub**:

1. **Make my copy on GitHub** opens a filled-in page. Press **Create repository**. Leave it on **Private**.
2. **Make the key on GitHub** opens the next page. Under **Repository access** choose **Only select repositories** and pick `nahan-downloader`. The permission is already chosen. Check that **Expiration** says **No expiration**, then press **Generate token** at the bottom and copy the key.
3. Paste the key in Nahan and press **Connect**.

This key can only start and stop downloads in that one repository. It isn't the same as your Cloudflare key. Downloads use your own GitHub account's free monthly minutes.

## Updating

- **The apps** tell you when a new version is out and install it with one press. Android asks you to confirm.
- **Your server:** if you saved your Cloudflare key, it updates by itself soon after you open Nahan, and you can go on working. If you didn't, a card asks for the key each time you open Nahan until it is updated. Your files, password and settings stay as they are. Before a version goes in, your Nahan checks that it is exactly the one listed in our GitHub releases.
- **Update mine**, on [make-nahan.pages.dev](https://make-nahan.pages.dev), does the same from outside your Nahan. Use it if you didn't save a key, or if your Nahan stops opening. It needs a key, made as in Part 1. A key only reaches the Cloudflare account it was made on, so the page lists the Nahans on that account; if you have more than one, choose which to update. An older Nahan also gets its own address for share links here.

## Deleting your Nahan

This can't be undone. Without the database, nobody can open the files left in the Telegram channel, not even with your password or recovery key. **First download everything you want to keep.**

1. In Cloudflare open **Workers & Pages**. Delete the share-link site first (its name looks like `silk-jnpwv`), then your Nahan: open each one, go to **Settings** and delete it at the bottom.
2. Open **D1**, choose the database with your Nahan's name and delete it.
3. In your Cloudflare profile open **API tokens** and delete the key named Nahan.
4. In Telegram delete the channel. To remove the bot, send `/deletebot` to [@BotFather](https://t.me/BotFather).
5. Remove the app from your devices.

Check the names before you delete, especially if you have other projects on the same account.

## If something goes wrong

| You see | Try this |
|---|---|
| "Cloudflare didn't accept this key" | Copy the whole key again. If the key had an end date that has passed, make a new one with the button |
| The new address doesn't open | Wait a minute or two; a new address needs time to start |
| "No channel found yet" | Check the bot is an admin of the channel, send a new message there and press Find channels again |
| "Open Nahan with the full link" | Use the link from the last step of Part 1, with everything after `#` |

Still stuck? [Ask here](../../issues/new/choose). Never put your key, token, password or recovery key in a message.
