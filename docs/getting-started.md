# Getting started

Save a captioned video or import a playlist or channel. You need Obsidian 1.13.1 or newer on desktop or mobile.

## Install from Community Plugins

1. Open **Settings → Community plugins**. If the vault is in restricted mode, select **Turn on community plugins**.
2. Select **Browse** and search for **YT Knowledge Notes**.
3. Select **Install**, then **Enable**. [Community plugin listing](https://community.obsidian.md/plugins/ytkn)

## Create a note without AI

1. Open the command palette and run **YT Knowledge Notes: Generate**.
2. Paste a link to a captioned YouTube video you want to save.
3. Turn **AI** off. Under **Output destination**, choose **Folder** and enter a folder name such as `Video notes`. The plugin creates the folder if needed.
4. Choose **Timestamped** under **Transcript in note**. Turn on **Open created note** and select **Generate**.

In the new note, expand **Transcript** and select a timestamp to open that moment on YouTube. **Link timestamps to YouTube** is on by default and is available under **Advanced settings → General**.

To keep these choices for future runs, set them in **Settings → YT Knowledge Notes**. Choices you make in the **Generate** window apply to that submission. [Output settings and destinations](usage.md#choose-where-notes-go)

## Add AI-assisted content

1. In **Settings → YT Knowledge Notes → AI**, connect a provider and add a model to **Model order**. [Provider setup](providers.md#basic-setup)
2. Run **YT Knowledge Notes: Generate** again with the same video link. Turn on **AI** and **Generate note body**.
3. Set **AI instructions** to **Built-in template** and **Content template** to **Study notes**. Choose a **Learner level** and select **TL;DR** or **Mind Map** if you want those sections.
4. Choose **Folder**, enter a folder for your study notes, and select **Generate**. Open the note and expand a question under **Self-test**.

To compare outputs, generate a **Research dossier** from the same video. Enter a question in **Research inquiry** and use a different destination folder. The dossier organizes the speaker’s claims and evidence around your question. [Templates and optional AI sections](usage.md#shape-ai-assisted-notes)

## Other installation methods

### Install with BRAT

To track a GitHub release or prerelease, install and enable **BRAT** in Obsidian. Run **BRAT: Add a beta plugin for testing** from the command palette and enter `aawhb/ytkn`. Once installed, enable **YT Knowledge Notes** under **Settings → Community plugins**. [BRAT quick guide](https://tfthacker.com/brat-quick-guide)

### Install manually

1. Download `main.js`, `manifest.json`, and `styles.css` from **Assets** on the same [YT Knowledge Notes release](https://github.com/aawhb/ytkn/releases/latest).
2. Place the three files in `plugins/ytkn/` inside your vault’s configuration folder. The default path is `.obsidian/plugins/ytkn/`.
3. Reload Obsidian and enable **YT Knowledge Notes** under **Settings → Community plugins**.
