# Graftcode content plan

Four long videos, two articles and two Shorts. Two videos are Graftcode tutorials (named after the product); two are general topics for discovery, with Graftcode inside the video.

## Long videos

| # | Title | Type | What it covers |
|---|---|---|---|
| 1 | Graftcode Tutorial: Switch Between Monolith and Microservices Without Rewriting Code | Graftcode tutorial (replaces the 2-minute switch videos) | One real app run as a monolith, then split into services through config. Shows what code changes and what doesn't, then measures the speed difference. |
| 2 | Graftcode Tutorial: Connect React to a Python Backend (No REST API) | Graftcode tutorial (replaces "Connect frontend to backend" and "Expose backend") | From scratch: Python class, Gateway, Vision, install the Graft, call it from React, then connect Claude. Also works as a starter guide for Graft Hacks participants. |
| 3 | MCP Security: What Your AI Agent Should Never Be Allowed to Do | General, for discovery | Which tools to expose to an AI agent, read vs write, and what to keep away from it. Graftcode's MCP endpoint is the demo. |
| 4 | gRPC vs REST vs Direct Calls: Which Is Fastest? | General, for discovery | The same function called three ways and timed. Graftcode is the "direct call" option. |

## Articles

| # | Title | Pairs with | Notes |
|---|---|---|---|
| 1 | Monolith vs Microservices: What the Switch Actually Cost in One App | Video 1 | Code, full numbers and how they were measured. Reddit: r/softwarearchitecture. |
| 2 | How to Give an AI Agent Access to Your Backend Without Giving It Everything | Video 3 (works on its own) | The AI article. Connect Claude to a Python backend through Graftcode's MCP endpoint; choose which methods it can call; keep read and write apart; confirm before data changes; end with a copyable checklist. |

## Shorts

| # | Idea | Source |
|---|---|---|
| 1 | Same function, three ways: a race. Split-screen stopwatch: in-memory vs gRPC vs REST, slowest finishes last. Works without sound. | Real timings from video 4 |
| 2 | "I let Claude call my backend. Here's what it tried to do." Agent picks tools; one write action gets blocked. | Video 3, promotes article 2 |

## Rules for every piece

- Show the result in the first 15 seconds.
- One real app, not toy examples.
- Code linked in the description.
- Say when not to use Graftcode.
- On Reddit, lead with the numbers and say openly that we work with Graftcode.

## Status

- Numbers for video 1, article 1 and Short 1 are not measured yet. These are tests to run, not results.
- The config switch and the MCP permissions demo still need checking on the current Gateway.
