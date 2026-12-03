# dsh-web-search

[![npm](https://img.shields.io/npm/v/@yugasun/dsh-web-search.svg)](https://www.npmjs.com/package/@yugasun/dsh-web-search)

Multi-provider **web search** for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). It registers Baidu, Doubao, Tavily, Exa, Serper, and AnySearch backends into `ctx.web`. The model-facing `web_search` / `web_fetch` tools stay the official `@deepseek-ai/dsh-tool-web` schema.

Compatible with DeepSeek Harness **0.2.1-rc.5** and Node.js **24+**.

Provider requests use [SeekAgent](https://github.com/yugasun/SeekAgent) (`@seekagent/sdk`). Existing provider settings, API keys, and the DSH tool interfaces remain unchanged; no separate SeekAgent CLI installation is required.

[中文文档](README.zh.md)

> Installing a plugin runs third-party code in the harness process with your permissions. Review the source before you install.

## Install

From npm:

```sh
dsh plugin --profile web add @yugasun/dsh-web-search
```

From a clone of this monorepo (relative paths resolve against the **profile directory**, not your cwd — use `$PWD`. After a `link:` install the plugin resolves `@deepseek-ai/*` from the DSH profile / install, so repo `node_modules` is not required to boot):

```sh
dsh plugin --profile web add "$PWD/packages/dsh-web-search"
dsh plugin --profile desktop add "$PWD/packages/dsh-web-search"
```

Restart `dsh web`. Settings has a **Web search** page. Turn **Custom search** off to keep DSH built-in `web_search` (`deepseek-official`) and `web_fetch` (`http`). Turn it on to use Baidu / Doubao / Tavily / Exa / Serper / AnySearch. **Page content** is independent. Auto follows Tavily/Exa search, or pin Tavily, Exa, or DSH `http`.

![Web search settings](docs/settings.png)

From Git (subdirectory):

```sh
dsh plugin --profile web add github:yugasun/dsh-plugins#path:packages/dsh-web-search
```

Uninstall:

```sh
dsh plugin --profile web remove @yugasun/dsh-web-search
```

## Providers

| Id | Backend | Key | Notes |
| --- | --- | --- | --- |
| `baidu` | [Qianfan web search](https://cloud.baidu.com/doc/qianfan-api/s/Wmbq4z7e5) `POST /v2/ai_search/web_search` (default) or [intelligent search](https://cloud.baidu.com/doc/qianfan-api/s/Hmbu8m06u) `POST /v2/ai_search/chat/completions` | `BAIDU_API_KEY` or `QIANFAN_API_KEY` | Default **ordinary search** returns titles, links, and snippets (faster, no model). Switch to **AI search** in Settings for a model summary; that path is slower, and knowledge-style queries often have **no `references`** — the plugin then recovers `https?://` URLs from the summary when it can. |
| `doubao` | [Doubao Search Custom](https://docs.volcengine.com/docs/87772/2272953) `POST /search_api/web_search` (default) or [Global](https://docs.volcengine.com/docs/87772/2548026) `POST /search_api/global_search` | `DOUBAO_API_KEY` or `DOUBAO_SEARCH_API_KEY` | Create the key at the [Doubao Search console](https://console.volcengine.com/search-infinity/api-key). Custom is better for Chinese results; Global covers international pages. An old Ark endpoint in settings is remapped automatically. |
| `tavily` | [Tavily Search](https://docs.tavily.com) `POST /search` and [Extract](https://docs.tavily.com/documentation/api-reference/endpoint/extract) `POST /extract` | `TAVILY_API_KEY` | LLM-oriented snippets plus an optional answer. Available as a `web_fetch` backend. |
| `exa` | [Exa Search](https://docs.exa.ai) `POST /search` and [Contents](https://docs.exa.ai/reference/get-contents) `POST /contents` | `EXA_API_KEY` | Search returns **links only** (no answer). Default provider id is `exa`; change `exaProviderId` if the official `@deepseek-ai/dsh-web-search-exa` is also installed. Available as a `web_fetch` backend. |
| `serper` | [Serper](https://serper.dev) Google Search `POST /search` | `SERPER_API_KEY` | Organic titles, links, and snippets. An answer box or knowledge-graph description is returned as `content` when present. Optional `serperGl` / `serperHl` set country and language. Not a `web_fetch` backend. |
| `anysearch` | [AnySearch](https://anysearch.com/docs/api-endpoints/v1-search) `POST /v1/search` | `ANYSEARCH_API_KEY` (optional when selected explicitly) | Search returns up to 10 titles, links, and snippets. The `anysearchBaseURL` setting defaults to `https://api.anysearch.com`. |

Keys are read in this order: plugin configuration in the active profile, DSH credentials (`TAVILY_API_KEY` and friends), then the launch environment / `~/.dsh/.env`. DeepSeek Harness imports legacy `~/.dsh/settings.yaml` settings into the active profile once, then renames the file to `.imported`. Settings secrets are never echoed back to the client. **Clear** in Settings, or emptying the field, unsets that key from the active profile plugin configuration. A `export TAVILY_API_KEY=…` inside an agent bash tool does **not** reach the harness process.

## Selection

Installing the plugin can retarget official `web_search` at this package's facade id `dsh-web-search`. **Settings → Web search** has a **Custom search** switch:

- **Off**: `web_search` uses DSH built-in `deepseek-official`; `web_fetch` uses `http`
- **On** (default): pick the search backend below
  - **Auto** (default) picks the first backend with a key in order Baidu → Doubao → Tavily → Exa → Serper → AnySearch. If the request fails with a recoverable error, the next configured backend is tried and the harness log records which one was skipped.
  - **Explicit** uses only the selected backend. Pick **AnySearch** to search without setting up an API key.
- **Page content** (independent of search)
  - **Auto** (default): Tavily or Exa when that search backend is active; otherwise DSH built-in `http`
  - **Built-in HTTP** / **Tavily** / **Exa**: pin `web_fetch` regardless of which search backend is active
- Each backend card has **Test connection**, which runs a one-result `web_search` against that vendor. The AnySearch connection test also works without a key. The **Configured** status indicates that a key is present.

## Develop

```sh
pnpm --filter @yugasun/dsh-web-search test
pnpm --filter @yugasun/dsh-web-search build
```

## License

[MIT](LICENSE)
