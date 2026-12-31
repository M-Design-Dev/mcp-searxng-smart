# mcp-searxng-smart

**Simple Tools. Powerful Retrieval.**  
A SearXNG-powered web search and content extraction MCP server built for local LLMs.

[日本語版 README](README.ja.md)

## Overview

Local LLMs can be useful without a cloud AI service, but their training knowledge does not automatically reflect current events. Web search alone is not always enough: search engines may return incomplete snippets, irrelevant pages or temporary errors, and web pages often contain tables and other content that is difficult to interpret once flattened into plain text.

mcp-searxng-smart is designed around two tools: `search` and `fetch_page`. Rather than exposing a large collection of specialized tools to the model, it handles search fallback, content extraction and evidence metadata inside the MCP server. The goal is to make external information easier to use with smaller local models, without adding unnecessary complexity.

The server is designed for MCP hosts that can launch local stdio servers. It does not require a specific chat application or LLM.

## Features

- **General and news search** through your own SearXNG instance.
- **Automatic search fallback** when few or no results are returned.
- **Result filtering and deduplication** with upstream engine error reporting.
- **Structured HTML extraction** that retains headings, lists and table rows; supports section anchors in URLs.
- **Text-based PDF extraction** with coordinate-based reconstruction of table-like rows.
- **Evidence metadata** that distinguishes search snippets from extracted content and reports limited or truncated results.
- **Context-conscious output** designed for local LLMs.
- **Public-web fetch safeguards**, bounded downloads and configurable logging.
- **No required commercial search API subscription** when using SearXNG engines that do not require one.

No headless browser, OCR engine or additional LLM is required by this MCP server.

## How it works

```mermaid
flowchart TD
    A["MCP client / local LLM"] <-->|stdio| B["mcp-searxng-smart"]
    B --> C["search"]
    C --> D["Self-hosted SearXNG"]
    D --> E["Upstream search engines"]
    B --> F["fetch_page"]
    F --> G["URL / DNS checks and bounded download"]
    G --> H["Public HTML / text / PDF"]
    H --> I["Structured extraction and evidence metadata"]
    I --> B
```

The SearXNG instance is a separate service. This project does not install or bundle SearXNG, a model, or an MCP client. Search terms are sent to SearXNG and its configured search engines; page requests are made to the target public websites. Running the LLM locally does not make external web requests anonymous or offline.

## Requirements

- Python **3.11 or newer**.
- A running SearXNG instance with JSON search enabled.
- An MCP client that can launch local stdio servers.
- Network access from the MCP host to SearXNG and, for `fetch_page`, to the public web.

The server is a single Python script with dependencies listed in [requirements.txt](requirements.txt). The hardening tests used HTTPX 0.28.1 and httpcore 1.0.9. The other dependency requirements are intended for a clean install; dependency and platform combinations are not exhaustively tested.

## Installation

### 1. Prepare SearXNG

