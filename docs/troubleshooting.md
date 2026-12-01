# Troubleshooting

Open **YT Knowledge Notes: Manage queue** to see active work and errors under **Recent results**. If you enabled a report, check it for individual playlist or channel results. [Run reports](usage.md#run-reports)

## My submission is rejected before it starts

- **YouTube link.** One unsupported URL blocks the batch. Fix the link named in the notice. Use a channel's Home, Videos, Shorts, or Live link, or an individual playlist link.
- **Destination.** Open a Markdown note before running **Generate** with **Current note** or **Append to active note**. For **Folder**, enter a folder path. [Choose where notes go](usage.md#choose-where-notes-go)
- **Mixed inputs.** Use **Folder** for multiple URLs that include a playlist or channel set to **One note per video**.
- **AI options.** Select a model and fill in any required instructions or template fields.

## A video has no transcript

Check whether the video plays and has captions on YouTube. If a preferred language fails, try **YouTube default** to test the first available track. Try a second captioned video to isolate the problem.

- For source details without captions, turn **AI** off and set **Transcript in note** to **Off**. AI needs captions even when transcript text is hidden.
- To continue a playlist or channel past an unavailable transcript, set **When a transcript can't be fetched** to **Skip video and continue**. **Stop current run** stops that playlist or channel at the first transcript failure.

## A playlist does not go where I expect

For one playlist or channel set to **One note per video**, **Current note** puts the first video in the open note and creates the rest alongside it. Use **Folder** to save every note in a folder you choose. To use **Append to active note**, select **One combined note**. [Choose where notes go](usage.md#choose-where-notes-go)

If a channel returns too few videos, check **Items per selected type** and your selected types. **Streams** includes only completed replays. [Channel options](usage.md#generate-notes-from-channels)

## I can't find a generated note or report

- **Target note changed or moved.** Reopen the note, set the selection or cursor, and run **Generate** again. If a failed or canceled **Current note** run replaced your selection with a status callout, check an earlier snapshot for the original text. [Obsidian File recovery](https://obsidian.md/help/plugins/file-recovery)
- **No new tab.** Check the destination folder. **Open created note** opens only the first note in a **Folder** submission.
- **No report.** Reports are saved at the end of a submission. With **First generated note**, expand the report at the end of that note. With **Separate report note**, look in the vault root if no note was saved. [Run reports](usage.md#run-reports)

## The note layout is not what I expected

Check the run's **General** tab for media, properties, source placement, and transcript format. **Append to active note** uses nested headings and keeps existing frontmatter. [Note content](usage.md#choose-what-the-note-contains)

If an AI section is missing, check the template and selected sections in **Quick setup**. The plugin can save the note even when the model omits a requested section. If you enabled a report, check it for the warning. [Shape AI-assisted notes](usage.md#shape-ai-assisted-notes)

## I want to use the plugin without AI

Turn **AI** off in the generation window. Choose **Readable** or **Timestamped** for a transcript, or **Off** for source details only. [Create a note without AI](getting-started.md#create-a-note-without-ai)

## Generate says that I need an AI model

Select a model in **Model order** or turn **AI** off for this run. If you have no models, add a provider first. [Provider setup](providers.md#basic-setup)

## My provider or model will not connect

- **Authentication error.** Check the provider type, whether the correct **API key** secret is linked, and whether the key has access to the selected model. [API key secrets](providers.md#create-and-select-an-api-key-secret)
- **OpenAI-compatible server.** Confirm that the server runs and **Base URL** matches its API address, including `/v1` if required. [OpenAI-compatible providers](providers.md#openai-compatible)
- **Rate limit or quota error.** For a rate limit, wait and retry. For an exhausted quota, check your provider account or select another model.

Use a short captioned video to test generation after changing one setting.

## A local model works on desktop but not mobile

On mobile, `localhost` refers to the mobile device. Use the computer's network address and check that the device can reach the server there. [Local servers on mobile](providers.md#local-servers-on-mobile)

## Model discovery fails, but the server is running

Some providers allow generation without exposing a model list. Open the provider, use the plus button in **Models** to enter the exact model ID, then select it in **Model order**. [Model selection](providers.md#model-selection)

## Requests time out or take too long

Increase **Request timeout (seconds)** if an AI request needs longer. For a large playlist or channel, try **One note per video**, a faster model, or a shorter template. If you only need the source material, turn **AI** off. [Requests and timeouts](providers.md#requests-and-timeouts)

## Cancellation does not immediately stop my local model

In **Manage queue**, select **Cancel** for one run or **Cancel all runs** to clear the queue and cancel the active run. Completed notes stay in the vault. A provider may finish processing after the plugin stops waiting for it.

## Where are API keys stored?

Obsidian SecretStorage holds the key. The plugin saves the selected secret ID in its settings. If you rotate a key, update the secret and check that the provider still points to it. [API key secrets](providers.md#create-and-select-an-api-key-secret)

## Report a problem

Include the plugin version, Obsidian version, platform, steps to reproduce, and full error message. For an AI problem, include the provider type. Remove API keys, private notes, and private transcripts from the report and any screenshots. [Report a bug](https://github.com/aawhb/ytkn/issues/new?template=bug_report.yml)

Report security issues privately. [Security policy](../SECURITY.md)
