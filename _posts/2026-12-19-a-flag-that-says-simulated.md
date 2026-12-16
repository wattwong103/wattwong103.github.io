---
layout: post
title: A solver, an assistant, and a flag that says simulated
date: 2026-12-19
description: An MCP server for Ansys Rocky — 48 tools, two backends, and why every response says whether its numbers came from the solver.
tags: coding open-source
categories: research-notes
featured: false
tabs: true
---

An assistant that can drive a solver can also hand you numbers no solver computed. This server is built around that.

The Model Context Protocol (MCP) is how an AI assistant gets tools: a server describes what it can do, and the assistant calls it. By the repository’s count, Ansys ships MCP servers for Fluent, Mechanical, MAPDL, AEDT, CFX, and Lumerical — but not for Rocky, its discrete element method (DEM) solver. DEM is how granular material gets simulated: bulk solids, powders and, if you work on railways, ballast.

Rocky does have a Python client, [`ansys-rocky-core`](https://pypi.org/project/ansys-rocky-core/). But a client is an API, not a tool an assistant can pick up. Without a server, someone writes the PyRocky boilerplate by hand every time. So I wrote [ansys-rocky-mcp]({{ '/projects/ansys-rocky-mcp/' | relative_url }}). It is an independent project under MIT, built on [`ansys-common-mcp`](https://common-mcp.docs.pyansys.com/) so it follows the same pattern as the PyAnsys servers.

## What it can do

There are 48 tools. They open and save projects, import walls, and define conveyors, particles, materials, inlets, outlets, the domain, and solver settings — since November also SPH fluid boundaries, particle breakage, and wall wear. They apply motion, start, stop, or extend a run, and wait for it. Then they read curves, grid-function statistics, and selections. One more tool runs arbitrary Python in a persistent session, for everything the others do not cover.

## The part I care about

There are two backends. `pyrocky` drives a real, licensed Rocky. `mock` is an in-memory stand-in. It tracks the whole study setup and returns time series that are physically consistent and completely made up. The mock is useful: you can try the server, write a workflow, and test a client with no licence at all.

It is also dangerous, for the same reason. An assistant that quietly falls back to the mock produces a clean mass-flow curve that no solver ever computed. It looks like a result. It will be pasted into a slide as a result.

So three rules:

1. **Every response carries `backend` and `simulated` fields.** Whatever the assistant sees, it also sees where the numbers came from.
2. **The server tells the assistant to say so.** If `simulated` is true, the instructions require it to tell the user that the numbers did not come from Ansys Rocky.
3. **The default never substitutes.** `auto` uses the real Rocky when it is installed. When it is not, it fails with an error that says what to install. It never switches to mock numbers on its own.

Same rule as Pseudo-PFLOW and BKK/FLOW: no unpublished fit, no depth map drawn on noise. A tool that hands an assistant numbers has to say where they came from.

## Connecting a client

The server speaks standard MCP over stdio, so any MCP client can use it. These are the repository's own setup snippets, with the install path made generic. They start on the `mock` backend, so you can try them with no licence. Switch to `auto` once Rocky is installed.

{% tabs client %}

{% tab client claude-desktop %}

In `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ansys-rocky": {
      "command": "C:\\path\\to\\ansys-rocky-mcp\\.venv\\Scripts\\python.exe",
      "args": ["-m", "ansys_rocky_mcp", "--backend", "mock"]
    }
  }
}
```

{% endtab %}

{% tab client claude-code %}

```bash
claude mcp add --scope user ansys-rocky "C:\path\to\ansys-rocky-mcp\.venv\Scripts\python.exe" -m ansys_rocky_mcp --backend mock
```

{% endtab %}

{% tab client codex %}

In `~/.codex/config.toml`:

```toml
[mcp_servers.ansys-rocky]
command = "C:\\path\\to\\ansys-rocky-mcp\\.venv\\Scripts\\python.exe"
args = ["-m", "ansys_rocky_mcp", "--backend", "mock"]
startup_timeout_sec = 90
```

{% endtab %}

{% tab client minimax %}

```json
{
  "mcpServers": {
    "ansys-rocky": {
      "type": "stdio",
      "command": "C:\\path\\to\\ansys-rocky-mcp\\.venv\\Scripts\\python.exe",
      "args": ["-m", "ansys_rocky_mcp", "--backend", "mock"]
    }
  }
}
```

{% endtab %}

{% endtabs %}

## Status

The README reports the full workflow verified end to end over a real MCP stdio connection, with 69 automated tests; one needs a local Rocky install and is skipped without it. It runs over stdio or HTTP and needs Python 3.12 or newer. The real backend needs Rocky 2024 R2 or newer. Setup for Claude, Codex, Cursor, MiniMax, and Kimi is in the [repository](https://github.com/wattwong103/ansys-rocky-mcp).