If you already run SearXNG, you can keep your existing installation and settings. Otherwise, follow the [official SearXNG installation guide](https://docs.searxng.org/admin/installation-searxng) for a self-hosted instance.

Enable JSON output in the SearXNG `settings.yml` (not an MCP server setting):

```yaml
search:
  formats:
    - html
    - json
```

For a dedicated private instance, see [settings.example.yml](settings.example.yml). It includes a Japanese-oriented engine profile: Yahoo for general search, Bing News and Brave News for news, and optional Bing and Brave general search. The profile is an example, not a requirement. Back up your existing settings and merge only what you need; `keep_only` excludes other engines, so review it before using it with an existing installation.

Replace the example secret key with a unique random value before using the configuration, or set `SEARXNG_SECRET` in the SearXNG service environment. For example, generate a key locally with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Do not publish your real settings, secret key, or API credentials. The example disables the SearXNG limiter for a private instance only. Bind a locally hosted service to loopback (for example, Docker port mapping `127.0.0.1:8888:8080` if the container listens on port 8080), or restrict access through your own firewall and authentication. Do not expose this example configuration to the public internet.

Restart SearXNG after changing its settings. Verify its API from the machine that will run the MCP server:

**macOS / Linux**

```bash
curl -fsS 'http://127.0.0.1:8888/search?q=Python&format=json&language=en'
```

**Windows (PowerShell)**

```powershell
Invoke-RestMethod 'http://127.0.0.1:8888/search?q=Python&format=json&language=en'
```

The response should contain a JSON `results` field. Change the address and port to match your installation. See the [SearXNG settings documentation](https://docs.searxng.org/admin/settings/settings.html) for more information.

### 2. Install the MCP server dependencies

Download or clone this repository and open a terminal in its root directory. Create a dedicated virtual environment rather than installing packages globally.

**macOS / Linux**

```bash
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
```

**Windows (PowerShell)**

```powershell
py -3.11 --version
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Use an installed Python 3.11 or newer interpreter (adjust `py -3.11` if using a later version). The script is run directly; no project package installation is necessary.

### 3. Configure the MCP client

Merge the appropriate entry below into your client's MCP configuration. Use absolute paths to the virtual environment's Python executable and `mcp-searxng.py`. Do not overwrite other MCP servers already configured.

Example for **macOS / Linux**:

```json
{
  "mcpServers": {
    "searxng-search": {
      "command": "/path/to/mcp-searxng-smart/.venv/bin/python",
      "args": ["/path/to/mcp-searxng-smart/mcp-searxng.py"],
      "env": {
        "SEARXNG_URL": "http://127.0.0.1:8888/search",
        "SEARXNG_LANGUAGE": "en",
        "MCP_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

Example for **Windows** (forward slashes avoid JSON backslash escaping):

```json
{
  "mcpServers": {
    "searxng-search": {
      "command": "C:/mcp/mcp-searxng-smart/.venv/Scripts/python.exe",
      "args": ["C:/mcp/mcp-searxng-smart/mcp-searxng.py"],
      "env": {
        "SEARXNG_URL": "http://127.0.0.1:8888/search",
        "SEARXNG_LANGUAGE": "en",
        "MCP_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

The address in `SEARXNG_URL` must be the full search endpoint, including `/search`, and must be reachable from the machine running the MCP process. [mcp.example.json](mcp.example.json) is also provided as a template.

For **LM Studio**, open the MCP configuration editor (Program > Install > Edit mcp.json), merge the entry and enable the server. See the [LM Studio MCP guide](https://lmstudio.ai/docs/app/mcp) for the current interface. The local MCP process is launched by its MCP host, not necessarily by the computer displaying the chat.

For other MCP clients, use the equivalent local stdio configuration; configuration formats and tool-call permissions may differ. Allow tool use only as appropriate.

### 4. Try it

- "Search for recent news about Python security updates. Verify important details against the original sources."
- "Find the official Python documentation for asyncio.to_thread() and summarize it."
- "Read https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread and explain how it works."
- "Read the text-based PDF at this public URL and summarize its table." (Supply your own PDF URL.)

A direct startup of the script may appear to wait silently after its startup message. This is normal for stdio MCP, which waits for protocol messages. Test it through an MCP-capable client, not by entering chat prompts in the terminal.

## Tools

### `search`

| Argument | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | string | Yes | — | Short, specific search keywords |
| `category` | string | No | `general` | `general` or `news` |
| `time_range` | string | No | `all` | `all`, `day`, `month`, or `year` |

Example tool arguments:

```json
{"query": "Python security release", "category": "news", "time_range": "month"}
```

The server retains SearXNG's result order, removes entries with invalid URL syntax, duplicate URLs or empty titles and snippets, and returns at most ten results. It does not guarantee semantic relevance or exact phrase matches; those depend on the upstream engines.

**Fallback policy:** at most one additional search is attempted. If a restricted time range produces fewer than three valid results, the time restriction is removed in the same category. Otherwise, if no results are returned, the alternate category is tried without a time restriction. Unique fallback results are appended rather than displacing the initial results. Upstream errors and fallback metadata are reported to the model.

### `fetch_page`

| Argument | Type | Required | Description |
|---|---|---|---|
| `target` | string | Yes | Public HTTP or HTTPS URL, optionally with an HTML fragment |

```json
{"target": "https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread"}
```

The tool downloads HTML, plain text or text-based PDFs and returns extracted text. HTML section anchors are prioritized when found; otherwise the tool falls back to ordinary page extraction. PDF extraction uses layout coordinates to reconstruct rows where possible.

### Evidence-aware responses

| Evidence type or status | Meaning |
|---|---|
| `SEARCH_SNIPPET` | Search engine summaries, not verified page text |
| `EXTRACTED_CONTENT` | Text retrieved and extracted from the URL, possibly incomplete |
| `RESULTS_AVAILABLE` / `NO_RESULTS` | Search result availability, not a claim about the existence of information |
| `CONTENT_AVAILABLE` / `LIMITED_CONTENT` / `EMPTY` | Amount of extracted text available |
| `ERROR` | The search or fetch failed |

Tool descriptions encourage the model to prefer primary sources, distinguish evidence from its own knowledge, cite returned URLs and avoid inventing missing information. This is guidance, not a guarantee of factual accuracy or protection against hallucinations and prompt injection.

## Configuration

| Environment variable | Default | Description |
|---|---|---|
| `SEARXNG_URL` | `http://127.0.0.1:8888/search` | Full search endpoint |
| `SEARXNG_LANGUAGE` | Unset | Search language (e.g. `en`, `ja`, `en-US`). If unset, uses the SearXNG instance's default settings. |
| `MCP_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, or `ERROR` |
| `MCP_LOG_FILE` | Unset | Optional persistent log file; its parent directory must exist |

Logs go to stderr so they do not interfere with stdout MCP protocol messages. File logging is opt-in. INFO reports operational details and counts; DEBUG includes tool arguments, full URLs, returned PDF text and detailed errors. Keep logs private, and do not commit them to GitHub.

The search language can be configured using the
`SEARXNG_LANGUAGE` environment variable without modifying
the Python source code.

The MCP configuration examples use `en` (English).
For Japanese searches, set it to `ja`.
If the variable is omitted or left empty, the search
language is determined by the SearXNG instance's settings.

The search language is independent of the LLM's response language.
Search results in one language can be used to generate answers
in another language.

Search engines (including commercial API engines, if desired) are configured on the SearXNG side according to its engine documentation. This MCP server does not manage search API keys or billing directly.

## Fetch safeguards and limits

| Item | Default |
|---|---|
| Allowed fetch destinations | Public HTTP(S), standard ports 80 / 443 only |
| Redirects | Up to 5, with revalidation at each hop |
| Network fetch deadline | 30 seconds, including DNS, redirects and download |
| HTML / plain text body | 5 MiB |
| PDF download | 20 MiB |
| PDF pages examined | Up to the first 5 |
| Returned extracted body | Up to approximately 6,000 characters, plus truncation marker and metadata |

`fetch_page` resolves and validates addresses before connecting to a validated IP, retaining the original host for HTTP and TLS verification. Local/private and special-use addresses, URLs containing credentials, and nonstandard ports are rejected. Redirects are checked separately. Downloads are streamed with size limits, and non-identity HTTP content encodings are refused. The fetch client does not use environment-configured proxies.

These safeguards do **not** apply to the separate operator-configured SearXNG search endpoint, which may intentionally be local. They reduce risk but do not constitute a full security sandbox. Use a trusted local MCP host, keep dependencies updated, and run with minimal privileges. Shared or untrusted deployments require additional network egress controls and parser isolation. The deadline and byte limits do not fully constrain parsing time or memory allocation (including internally compressed PDFs).

## Limitations and troubleshooting

| Symptom | What to check |
|---|---|
| MCP server cannot start | Check absolute paths, Python version and virtual environment dependencies. |
| Search returns HTTP 403 | Ensure JSON is enabled and the private SearXNG endpoint permits requests. |
| Search engine errors / CAPTCHA / 429 | Check SearXNG engine status; upstream restrictions may affect results. |
| No relevant results | Refine keywords, try general/news, and check engine availability. Zero results do not prove that information is absent. |
| Page fetch fails with 403, 429 or an unsupported encoding | The website may restrict automated access or decline identity encoding; use another accessible source. |
| Internal URL is blocked | This is intentional for `fetch_page`; use the configured SearXNG endpoint only through `search`. |
| HTML extraction is incomplete | JavaScript rendering, authenticated pages and paywalls are not supported. |
| PDF text is empty or distorted | Scanned PDFs need OCR or a vision model; complex tables and unusual fonts or private-use characters may be extracted incorrectly. |
| Returned content is truncated | Select a more specific HTML anchor or inspect the source separately. |
| LLM provides unsupported details | Verify the cited source directly; model output remains dependent on the model and its context. |

## Tested environment

The development tests used the following setup:

- **MCP host:** LM Studio
- **Local LLM:** Qwen3.5-9B
- **Chat client:** Localito Buddy v1.1, a desktop chat application for local LLMs that uses LM Studio’s MCP integration
- **Search backend:** Self-hosted SearXNG

Localito Buddy is not required. Other stdio-capable MCP hosts can use the same tools, but compatibility with every client, model and platform has not been verified.

The tested development scenarios focused on Japanese-language searches, recent news, historical results, technical documentation with anchors, and published text-based PDFs. Upstream engine availability changes over time and by network. No search service, paid or unpaid, is guaranteed to return a particular URL or result.

## License

[MIT License](LICENSE). Copyright (c) 2026 M-Design.

This license applies to the MCP server project. SearXNG and its upstream engines, Python dependencies, and retrieved third-party content are subject to their respective licenses and terms. The project is independent of SearXNG, LM Studio, and the upstream search engine providers.

### Branding and Artwork

The project logo, icons, and social preview artwork are
not covered by the MIT License.

Copyright (c) 2026 M-Design. All rights reserved.
