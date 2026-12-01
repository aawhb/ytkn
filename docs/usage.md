# Using YT Knowledge Notes

## Defaults and one-time changes

Set your defaults in **Settings → YT Knowledge Notes**. Changes in the **Generate** window apply to that submission. Each queued run keeps the options in effect when you submitted it.

## Choose what to create

| What you want | Settings |
| --- | --- |
| Source details and a transcript | Turn **AI** off. Set **Transcript in note** to **Readable** or **Timestamped**. |
| A source note without captions | Turn **AI** off. Set **Transcript in note** to **Off**. |
| An AI-written note body | Turn **AI** and **Generate note body** on. Choose a template or enter custom instructions. |
| A TL;DR, mind map, or quotes without an AI-written body | Turn **AI** on and **Generate note body** off. Select the sections you want in **Quick setup**. |

AI needs a transcript even when **Transcript in note** is **Off**. To set up a model, see [AI providers and local models](providers.md).

## Choose where notes go

### Current note

For a single URL, **Current note** replaces the selection or inserts at the cursor position you had when you opened **Generate**. Selecting a YouTube link before opening **Generate** also fills in the URL field.

If the note changes before the run starts, the plugin rejects the saved selection. Reopen **Generate** and submit the run with the new selection or cursor position. After a run has started, a failure or cancellation callout can remain in place of the selection. Check the note before retrying.

### Append to active note

**Append to active note** adds the result to the end of the note you started from after generation succeeds. The generated title uses a level-two heading and the body headings move down one level. Appending preserves the note’s properties and filename.

### Folder

Enter a **Destination folder**. The plugin creates it if needed. **Open created note** opens the first note in the batch in a new tab as soon as it is created. This is off by default.

### Note titles and filenames

**Use source title as note name** is on by default. It names new files after the video, playlist, or channel. With a single URL and **Current note**, it can also rename the open note.

Turn it off to keep the current filename. New files then use names such as `Video Note` or `Playlist Note`. Individual notes from a playlist or channel use the collection title with a sequence number.

## Choose what the note contains

Use **Advanced settings → General** in the **Generate** window to adjust the layout for one submission.

### Media

Set **Media embed** to **Video**, **Thumbnail**, or **Off**. Combined playlist and channel notes use the first available video for media.

### Note properties

**Include frontmatter** adds YAML note properties. In plugin settings, open **Frontmatter properties** to select and reorder built-in properties or add blank fields such as `topic`. For a single submission, edit the property names in **Advanced settings → General**. Use **Frontmatter tags** to add tags separated by commas or spaces.

### Source information

Use **Source metadata position** to place the source details above or below the note body. The plugin adds those details from YouTube.

### Transcript

**Transcript in note** controls the transcript callout. Expand it to read the captions.

- **Off** omits the callout.
- **Readable** groups captions into paragraphs.
- **Timestamped** adds a time to each paragraph. Keep **Link timestamps to YouTube** enabled to jump to that point in the video.

Under **Transcript language**, **YouTube default** uses the first available track. With **Preferred language, then default**, enter a code such as `en` or `fr` under **Preferred language code**. The plugin uses YouTube’s default track if it finds no match.

## Shape AI-assisted notes

### Built-in templates

With **Generate note body** enabled, set **AI instructions** to **Built-in template** and choose a **Content template**.

| Template | Use it for | Extra controls |
| --- | --- | --- |
| General knowledge note | Takeaways, applications, and limits | |
| Study notes | Concepts, self-test questions, and facts to review | Learner level |
| Implementation note | Steps, tools, code patterns, and pitfalls | |
| Deep dive (topic reference) | A mental model and a reference for a topic | Audience level |
| Full extract | A detailed record of claims, examples, sources, and numbers | Extraction density |
| Research dossier | Claims and evidence for a specific question | Research inquiry (required), Evidence standard |

### Custom instructions

Choose **Custom instructions** under **AI instructions** and describe the body you want. For example, ask for a short checklist of the steps the speaker demonstrates. The other settings still control where source details, media, and the transcript appear.

### Optional AI sections

In **Quick setup**, choose **TL;DR** for a callout near the top, **Mind Map** for a Mermaid diagram, or **Memorable Quotes** for a quote section. In plugin settings, these choices are grouped under **Additional sections**. Check generated quotes against the source before reusing them.

## Generate notes from multiple URLs

Separate links with spaces, line breaks, or commas. The plugin removes exact duplicate URLs. One unsupported link blocks the whole submission until you correct or remove it.

All URLs in a submission share the same settings. **Current note** and **Append to active note** both append multiple results in order without renaming the note. Use **Folder** if any playlist or channel uses **One note per video**.

## Generate notes from playlists

**Playlist and channel output** applies to both playlists and channels. A video link with a `list` parameter imports the playlist. Remove that parameter to import just the video.

| Output | Folder | Current note | Append to active note |
| --- | --- | --- | --- |
| **One note per video** | Saves each video as a separate note | For a single playlist or channel URL, reserves the current note for the first video and saves the rest beside it | Unavailable |
| **One combined note** | Saves one file for the playlist or channel | For a single URL, replaces the selection or inserts at the cursor | Appends one section |

Under **When a transcript can't be fetched**, choose **Skip video and continue** or **Stop current run** for the playlist or channel. A later URL in the queue can still run. Use source-only output if you need an entry for a video without captions.

## Generate notes from channels

Paste the channel’s full URL from YouTube. Channel ID URLs and older `/c/` or `/user/` links also work. To import a playlist from the channel’s Playlists, Podcasts, or Releases tab, open the playlist and copy its link.

Under **Channel**, choose **Videos**, **Shorts**, and **Streams** as needed. **Streams** imports completed replays. A single URL ending in `/videos`, `/shorts`, or `/streams` preselects that type.

**Items per selected type** defaults to **Latest** with 10 items per type. For example, a limit of 10 with Videos and Shorts selected fetches up to 10 of each. **All available** processes everything YouTube exposes for the selected types.

## Use the queue

Each submission becomes a batch, with one run per URL. The queue processes runs in order. Open **Manage queue** from the command palette or the status bar while work is active. **Recent results** shows completed, skipped, failed, and canceled runs.

Use **Cancel** beside a run to stop it or remove it from the queue. **Cancel all runs** stops the active run and removes waiting runs. Reloading the plugin clears the queue and recent results. Completed notes and saved reports stay in the vault.

To retry, read the failure reason in **Recent results** or the report, then resubmit the affected URLs. See [Troubleshooting](troubleshooting.md).

## Run reports

With **Include report** enabled, expand the **Report** callout after the batch finishes to see outcomes, saved note paths, transcript languages, and any warnings or failure reasons. Playlists and channels can list results by video.

- **First generated note** appends the report to the first available output note. This is the default. If the batch saves no note, the outcome is available in **Recent results**.
- **Separate report note** saves the report beside the generated notes. If no result has a note path, look in the vault root.
