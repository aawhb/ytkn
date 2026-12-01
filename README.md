# YT Knowledge Notes

**Turn YouTube videos, playlists, and channels into Obsidian notes.**

Paste one link or import several at once. Create one Markdown note per video or combine a collection into a single note. Use local or hosted AI models to turn the same transcript into study questions, a research dossier, or a note shaped by your own instructions.

![A channel import creates five Obsidian notes, then the same video is shown as study notes, a research dossier, and a mind map.](docs/assets/demo.gif)

*Source videos and captions courtesy of [NASA Goddard](https://www.youtube.com/@NASAGoddard).*

- **Scope a channel import.** Choose videos, Shorts, or completed stream replays. Set a limit per type or bring in everything available.
- **Choose what each note keeps.** Embed a playable video or thumbnail, apply tags, and choose properties such as channel, upload date, and duration.
- **Jump back to the source.** Read available captions in your note. Select a linked timestamp to open that passage on YouTube.
- **Check a bulk import.** The run report shows which videos became notes, where the notes were saved, and why any videos were skipped or failed.
- **Choose how AI runs.** Set your preferred model and fallback order. Change the order for an individual submission when needed. Captions and source details work without an AI model or API key.
- **Shape the AI output.** Choose a template or write custom instructions. Add a TL;DR, a mind map, or memorable quotes independently of the note body.

## Install

In Obsidian, open **Settings → Community plugins → Browse**, find **YT Knowledge Notes**, and select **Install**, then **Enable**. The plugin works on desktop and mobile with Obsidian 1.13.1 or newer. [Community plugin listing](https://community.obsidian.md/plugins/ytkn) · [BRAT or manual installation](docs/getting-started.md#other-installation-methods)

## Import your first playlist

1. Run **YT Knowledge Notes: Generate** from the command palette and paste a playlist link.
2. Turn **AI** off, set **Output destination** to **Folder**, and enter a folder name such as `Video notes`.
3. Choose **One note per video** under **Playlist and channel output**. Set **Transcript in note** to **Timestamped** and select **Generate**.
4. Open a note in that folder and expand **Transcript**.

To import a channel, paste its link, choose the content types, and use **Items per selected type** to limit the import or select **All available**. [Channel options](docs/usage.md#generate-notes-from-channels) · [Try a single video or compare AI templates](docs/getting-started.md)

## Documentation

- [Choose note content, destinations, and batch options](docs/usage.md)
- [Connect an AI provider or local model](docs/providers.md)
- [Troubleshoot captions, missing notes, and failed runs](docs/troubleshooting.md)

## Privacy

The plugin fetches captions and source details directly from YouTube. When you request AI content, transcript text, source details, and your instructions go to the local server or hosted provider you select. The plugin collects no telemetry. [Privacy and security](SECURITY.md#privacy-notes)

## Help and feedback

[Report a bug](https://github.com/aawhb/ytkn/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/aawhb/ytkn/issues/new?template=feature_request.yml) · [Contribute](CONTRIBUTING.md)

[Quality checks](https://github.com/aawhb/ytkn/actions/workflows/quality.yml) · [CodeQL](https://github.com/aawhb/ytkn/actions/workflows/codeql.yml) · [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/aawhb/ytkn)

## License

[GNU GPL v3 or later](LICENSE).
