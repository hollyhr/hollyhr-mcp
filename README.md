# HollyHR MCP

The official hosted Model Context Protocol server for HollyHR.

[![Validate discovery metadata](https://github.com/hollyhr/hollyhr-mcp/actions/workflows/check.yml/badge.svg)](https://github.com/hollyhr/hollyhr-mcp/actions/workflows/check.yml)

HollyHR is HR software for UK small businesses and charities. This connector
lets people use it from the AI app they already work in. Every HollyHR plan
includes it, for reading and for changes. The connector is in Public Preview;
HollyHR's REST API v1 is stable.

## Connect

Use this remote MCP URL in any client that supports Streamable HTTP and OAuth:

```text
https://app.hollyhr.com/api/mcp
```

Your client opens HollyHR in a browser, where you sign in with your own account
and approve the access it asks for. Anyone in the workspace can connect, unless
a System Admin has narrowed who can. There are no API keys to paste into the MCP
client.

### Cursor and Grok Bot

The plugin isn't in the Cursor Marketplace yet. Until it is, clone this
repository inside `~/.cursor/plugins/local/hollyhr`, reload Cursor and confirm
that the HollyHR MCP server appears in **Customize**. On first use, choose
**Authenticate**, sign in to HollyHR in the browser window and approve access to
the intended organisation. The plugin contains no executable
runtime, API key or stored HollyHR credential: it points the client to the
first-party hosted endpoint below and identifies a public, PKCE-only OAuth
client. The client ID is public metadata, not a credential; no client secret
exists. OAuth consent and normal HollyHR permissions remain authoritative.

- [MCP setup guide](https://developers.hollyhr.com/mcp)
- [Developer home](https://www.hollyhr.com/developers)
- [Developer documentation](https://developers.hollyhr.com)
- [REST API reference](https://developers.hollyhr.com/reference)
- [Status](https://status.hollyhr.com)
- [HollyHR](https://www.hollyhr.com)

Runnable API, webhook and MCP examples live in
[`hollyhr-api-examples`](https://github.com/hollyhr/hollyhr-api-examples). The
generated TypeScript client and versioned OpenAPI contract live in
[`hollyhr-api-client`](https://github.com/hollyhr/hollyhr-api-client). You can
also explore the API through HollyHR's
[public Postman workspace](https://www.postman.com/hollyhr/workspace/hollyhr-public-api~73d93b69-5cda-44a4-b491-db7062f974bd/overview).

## What you can do

What each person can see and change follows their HollyHR role, what they approve
when connecting and the workspace's AI-app settings.

- **Employees** can check and book time off, report sickness, search the
  policies assigned to them and complete onboarding tasks.
- **Managers** can also decide the time-off requests waiting for them, and see
  who's away.
- **HR Admins and System Admins** can find people and their employment history,
  check compliance deadlines and run reports. System Admins can also add people
  and update work records.

Hiring, timesheets, expense claims and performance reviews are done in HollyHR
itself.

The [server card](https://app.hollyhr.com/.well-known/mcp/server-card.json) lists
every tool.

## Write safety

MCP does not turn an AI assistant into an unrestricted administrator.

Every change keeps HollyHR's normal organisation, scope and permission checks:

1. Each change has its own named tool. The server validates the request and
   freezes the exact details without changing any HR data.
2. The client shows those details to the person for approval.
3. HollyHR saves only that approved change, and records it in the workspace's
   activity.

HollyHR can remove write tools and advertised write scopes through an emergency
switch without disabling read access.

## Data boundaries

- The authenticated principal selects one organisation. Callers cannot provide
  an organisation identifier to cross tenant boundaries.
- Tools return positive, allowlisted projections rather than raw database rows.
- High-sensitivity compensation, banking, tax, government identifier, medical
  detail and document-file data are not part of the standard MCP projection.
- Request limits and HR-row ceilings apply in addition to product permissions.

See the [MCP security model](https://developers.hollyhr.com/mcp-protocol#governed-write-safety)
for the current contract.

## Discovery

HollyHR is published under the verified first-party namespace
`io.github.hollyhr/hollyhr` in the
[official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=hollyhr).
The canonical machine-readable metadata is checked in as [`server.json`](./server.json).

The Cursor package is described by
[`/.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json) and
[`/mcp.json`](./mcp.json). Cursor and Grok Bot use the same first-party hosted
endpoint, OAuth grant and tool catalogue; the package does not proxy or copy HR
data.

Glama also auto-ingests the official Registry record as a
[hosted HollyHR connector](https://glama.ai/mcp/connectors/io.github.hollyhr/hollyhr).
That external profile is a discovery route; its current verification and test
state are controlled by Glama and should be read on the profile itself.

## Maintenance and contributions

The HollyHR maintainers look after this repository. See
[MAINTENANCE.md](./MAINTENANCE.md) for the review and versioning policy and
[CONTRIBUTING.md](./CONTRIBUTING.md) before proposing a documentation or
discovery-metadata change.

## Support and security

- Product and integration help: [HollyHR contact](https://www.hollyhr.com/contact)
- Security disclosures: [SECURITY.md](./SECURITY.md)
- Terms: [HollyHR terms of service](https://www.hollyhr.com/terms)
- Privacy: [HollyHR privacy policy](https://www.hollyhr.com/privacy)

This repository contains public discovery documentation and examples. The
hosted HollyHR service remains the implementation and source of product truth.
See the [HollyHR GitHub organisation](https://github.com/hollyhr) for the other
maintained public projects.
