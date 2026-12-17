# Protoface Agent Skills

Official **Agent Skills** and **MCP plugin bundle** for generating AI video, images, audio, speech, music, and 3D assets with the [Protoface API](https://protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills) — compatible with **Claude Code, Codex, Cursor, Gemini CLI, OpenClaw / ClawHub, Kiro, Windsurf, Copilot CLI**, and any [Agent Skills](https://agentskills.io) client.

## About Protoface

Protoface provides low-cost APIs for frontier LLMs, generative media, and realtime avatars. Power coding agents, generate video, images, audio, and 3D assets, or add a live avatar to your voice agent—all with one API key. Pay as you go, with no required subscription.

For text generation and coding agents, start with [LLM Quickstart](https://docs.protoface.com/guides/llm-inference).

This bundle connects your agent to Protoface's media generation tools. Generate video with **Seedance 2.5, Kling 4.0, HappyWan, MiniMax H3, and more**; generate and edit images with **Nano Banana 3, FLUX, GPT Image, and Qwen Image**; or create **speech, music, and 3D assets**.

- Get a **free** API key (50 monthly credits, no credit card required) at [protoface.com](https://protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills).
- Read the developer docs at [docs.protoface.com](https://docs.protoface.com/reference/mcp?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills).
- Connect or inspect live models and USD rates with **no API key required**:
  - Hosted Remote MCP (Streamable HTTP): `https://api.protoface.com/mcp` ([server card](https://api.protoface.com/.well-known/mcp/server-card.json))
  - Model catalog & JSON Schemas: [`https://api.protoface.com/v1/models`](https://api.protoface.com/v1/models)
  - Machine-readable pricing (JSON): [`https://api.protoface.com/v1/pricing.json`](https://api.protoface.com/v1/pricing.json)
  - Machine-readable pricing (CSV): [`https://api.protoface.com/v1/pricing.csv`](https://api.protoface.com/v1/pricing.csv)

## Install

### One-Line Install (Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Gemini CLI, and More)

```bash
npx skills add protoface-ai/agent-skills
```

### Claude Code / Codex / Agent Plugins

This repository ships standard `skills/protoface-media/SKILL.md` along with plugin manifests for:

- **Agent Plugins 1.0:** `plugin.json` + `mcp.json` at the repository root
- **Claude Code:** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
- **Codex:** `.codex-plugin/plugin.json`
- **OpenClaw / ClawHub:** `metadata.openclaw` runtime declarations inside `skills/protoface-media/SKILL.md`

### Register the Protoface MCP Server

Choose either the **hosted remote MCP** (no local install) or the **local stdio server** ([`protoface-mcp`](https://pypi.org/project/protoface-mcp/), Python 3.10+, which adds local-disk `upload_asset` and `download_asset`).

Read-only discovery tools (`list_models`, `get_model`, `get_pricing` on hosted MCP, `list_billing_plans`, `get_status`) work without an API key. For generation runs and account quota/usage, export a `PROTOFACE_API_KEY` from [app.protoface.com](https://app.protoface.com):

```bash
export PROTOFACE_API_KEY="sk_live_..."
```

#### Option 1: Hosted Remote MCP (No Local Install)

**Claude Code:**

```bash
claude mcp add --transport http --scope user protoface https://api.protoface.com/mcp \
  --header "Authorization: Bearer $PROTOFACE_API_KEY"
```

**Codex:**

```bash
codex mcp add protoface --url https://api.protoface.com/mcp \
  --bearer-token-env-var PROTOFACE_API_KEY
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "protoface": {
      "url": "https://api.protoface.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:PROTOFACE_API_KEY}"
      }
    }
  }
}
```

#### Option 2: Local Stdio MCP (`uvx protoface-mcp@latest`, Python 3.10+)

Requires [uv](https://docs.astral.sh/uv/) and adds `upload_asset` / `download_asset` for local files:

**Claude Code:**

```bash
claude mcp add --scope user --env PROTOFACE_API_KEY="$PROTOFACE_API_KEY" protoface -- uvx protoface-mcp@latest
```

**Codex:**

```bash
codex mcp add protoface --env PROTOFACE_API_KEY="$PROTOFACE_API_KEY" -- uvx protoface-mcp@latest
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "protoface": {
      "command": "uvx",
      "args": ["protoface-mcp@latest"],
      "env": { "PROTOFACE_API_KEY": "${env:PROTOFACE_API_KEY}" }
    }
  }
}
```

## Example Prompts

- *"Compare Protoface's Seedance 2.5, Kling 4, and Wan 3.0 720p prices using the live pricing feed."*
- *"Generate an 8-second 720p Seedance 2.5 video of a sailboat crossing a quiet bay at sunrise and save it to `./outputs/`."*
- *"Animate `./hero.png` into a 6-second video with MiniMax H3 and check my remaining credit balance."*
- *"Generate a 2K product photo with Nano Banana 3 and download the PNG."*

## Included Skills

| Skill | Path | Purpose |
| --- | --- | --- |
| `protoface-media` | `skills/protoface-media/SKILL.md` | Schema-safe discovery, live pricing checks, asset uploads, async run submission (`economy_mode` + `idempotency_key`), lightweight status polling, and output downloads across 500+ Protoface video, image, audio, and 3D models. |

## Related Protoface Resources

- [Protoface API Documentation](https://docs.protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface MCP Server Guide](https://docs.protoface.com/reference/mcp?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface Model Catalog & Pricing](https://www.protoface.com/models?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface for ComfyUI](https://github.com/protoface-ai/protoface-comfyui)
- [Protoface Realtime Quickstarts](https://github.com/protoface-ai/protoface-quickstart)
- [Protoface Answers (Comparisons & Guides)](https://answers.protoface.com/)

## License

Apache-2.0 — see [LICENSE](LICENSE).
