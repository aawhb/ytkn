# Security Policy

## Supported Versions

Security fixes are made against the latest published GitHub release.

## Private Reporting Channels

Please report vulnerabilities privately through GitHub's private vulnerability reporting flow:

- [GitHub private vulnerability reporting](https://github.com/aawhb/ytkn/security/advisories/new)

Do not open a public issue for a vulnerability before coordinated disclosure.

## Reporting a Vulnerability

Please include enough detail for the maintainer to reproduce, assess, and disclose the issue safely. A useful report includes:

- plugin version
- Obsidian version and platform
- steps to reproduce
- expected impact
- any relevant console errors with secrets removed

## Disclosure and Response Expectations

The maintainer aims to:

- acknowledge new vulnerability reports within 7 days
- share a status update at least every 30 days while a report is open
- coordinate public disclosure after a fix is available, or within 90 days when that is not possible

Do not include API keys, vault contents, or private transcripts in public issues or vulnerability reports.

## Privacy Notes

YT Knowledge Notes requests source details and captions directly from YouTube. When you request AI output, the plugin sends transcript text, source details, and your instructions directly to the selected model provider. If a request falls back to a model from another provider, that provider also receives the input for that request. The plugin collects no telemetry.

Obsidian SecretStorage holds provider API keys. The plugin’s `data.json` stores the selected secret IDs alongside provider, model, and output settings.
