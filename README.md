# QuantBrowser Agent

QuantBrowser Agent is an AI agent that works in your own browser, built by [Quantrinity](https://github.com/quantrinitylab). Tell it a task in the side panel; it reads pages, clicks, types and moves between tabs to get it done, and it asks you before it submits, sends, deletes or uploads anything.

QuantBrowser Agent is a fork of [Nanobrowser](https://github.com/nanobrowser/nanobrowser) (`nanobrowser/nanobrowser`, Apache-2.0), forked at upstream commit `09ffdf4`. See [Attribution](#attribution) below.

## Features

- **Chat in the side panel**: say what you need in plain words. The agent reads pages, clicks, types and moves between tabs.
- **Several tasks at once**: each task works in its own tab group, so you can run a few side by side and keep browsing.
- **You choose when it asks**: pick Ask or Auto mode, and set rules for each site (see below).
- **Your choice of model**: Quanti AI, another cloud provider, or a local model. Pick the model and reasoning effort per chat.
- **Images and files**: attach images, text files or a screenshot of the current tab. The agent can also upload your files to a page.
- **Save results**: the agent can save its work, such as a CSV table or a Markdown report, to your Downloads folder.
- **Shortcuts**: save a prompt you use often and start it by typing `/`.
- **Voice input**: speak instead of typing, with OpenAI's or Gemini's voice model.
- **Memory and chat history**: tell the agent what to keep in mind in every chat; go back to any chat, edit a message and run it again, or export it as Markdown.
- **Language and theme**: English, Simplified Chinese or Traditional Chinese, in light or dark.

## Browser support

- **Supported:** Chrome and Edge.
- **Not tested:** Firefox, Safari and other Chromium-based browsers (Opera, Arc, Brave and others).

## You decide what the agent may do

| What the agent does | Ask mode (default) | Auto mode |
| --- | --- | --- |
| Read pages, click links, scroll, move between tabs | Goes ahead | Goes ahead |
| Submit, send, delete or upload | Asks you first | Goes ahead |
| Pay, enter a password or code, grant access | Hands the step to you | Hands the step to you |

You can also set a site to **Allow**, **Ask** or **Block** in Settings → Permissions.

> [!NOTE]
> The agent may not notice every step that needs you, and no protection against prompt injection is perfect. Use sites you trust, watch the agent, and press **Stop** at any time to take over.

## Models

### Quanti AI preset

Settings → Providers includes a **Quanti AI** preset: an OpenAI-compatible provider pointed at Quantrinity's endpoint.

| Setting | Value |
| --- | --- |
| Provider | Quanti AI (OpenAI-compatible) |
| Base URL | `https://ai.quantrinity.in/v1` |
| Models | Listed from `/v1/models`; press **Test models** after entering your key |

Quanti AI serves three model tiers:

| Tier | Model ID |
| --- | --- |
| Crust | `quant-crust` |
| Mantle | `quant-mantle` |
| Core | `quant-core` |

The tiers are not deployed yet (`tiersDeployed: false` in [REPO_MANIFEST.json](REPO_MANIFEST.json)). Until they are, **Test models** shows only what the endpoint actually returns.

### Other providers

| Kind | Providers |
| --- | --- |
| Cloud | Anthropic, OpenAI, Google Gemini, AWS Bedrock, OpenRouter, xAI Grok, DeepSeek, Mistral, and any OpenAI-compatible endpoint |
| Local | Ollama and LM Studio, and other servers (llama.cpp, vLLM and others) through the OpenAI-compatible provider |

- A model must support tool calling. **Test models** checks each model and marks the ones that cannot be used.
- Vision models can also take screenshots of the page and read attached images.
- Local models work best for simple, clear tasks; give them a context window of 16k tokens or more. Ollama needs `OLLAMA_ORIGINS` to allow the extension, and LM Studio needs CORS on.

## Privacy

Everything runs in your browser. API keys stay in the browser and are sent only to their own provider; pages are sent only to the model you choose. See [PRIVACY.md](PRIVACY.md).

## Build from source

1. **Prerequisites:** [Node.js](https://nodejs.org/) 24 LTS and [pnpm](https://pnpm.io/installation) 10 (`corepack` switches to the pinned 10.34.7).

2. **Clone and build:**

   ```bash
   git clone https://github.com/quantrinitylab/quant-browser.git
   cd quant-browser
   corepack enable # skip if pnpm 10 is already installed
   pnpm install
   pnpm build      # builds the extension into dist/
   ```

3. **Load it in Chrome or Edge:** open `chrome://extensions` (or `edge://extensions`), turn on `Developer mode`, click `Load unpacked` and choose the `dist` folder.

4. **Use it:** click the QuantBrowser Agent icon in the toolbar, or press `Alt+Shift+N`, to open the side panel. The welcome page helps you connect a provider; you can also do it later in Settings → Providers.

## Development

```bash
pnpm dev               # development mode, reloads on changes; load dist/ in Chrome
pnpm zip               # release build as a zip in dist-zip/
pnpm type-check        # check types
pnpm lint              # check code style and import rules
pnpm test              # unit tests
pnpm install-chrome    # install Chrome for Testing for the browser tests
pnpm autorun scenarios # browser tests on local test pages, headless
```

The agent sits on a deterministic browser control layer that talks to pages only through Chrome's `chrome.debugger` API and uses Puppeteer to track frames. [AGENTS.md](AGENTS.md) describes the design rules and repository layout. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to contribute.

CI runs the upstream checks (`.github/workflows/ci.yml`) plus `.github/workflows/quant-ci.yml`, which checks that `LICENSE`, `NOTICES.txt` and `REPO_MANIFEST.json` keep the upstream attribution.

## Security

Do not report vulnerabilities in public issues or pull requests. See [SECURITY.md](SECURITY.md). Vulnerabilities in unmodified upstream code can also be reported to the Nanobrowser project through a [GitHub Security Advisory](https://github.com/nanobrowser/nanobrowser/security/advisories/new).

## Attribution

QuantBrowser Agent is a modified version of **Nanobrowser** by the Nanobrowser authors, <https://github.com/nanobrowser/nanobrowser>, licensed under the Apache License 2.0. Quantrinity's changes are listed in [NOTICES.txt](NOTICES.txt), as Apache-2.0 section 4(b) requires. Nanobrowser itself builds on [Puppeteer](https://github.com/puppeteer/puppeteer), the [Vercel AI SDK](https://github.com/vercel/ai), [WXT](https://wxt.dev) and [Browser Use](https://github.com/browser-use/browser-use).

"Nanobrowser" is used here only to identify the upstream project. QuantBrowser Agent is not affiliated with or endorsed by the Nanobrowser authors.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICES.txt](NOTICES.txt).

Copyright 2026 Quantrinity. Portions copyright the Nanobrowser authors.
