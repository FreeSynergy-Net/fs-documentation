---
type: Repo
title: "fs-connection-mcp"
description: "The MCP bridge: an adapter that serves the declared module commands over MCP on stdio through the starter's McpEntry; off by default."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-connection-mcp
tags: [mcp, connection, bridge, ai]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-connection-mcp/blob/027ee81f/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-connection-mcp/blob/027ee81f/CHECKLIST.md
---

# fs-connection-mcp

## What it is

The MCP bridge for module commands. It is an adapter that implements the `McpEntry` of the starter ([fs-kernel-starter](fs-kernel-starter.md)), so `fs-starter mcp --as <actor>` serves the Model Context Protocol over stdio. The tools are the declared commands of the installed modules. Every call goes through the shared door, the same road a gesture takes; the door checks rights, rules, human-only commands and the kind ceiling `ai_access` ([decision](../decisions/ai-access-on-object.md)) again. The bridge adds no rights and is never trusted by the door.

The protocol comes from the official Rust SDK `rmcp`, unchanged. The design is the cut `CUT-mcp-bridge` (in the FreeSynergy planning notes, `ideas/CUT-mcp-bridge.md`; internal, not linked).

## Off by default

It answers only while the human-only setting `fs.mcp.enabled` is on. The vault and every kind marked no-AI are never reachable.

## State

New repo; the first commit is 027ee81 on `main` (README and CHECKLIST only). No code, no release.

## Blocker

`--as <actor>` is self-declared. Before writes or reads of personal data are allowed, AI sessions must run under their own OS user, otherwise one running as the person's own user could open its own link to the door. Until then the bridge is attribution and a well-behaved path, not a wall.

## Open items

The list is `CHECKLIST.md` in the repo.
