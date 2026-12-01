# AI providers and local models

Connect a provider for AI-written notes, TL;DR callouts, mind maps, or memorable quotes. Source details and transcripts work without a provider or API key.

## Basic setup

1. Open **Settings → YT Knowledge Notes → AI** and select **Add provider**.
2. Enter a unique **Provider name** and choose the **Provider type**. See [provider types](#choose-the-correct-provider-type).
3. Set **Base URL** for an OpenAI-compatible service. If the service requires an API key, [link an Obsidian secret](#create-and-select-an-api-key-secret).
4. Select **Add provider**, then open the new entry under **Providers** and select **Fetch models**. If discovery is unavailable, [add the model manually](#model-selection).
5. Return to **AI** settings. Under **Model order**, select **Add model** and choose the model you want to use.

## Choose the correct provider type

Select **OpenAI**, **Anthropic**, or **Google Gemini** when connecting directly to that service. These types use the service's standard endpoint and require its API key.

### OpenAI-compatible

Choose **OpenAI-compatible** for Ollama, LM Studio, llama-server, or a hosted service with a compatible chat completions API. Enter the base URL from the service's documentation, including `/v1` if required. The plugin appends `/chat/completions` for generation and `/models` for discovery. Link an API key only if the endpoint requires authentication.

## Create and select an API key secret

1. In the provider's **API key** row, select **Link...** if no secret is selected.
2. Select an existing secret, or create one with a name such as `openai-api-key` and paste the key as its value.
3. Confirm the secret is selected in **API key**.

Obsidian stores the key in SecretStorage. YT Knowledge Notes saves the secret ID in its settings. [Obsidian secret storage guide](https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/Guides/Store%20secrets.md)

## Set up Ollama

Start Ollama and download the model you want. Follow [Basic setup](#basic-setup) with **OpenAI-compatible** and the default **Base URL** `http://localhost:11434/v1` when Ollama and Obsidian are on the same device. Leave **API key** empty for the default local server. [Ollama's local API documentation](https://docs.ollama.com/api/openai-compatibility#local-server-usage)

## Local servers on mobile

When Obsidian runs on a phone or tablet, `localhost` refers to that device. To use a server on your computer, configure it to accept connections from your device on a trusted network and use the computer's network address in **Base URL**. Keep the server's port and API path. [Ollama network setup](https://docs.ollama.com/faq#how-can-i-expose-ollama-on-my-network)

## Model selection

If **Fetch models** leaves out a model you can use, open the provider and select the plus button in **Models**. Enter the exact **Model ID** the server expects, including any tag, and select **Save**. Then add that model to **Model order**.

Put your preferred model at the top of **Model order**, followed by any fallbacks. If an attempt fails, the plugin tries the next model and continues with it for the rest of that run. You can change the order for one submission under **Advanced settings → AI** in the generation window.

## Requests and timeouts

Obsidian sends the transcript and instructions directly to the provider used for generation. If a fallback uses a different provider, it receives the input needed to complete the same work. [Security policy](../SECURITY.md)

**Request timeout (seconds)** under **Generation parameters** sets how long the plugin waits for each AI request. A long transcript can take several requests. Increase the timeout if one request needs more time. After cancellation or a timeout, the provider may finish a request it already received and may still charge for it.

## If setup does not work

Check the key, URL, and model using [Troubleshooting](troubleshooting.md#my-provider-or-model-will-not-connect).
