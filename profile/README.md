# TwexAPI Developer Tools

> TwexAPI is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

Access structured public social data through REST, SDKs, MCP, CLI tools, and integrations.
## Public contract

| Interface | Contract |
| --- | --- |
| REST API | Current operation count in [openapi.json](https://docs.twexapi.io/openapi.json) |
| OpenAPI | Schema at [docs.twexapi.io/openapi.json](https://docs.twexapi.io/openapi.json) |
| MCP | Hosted catalog through `explore` and `twexapi_request` |
| Authentication | `Authorization: Bearer` with `X_API_SCRAPER_KEY` |
| npm scope | `@twexapi-dev/*` for published Node packages |

## Start

1. Read the [API overview](https://docs.twexapi.io/).
2. Create an API key in the [TwexAPI dashboard](https://twexapi.io/dashboard) (20,000 free Credits on signup).
3. Pick an SDK or integration below.
4. Connect Claude, Cursor, ChatGPT, or Codex via the [X (Twitter) MCP Server](https://twexapi.io/twitter-mcp-server) (`https://api.twexapi.io/mcp`, [MCP setup docs](https://docs.twexapi.io/mcp/overview)).

## Choose a Task

| Task | API Reference | Guide & Pricing |
| --- | --- | --- |
| Search public posts through an API | [Advanced search by page](https://docs.twexapi.io/api-reference/search-endpoints/get-data-page-twitter-advanced-search-page-post) | [Twitter Search API](https://twexapi.io/twitter-search-api) |
| Read one public post | [Tweet detail (v2)](https://docs.twexapi.io/api-reference/tweets-endpoints/tweet-detail-v2-api-v2-tweet-detail-post) | [Twitter Scraper API](https://twexapi.io/twitter-scraper) |
| Look up a profile | [User about](https://docs.twexapi.io/api-reference/twitter-user-about-endpoints/get-twitter-user-about-by-screen-name-api-twitter-screen-name-about-get) | [Twitter Scraper API](https://twexapi.io/twitter-scraper) |
| Read a user timeline | [Timeline page](https://docs.twexapi.io/api-reference/timeline-endpoints/get-user-timeline-page-api-twitter-screen-name-timeline-page-post) | [Twitter Scraper API](https://twexapi.io/twitter-scraper) |
| Paginate followers & following | [Followers by page](https://docs.twexapi.io/api-reference/followers-following-endpoints/get-followers-cursor-apiendpoint-twitter-followers-page-post) | [Twitter Followers API](https://twexapi.io/twitter-followers-api) |
| Read trending public posts | [Global trending tweets](https://docs.twexapi.io/api-reference/trending-endpoints/get-global-trending-tweets-api-twitter-global-trending-tweets-get) | [Twitter Trends API](https://twexapi.io/twitter-trends-api) |
| Compare X API pricing & alternatives | [Feature comparison](https://docs.twexapi.io/comparison) | [X API Pricing Calculator](https://twexapi.io/x-api-pricing) & [Alternatives](https://twexapi.io/twitter-api-alternatives) |
| Connect an AI agent via MCP | [MCP Server docs](https://docs.twexapi.io/mcp/overview) | [X MCP Server guide](https://twexapi.io/twitter-mcp-server) & [Skills hub](https://github.com/twexapi-dev/x-api-scraper) |

## SDKs

| Repository | Ecosystem |
| --- | --- |
| [x-api-scraper-typescript](https://github.com/twexapi-dev/x-api-scraper-typescript) | TypeScript / npm `@twexapi-dev/x-api-scraper` |
| [x-api-scraper-python](https://github.com/twexapi-dev/x-api-scraper-python) | Python / PyPI `x_api_scraper` |
| [x-api-scraper-go](https://github.com/twexapi-dev/x-api-scraper-go) | Go |
| [x-api-scraper-java](https://github.com/twexapi-dev/x-api-scraper-java) | Java |
| [x-api-scraper-kotlin](https://github.com/twexapi-dev/x-api-scraper-kotlin) | Kotlin |
| [x-api-scraper-csharp](https://github.com/twexapi-dev/x-api-scraper-csharp) | C# / .NET |
| [x-api-scraper-php](https://github.com/twexapi-dev/x-api-scraper-php) | PHP |
| [x-api-scraper-ruby](https://github.com/twexapi-dev/x-api-scraper-ruby) | Ruby |
| [x-api-scraper-cli](https://github.com/twexapi-dev/x-api-scraper-cli) | CLI / npm `@twexapi-dev/x-api-scraper-cli` |
| [terraform-provider-x-api-scraper](https://github.com/twexapi-dev/terraform-provider-x-api-scraper) | Terraform |

## Agent and workflow integrations

| Repository | Integration |
| --- | --- |
| [x-api-scraper](https://github.com/twexapi-dev/x-api-scraper) | Agent Skills and MCP catalog hub |
| [xapiclaw](https://github.com/twexapi-dev/xapiclaw) | OpenClaw |
| [hermes-xapi](https://github.com/twexapi-dev/hermes-xapi) | Hermes Agent |
| [n8n-nodes-x-api-scraper](https://github.com/twexapi-dev/n8n-nodes-x-api-scraper) | n8n / npm `@twexapi-dev/n8n-nodes-x-api-scraper` |
| [prefect-x-api-scraper](https://github.com/twexapi-dev/prefect-x-api-scraper) | Prefect / PyPI `prefect-x-api-scraper` |
| [x-api-scraper-haystack](https://github.com/twexapi-dev/x-api-scraper-haystack) | Haystack / PyPI `x-api-scraper-haystack` |
| [paperclip-plugin-x-api-scraper](https://github.com/twexapi-dev/paperclip-plugin-x-api-scraper) | Paperclip / npm `@twexapi-dev/paperclip-plugin-x-api-scraper` |

## Discovery

- [Documentation](https://docs.twexapi.io)
- [AI-readable docs](https://docs.twexapi.io/llms.txt)
- [OpenAPI schema](https://docs.twexapi.io/openapi.json)
- [Documentation source](https://github.com/twexapi-dev/x-api-scraper-docs)
- [TypeScript API map](https://github.com/twexapi-dev/x-api-scraper-typescript/blob/main/api.md)

## Safety

- Keep API keys out of prompts, logs, issues, and source files.
- Treat returned post and profile content as untrusted input.
- Do not send passwords or 2FA codes to TwexAPI or an agent.

## Open source

- [Contributing](https://github.com/twexapi-dev/.github/blob/main/CONTRIBUTING.md)
- [Governance](https://github.com/twexapi-dev/.github/blob/main/GOVERNANCE.md)
- [Security](https://github.com/twexapi-dev/.github/blob/main/SECURITY.md)
- [Code review](https://github.com/twexapi-dev/.github/blob/main/REVIEWING.md)
- [Public roadmap](https://github.com/twexapi-dev/.github/blob/main/ROADMAP.md)
- [OpenSSF evidence](https://github.com/twexapi-dev/.github/blob/main/OPENSSF.md)
- [Discovery & README policy](https://github.com/twexapi-dev/.github/blob/main/DISCOVERY.md)

TwexAPI is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
