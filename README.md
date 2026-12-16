# Lumitra Studio Agent Plugin

An [Agent Plugin](https://agent-plugins.org/) (v1.0.0) that gives any compatible AI agent client access to [Lumitra Studio](https://studio.lumitra.co): brand-consistent image generation, character minting (seven-view identity sheets: front, both sides, back), brand reference libraries, character replacement in images and footage (routed by mode, analyzed before any spend, and honest about what the still-swap route cannot preserve), authoring workflows through the command model, carousels and reels for Lumitra Social, and running published recipes (a workflow plus automatic follow-up like character creation).

It ships three components, discovered at the fixed locations the spec defines:

| Component | Path | What it does |
|---|---|---|
| Skill `lumitra-studio` | `skills/lumitra-studio/SKILL.md` | Teaches the agent the Studio concepts, the API contract, the minting and video recipes, how to read prices and spend, and when to use each tool. Includes `scripts/batch-generate.sh`. |
| Skill `video-motion-analysis` | `skills/video-motion-analysis/SKILL.md` | Reads the real motion of reference footage and verifies a generated clip against it, so a swap lands with the right framing and movement rather than by eye. |
| Model Context Protocol (MCP) server `lumitra-studio` | `mcp.json`, `.mcp.json` | Runs `@marlinjai/studio-mcp` over stdio and exposes the `studio_*` tools listed below (projects, generation, jobs, characters, brands, workflow authoring and runs, judge decisions, published recipes, carousels and reels, saved prompts, project and asset management, spend and usage). |

## Pricing

The plugin is free. Generations are metered on the organization your Studio API key belongs to, at Studio's price for each model, which depends on the model, its settings and the organization's plan. Read current prices live rather than from a document: `studio_workflow_describe` with `includeModels: true` lists what one generation on each model costs your organization at its default settings, a run that reaches the confirmation threshold returns its estimate before anything is spent, and every job reports its exact `costUsd`, what it cost your organization.

A new organization pays from prepaid credits: it can receive a 15 USD welcome credit (decided when an owner of the organization first opens Studio in a browser, never by an API key; given once per person, while the month's welcome credits last) and pays Studio's price for each generation, within a daily limit it sets itself. An organization from before prepaid credits keeps its monthly cap. The skill explains both, and `studio_get_usage` shows which applies. Nothing in the plugin spends money until a tool or script is actually invoked.

## Prerequisites

- A Lumitra Studio account and an API key. Keys are self-serve and tenant-scoped, issued by [auth-brain](https://auth.lumitra.co) (Studio's identity provider), not by Studio itself: sign in at auth.lumitra.co, open your organization, and create a key under API Keys. Your company also needs Studio enabled: on the apps page at auth.lumitra.co, an owner or admin of the company chooses **Request access** on the Lumitra Studio card, and you get an email once it is enabled. A key works before that, but Studio refuses its calls until the company is enabled.
- Node.js 22 or later (the MCP server is started with `npx -y @marlinjai/studio-mcp`).
- For the batch script only: `bash`, `curl`, `jq`.

Export the key in the environment that launches your agent client:

```bash
export LUMITRA_STUDIO_API_KEY="..."                        # required
export LUMITRA_STUDIO_BASE_URL="https://studio.lumitra.co"  # optional, default
```

`mcp.json` forwards these as `${LUMITRA_STUDIO_API_KEY}` and `${LUMITRA_STUDIO_BASE_URL}`. The Agent Plugins spec only guarantees expansion of `${PLUGIN_ROOT}` and `${PLUGIN_DATA}`, so some clients pass other `${...}` references through verbatim; `studio-mcp` treats an unexpanded value as unset and reads the variable from its process environment instead, which is why exporting it before launching the client always works.

## Install

### Claude Code

This repository is a plugin marketplace of one. Two commands:

```
/plugin marketplace add marlinjai/lumitra-studio-plugin
/plugin install lumitra-studio@lumitra
```

That installs the MCP server (started with `npx -y @marlinjai/studio-mcp`) and both skills. Export
`LUMITRA_STUDIO_API_KEY` before launching Claude Code, or add it to the server entry yourself.

If you would rather add only the tools, without the skills:

```bash
claude mcp add lumitra-studio -e LUMITRA_STUDIO_API_KEY="$LUMITRA_STUDIO_API_KEY" -- npx -y @marlinjai/studio-mcp
```

### Cursor

Add the MCP server to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "lumitra-studio": {
      "command": "npx",
      "args": ["-y", "@marlinjai/studio-mcp"],
      "env": { "LUMITRA_STUDIO_API_KEY": "${env:LUMITRA_STUDIO_API_KEY}" }
    }
  }
}
```

and copy `skills/lumitra-studio` (and, if you work with video, `skills/video-motion-analysis`) to
where Cursor looks for Agent Skills.

### Any other Agent Plugins client

Clone this repository and follow the client's "add plugin from directory" flow, pointing it at the
repository root, which is the plugin root: `plugin.json` and `mcp.json` are the
[agent-plugins.org](https://agent-plugins.org/) 1.0.0 manifests, and `.claude-plugin/` plus
`.mcp.json` are the Claude Code equivalents of the same thing. If the client supports Agent Skills
and MCP but not the plugin container, use the skill directories and the server entry separately;
both are plain spec-conformant files.

## Streamable HTTP instead of stdio

The shipped `mcp.json` uses stdio, which every client supports and which needs no running process. If you prefer a network endpoint (shared server, remote sandbox), start it yourself:

```bash
LUMITRA_STUDIO_API_KEY=... npx -y @marlinjai/studio-mcp --http --port 3939
```

and replace the server entry with the spec's Streamable HTTP form:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "lumitra-studio": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:3939/mcp"
    }
  }
}
```

Tool names and behaviour are identical in both transports.

## Tools exposed by the MCP server

`studio_list_projects`, `studio_generate_image`, `studio_generate_3d`, `studio_rig_3d`, `studio_find_animations`, `studio_get_job`, `studio_list_characters`, `studio_get_character`, `studio_prompt_enhance`, `studio_create_character`, `studio_mint_character`, `studio_create_brand`, `studio_upload_brand_reference`, `studio_run_workflow`, `studio_get_run`, `studio_decide_judge`, `studio_get_run_output`, `studio_replace_character_in_video`, `studio_get_spend`, `studio_list_published`, `studio_describe_published`, `studio_run_published`, `studio_get_usage`, `studio_workflow_describe`, `studio_workflow_get`, `studio_workflow_create`, `studio_workflow_apply`, `studio_workflow_validate`, `studio_workflow_screenshot`, `studio_create_project`, `studio_rename_project`, `studio_delete_project`, `studio_delete_asset`, `studio_list_workflows`, `studio_move_workflow`, `studio_list_campaigns`, `studio_delete_campaign`, `studio_list_assets`, `studio_brand_kit_get`, `studio_composition_describe`, `studio_composition_list`, `studio_composition_create`, `studio_composition_get`, `studio_composition_apply`, `studio_composition_render`, `studio_social_list_projects`, `studio_composition_send_to_social`, `studio_prompts_list`, `studio_prompts_save`, `studio_prompts_delete`.

The skill explains when to reach for which one.

## Where this comes from

This repository is the published mirror of the plugin, this README included. It is generated from
the Lumitra Studio source repository, which is private, and is synced from it after every change,
so the two cannot drift. The Studio itself (the API these tools call) is a hosted service at
[studio.lumitra.co](https://studio.lumitra.co); nothing in this repository runs it.

Issues and questions about the plugin are welcome here.

## Links

- Studio: https://studio.lumitra.co
- Terms and acceptable use (a draft, pending legal review): https://studio.lumitra.co/terms. Minting a character requires the person the agent acts for to confirm the likeness acknowledgement there; the skill tells the agent to ask.
- Agent Plugins spec: https://agent-plugins.org/specification
- Agent Skills spec: https://agentskills.io/specification
- MCP server package: [`@marlinjai/studio-mcp`](https://www.npmjs.com/package/@marlinjai/studio-mcp) (source lives in the private Lumitra Studio repository, not this mirror)
