# Unearthed (Kindle and KOReader Sync)

> **Works with both Unearthed Online and Unearthed Local!**
>
> **[Unearthed Local](https://unearthed.app/local)** is a self-hosted, no-cloud version of Unearthed that you buy once and keep forever — available as a desktop app (Windows, macOS, Linux) **and as an always-on Docker version** you can run 24/7 on a NAS, mini PC, or home server.
>
> Previously, Unearthed Local could only export directly to a local Obsidian folder on the same computer. Now it works directly with **this Obsidian plugin** too. So you can sync your highlights, articles, and Daily Reflections straight into **Obsidian on desktop and Obsidian Mobile (iOS & Android)** from anywhere over Tailscale.
>
> Unearthed Local also comes with a companion mobile app — **[Unearthed Mobile](https://unearthed.app/mobile)**, for reading saved articles/RSS feeds and browsing your highlights on the go.

Unearthed seamlessly syncs your Kindle and KOReader highlights, notes, and saved articles to your preferred platforms.

A **Daily Reflection** is served to you each day with a quote, your note, book, author, and location. This plugin lets you use customisable templates so notes appear in Obsidian exactly the way you want, and it is smart enough to know which highlights already exist and only append new ones.

Currently, Unearthed supports receiving content from:

- **Kindle**
- **KOReader**
- **RSS feeds & Read-It-Later articles** *(via Unearthed Local & Unearthed Mobile)*
- **Manual imports / notes**

and sending to:

- **Obsidian** — desktop & **Obsidian Mobile** via this plugin (works with both **Unearthed Online** and **Unearthed Local**, including the always-on Docker version), or direct-to-vault from desktop Unearthed Local
- **Mobile** — via [Unearthed Mobile](https://unearthed.app/mobile) *(companion app for Unearthed Local)*
- **Notion**, **Supernotes** *(Unearthed Online)*
- **Craft Docs**, **Capacities** *(Unearthed Local)*
- And, of course, the **Unearthed** app itself.


## Kindle
Only the books visible in your Kindle notebook at [Amazon Kindle Notebook](https://read.amazon.com/notebook) will be synced.

## KOReader
Highlights and notes made in the KOReader app can now also be sent to Unearthed, and therefore Obsidian. These highlights will be merged with those from Kindle along with highlights created manually within Unearthed. If you have the same book in both Kindle and KOReader, the highlights will be merged to the same book so that when it appears in Obsidian, all the highlights are within the same book file.

## Tags

Unearthed.app (Unearthed Online) has a comprehensive solution for tagging highlights and notes. You can tag manually, including by selecting text inline. Within unearthed.app you will be able to see a graph view of all of your books, highlights, and tags connected together. These tags will be sent to your Obsidian vault as well, allowing you to connect your ideas together and keep them offline.

You can choose how tags are applied in **Plugin Settings → Tag mode**:

- **Tag files** (default) — Creates a separate note per tag inside `Tags/` with wiki links back to each source file.
- **Tag properties** — Adds tags directly to each source file's frontmatter as Obsidian tags.

![image](https://github.com/user-attachments/assets/15ce1a8d-3032-4f32-b4e4-61c9befd1464)
![image](https://github.com/user-attachments/assets/06e1332a-9196-4781-95d7-5b3b1a688efa)

## Useful Settings

### Choose your templates

Customisable templates allow you to get the data looking just the way you want.
_Beginning and ending the 'Source(book) template' with '---', will result in the data being added as Obsidian Properties._
![image](https://github.com/user-attachments/assets/9b6d1f4c-9a12-410b-ae65-1a3db6a32004)
![image](https://github.com/user-attachments/assets/036e3adf-05cb-4842-b111-3305137cfa68)

### Custom Colours
 - yellow
 - blue
 - pink
 - orange
 - red
 - green
 - olive
 - cyan
 - purple
 - gray

![image](https://github.com/user-attachments/assets/b36b1082-5784-4e75-9c0d-517b83c08816)

## Daily Reflection

![image](https://github.com/user-attachments/assets/e0bb8af3-1d8c-4037-a38a-89a339b371f4)

## All Quotes and Notes Synced

![image](https://github.com/user-attachments/assets/50bd5fc9-c13e-4c8c-86db-ddba0a88a4cd)

## How to Sync from Unearthed Local (Desktop, Always-On Docker & Obsidian Mobile)

If you use **[Unearthed Local](https://unearthed.app/local)** on your computer or running 24/7 in **Docker** on a NAS/home server, you can sync directly into Obsidian on desktop, iOS, and Android:

1. In Unearthed Local, open **Settings → Obsidian** and switch **Obsidian Sync Method** to **Via Obsidian Plugin**.
2. In **Settings → Connection Details**, set a **Secret** and click **Save**.
3. Install the **Unearthed** plugin in Obsidian (desktop or **Obsidian Mobile**) and open **Settings → Unearthed**.
4. Set **Connection mode** to **Unearthed Local (Self-Hosted)**.
5. Enter your **Server URL**:
   - **Always-on Docker / Obsidian Mobile / another device (via Tailscale):** `https://unearthed.<your-tailnet>.ts.net`
   - **Same computer as desktop Unearthed Local:** `http://localhost:6545`
6. Paste in your **Secret**, click **Test connection**, and hit **Sync** (or enable **Auto sync** so it pulls automatically whenever Obsidian opens).

*(If you run desktop Unearthed Local on the same machine as your Obsidian vault and don't need Obsidian Mobile sync, you can still use Unearthed Local's direct-to-folder export without installing this plugin.)*

## How to Sync from Unearthed Online (Kindle)

1. Compare [Unearthed Online](https://unearthed.app/online) vs [Unearthed Local](https://unearthed.app/local) at [unearthed.app](https://unearthed.app) and create an account if you'd like to use the cloud/online version.
2. Follow the prompts to sync your Kindle data to Unearthed (this uses the browser extension and an Unearthed API key: [Chrome](https://chromewebstore.google.com/detail/unearthed-app/aneeklbnnklhdaipicoakebmbedcgmfb), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/unearthed-app/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search)).
3. Once your books appear in Unearthed, install the **Unearthed** plugin in your Obsidian vault.
4. Create an Unearthed API key in Unearthed.app and paste it into **Unearthed API key** in the plugin settings, along with your **User ID**.
5. Press **Sync** next to **Manual sync** (or enable **Auto sync** to run each time Obsidian loads).

## How to Sync Your KOReader Books with Obsidian

1. This works with both [Unearthed Local](https://unearthed.app/local) and *Unearthed Online*. If you're using Unearthed Online, create an account on [unearthed.app](https://unearthed.app).
2. Follow the instructions on the [Unearthed KOReader Plugin](https://github.com/Unearthed-App/unearthed-koreader) repo to install the plugin on your KOReader device and connect it using an Unearthed API key.
3. Once your KOReader books appear in Unearthed, install this plugin in Obsidian, paste in your API key and User ID, and hit **Sync**.

## Open Source & Contributions

Unearthed.app, the browser extension, the Obsidian plugin, and KOReader plugin are all **open source**. I welcome contributions, feedback, and suggestions from the community. If you'd like to get involved, check out the repositories and feel free to submit a pull request or open an issue.
