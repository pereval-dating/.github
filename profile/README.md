# Pereval

[Pereval](https://pereval.dating/en/) connects dating platforms. People discover profiles from other services, match and exchange messages without leaving the app they joined.

**[Try the sandbox](https://pereval.dating/en/docs/quickstart/)** · [API reference](https://pereval.dating/en/docs/reference/) · [AI Agent Integration Kit](https://pereval.dating/en/docs/agent-kit/) · [Run the examples](https://github.com/pereval-dating/pereval-examples) · [Request access](https://pereval.dating/en/apply/)

## Choose a server SDK

| Project | Install | Package |
| --- | --- | --- |
| [Go](https://github.com/pereval-dating/pereval-go) | `go get github.com/pereval-dating/pereval-go` | [pkg.go.dev](https://pkg.go.dev/github.com/pereval-dating/pereval-go) |
| [Node.js · JavaScript and TypeScript](https://github.com/pereval-dating/pereval-js) | `npm install pereval-dating` | [npm](https://www.npmjs.com/package/pereval-dating) |
| [Python · sync and async](https://github.com/pereval-dating/pereval-python) | `python -m pip install pereval-dating` | [PyPI](https://pypi.org/project/pereval-dating/) |
| [PHP](https://github.com/pereval-dating/pereval-php) | `composer require pereval-dating/pereval-php` | [Packagist](https://packagist.org/packages/pereval-dating/pereval-php) |
| [Symfony component](https://github.com/pereval-dating/pereval-symfony) | `composer require pereval-dating/pereval-symfony` | [Packagist](https://packagist.org/packages/pereval-dating/pereval-symfony) |
| [Symfony bundle](https://github.com/pereval-dating/pereval-bundle) | `composer require pereval-dating/pereval-bundle` | [Packagist](https://packagist.org/packages/pereval-dating/pereval-bundle) |

Use the component for explicit service wiring or the bundle for Symfony FrameworkBundle integration. Each SDK supports your own HTTP transport, middleware and logging.

## Build with a coding agent

- [Pereval integration skill](https://github.com/pereval-dating/pereval-examples/tree/main/skills/pereval-integration) guides a coding agent through a sandbox integration and checks for changes to the OpenAPI contract or the installed skill version.
- [Pereval MCP demo](https://github.com/pereval-dating/pereval-mcp) includes connection examples for Codex, Claude Code and Cursor. Run `dating_flow_demo` without an account to see a synthetic feed, match, message and partner event. [MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.pereval-dating%2Fpereval-mcp/versions/latest)

## From a first request to a conversation

Start with [signed webhook examples](https://github.com/pereval-dating/pereval-examples#receive-the-same-event-twice) that run locally without credentials. With sandbox access, verify your key from the server and try a profile, a mutual like and a message. Keep API keys out of browsers and mobile apps.

[English](https://pereval.dating/en/docs/) · [Deutsch](https://pereval.dating/de/docs/) · [Français](https://pereval.dating/fr/docs/) · [Русский](https://pereval.dating/ru/docs/)
