# web-mcp

[![CI](https://github.com/rangertaha/web-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/web-mcp/actions/workflows/ci.yml)

An [MCP](https://modelcontextprotocol.io) server written in Go for fetching web pages.
It runs over stdio so Claude Desktop, Claude Code, Cursor and other MCP clients can call it.

This is an early version with one read-only toolset. Search is next (see TODO).
Tool names and config may still change.

* No credentials needed
* Response bodies are capped (1 MiB by default) so a large page doesn't fill the model's context
* `WEB_TOOLSETS` turns toolsets on or off and `WEB_READONLY` hides any tool that writes

## Requirements

* [Go](https://go.dev/doc/install) to build from source

## Installation

```sh
go install github.com/rangertaha/web-mcp/cmd/web@latest
```

Or build from source, the binary ends up in `./bin/web`

```sh
git clone https://github.com/rangertaha/web-mcp
cd web-mcp
make build
```

## Configuration

Everything is read from the environment. For local development, copy `.env.example`
to `.env` and the server loads it on startup. Variables already set in the shell win.

| Variable         | Required | Description |
| ---------------- | :------: | ----------- |
| `WEB_USER_AGENT` | no | User-Agent for outbound requests (default `web-mcp`) |
| `WEB_MAX_BYTES`  | no | Max bytes of a response body to return (default `1048576`) |
| `WEB_TOOLSETS`   | no | Comma-separated toolsets to enable, or `all` (default) |
| `WEB_READONLY`   | no | `true` to expose only read-only tools |

## Usage

Check outbound connectivity (fetches `https://example.com`)

```sh
web test
```

Run the MCP server over stdio (this is also what a bare `web` does)

```sh
web mcp
```

Add it to Claude Code

```sh
claude mcp add web -- web mcp
```

The repo also has a `.mcp.json` that runs the server with `go run`, so Claude Code
picks it up when opened in a checkout.

## Tools

| Toolset | Tools |
| ------- | ----- |
| `fetch` | `fetch_url` returns the body (truncated), status and content type of an http(s) URL |

There is one prompt, `summarize_url`, which fetches a page and summarizes it.

## TODO

* `search` toolset: web search through a provider API (Brave, Tavily or SerpAPI), needs a key
* `extract` toolset: HTML to text extraction and page metadata

## License

[MIT](LICENSE)
