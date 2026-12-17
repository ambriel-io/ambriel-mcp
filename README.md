# Ambriel Compliance MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for the
Ambriel Compliance Intelligence Platform. It exposes Ambriel's AML, KYB, KYC,
fraud, and identity verification capabilities to MCP-compatible clients.

## Endpoint

| | |
| --- | --- |
| Transport | Streamable HTTP |
| URL | `https://mcp.ambriel.io/compliance` |
| Auth | OAuth 2.1 (PKCE, dynamic client registration) |
| Scope | `mcp:use` |

Protected resource metadata:
`https://mcp.ambriel.io/.well-known/oauth-protected-resource/compliance`

Authorization server metadata:
`https://mcp.ambriel.io/.well-known/oauth-authorization-server`

Clients that support MCP OAuth handle discovery automatically. On an
unauthenticated request the endpoint returns `401` with a `WWW-Authenticate`
header pointing at the protected resource metadata. After authorizing, the
user chooses the Ambriel organization the token belongs to.

For clients that only support a static header, a direct Ambriel API key can be
sent as `Authorization: Bearer <api-key>`.

## Tools

- **Company lookup & search**: resolve and search companies across supported registries
- **Company assessment**: run comprehensive compliance and risk assessments
- **AML screening**: screen entities against AML datasets and sanctions
- **Fraud check**: evaluate fraud signals
- **Email, phone, IP, BIN lookup**: enrich and verify identifiers
- **Assessment report**: retrieve a generated assessment report
- **Organization usage**: inspect platform consumption and limits

## Official MCP Registry

This repository publishes `io.ambriel/compliance` to the
[official MCP Registry](https://registry.modelcontextprotocol.io/).

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.ambriel/compliance"
```

## Publishing

`server.json` at the repository root is the registry source of truth. Make a
metadata change and bump `version`, then push to `main`. The
`.github/workflows/publish-mcp.yml` workflow authenticates with DNS-based domain
verification for `ambriel.io` and publishes to the registry automatically. Changes to `server.json` can
also be triggered manually from the Actions tab.

To validate locally:

```bash
mcp-publisher validate server.json
```

## Links

- Website: https://ambriel.io
- Documentation: https://docs.ambriel.io
- API: https://api.ambriel.io
