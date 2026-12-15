# Protoface Agent Skills

Official **Agent Skills** and **MCP plugin bundle** for generating AI video, images, audio, speech, music, and 3D assets with the [Protoface API](https://protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills) — compatible with **Claude Code, Codex, Cursor, Gemini CLI, OpenClaw / ClawHub, Kiro, Windsurf, Copilot CLI**, and any [Agent Skills](https://agentskills.io) client.

Generate video with **Seedance 2.5, Seedance 2.5 Flash, Kling 4.0, HappyWan, Wan 3.0, MiniMax H3, LTX 2.5 Fast, Veo, and Runway**. Generate and edit images with **Nano Banana 3, FLUX, GPT Image, Qwen Image, and Seedream**, plus **speech, music, and 3D models** — **500+ generative media models behind one API key** at `$0.01` per credit with a **0% platform fee** and no subscription required.

- Get a **free** API key (50 monthly credits, no credit card required) at [protoface.com](https://protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills).
- Read the developer docs at [docs.protoface.com](https://docs.protoface.com/reference/mcp?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills).
- Inspect live models and USD rates with **no API key required**:
  - Model catalog & JSON Schemas: [`https://api.protoface.com/v1/models`](https://api.protoface.com/v1/models)
  - Machine-readable pricing (JSON): [`https://api.protoface.com/v1/pricing.json`](https://api.protoface.com/v1/pricing.json)
  - Machine-readable pricing (CSV): [`https://api.protoface.com/v1/pricing.csv`](https://api.protoface.com/v1/pricing.csv)

## Install

### One-line install (Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Gemini CLI, and more)

```bash
npx skills add protoface-ai/agent-skills
```

### Claude Code / Codex / Agent Plugins

This repository ships standard `skills/protoface-media/SKILL.md` along with plugin manifests for:

- **Agent Plugins 1.0:** `plugin.json` + `mcp.json` at the repository root
- **Claude Code:** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
- **Codex:** `.codex-plugin/plugin.json`
- **OpenClaw / ClawHub:** `metadata.openclaw` runtime declarations inside `skills/protoface-media/SKILL.md`

### Register the Protoface MCP server

The companion skill teaches your agent how to discover model schemas, check quotas, submit async runs, poll efficiently, and download outputs via [`protoface-mcp`](https://pypi.org/project/protoface-mcp/).

Requires [uv](https://docs.astral.sh/uv/) and a `PROTOFACE_API_KEY` from [app.protoface.com](https://app.protoface.com):

```bash
export PROTOFACE_API_KEY="sk_live_..."
```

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
| `protoface-media` | `skills/protoface-media/SKILL.md` | Schema-safe discovery, pricing checks, asset uploads, async run submission (`economy_mode` + `idempotency_key`), lightweight status polling, and output downloads across 500+ Protoface video, image, audio, and 3D models. |

## Related Protoface Resources

- [Protoface API Documentation](https://docs.protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface MCP Server Guide](https://docs.protoface.com/reference/mcp?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface Model Catalog & Pricing](https://www.protoface.com/models?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=agent-skills)
- [Protoface for ComfyUI](https://github.com/protoface-ai/protoface-comfyui)
- [Protoface Realtime Quickstarts](https://github.com/protoface-ai/protoface-quickstart)
- [Protoface Answers (Comparisons & Guides)](https://answers.protoface.com/)

## License

Apache-2.0 — see [LICENSE](LICENSE).
