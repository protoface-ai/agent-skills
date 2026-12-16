---
name: protoface-media
description: Generate AI video, images, audio, speech, music, and 3D assets across 500+ frontier models (Seedance 2.5, Kling 4, Wan 3.0, HappyWan, MiniMax H3, LTX 2.5 Fast, Nano Banana 3, FLUX, GPT Image) via the Protoface API and protoface-mcp. Use when creating media, checking live prices, polling generation runs, or downloading outputs.
version: 1.0.0
metadata:
  openclaw:
    homepage: https://docs.protoface.com/reference/mcp
    primaryEnv: PROTOFACE_API_KEY
    requires:
      anyBins:
        - uvx
        - curl
    envVars:
      - name: PROTOFACE_API_KEY
        required: false
        description: Protoface API key from https://app.protoface.com/api-keys. Required for generating media or checking account quota; not required for reading the public catalog or pricing feeds.
---

# Protoface media generation

Uses the `protoface` MCP server — either the hosted Streamable-HTTP server at
`https://api.protoface.com/mcp` (zero local install; pass
`Authorization: Bearer sk_live_…` for generation runs) or the local stdio
server (`uvx protoface-mcp@latest`, Python 3.10+, which adds local-disk
`upload_asset` and `download_asset`). If the MCP tools are not installed,
point the user to https://docs.protoface.com/reference/mcp (or use the
unauthenticated REST discovery endpoints below for read-only catalog and
price lookups).

## Public discovery & pricing (no API key required)

Before spending credits — or even before the user has configured an API key — you
can call `list_models`, `get_model`, `get_pricing` (hosted MCP),
`list_billing_plans`, and `get_status`, or query Protoface's live catalog and
USD rate cards directly (all REST feeds support `gzip` and `ETag` conditional
requests):

- Hosted Remote MCP (Streamable HTTP): `POST https://api.protoface.com/mcp`
  (discovery card: `GET https://api.protoface.com/.well-known/mcp/server-card.json`)
- Full model catalog & JSON Schemas: `GET https://api.protoface.com/v1/models`
- Single model contract: `GET https://api.protoface.com/v1/models/{model_id}`
- Machine-readable pricing (JSON): `GET https://api.protoface.com/v1/pricing.json`
  (optional `?modality=`, `?owner=`, `?model_id=` filters)
- Machine-readable pricing (CSV): `GET https://api.protoface.com/v1/pricing.csv`

Billing is pay-as-you-go with `1 credit = $0.01 USD`, `0% platform fee`, and no
subscription required.

## Generate media (the core loop)

Never guess a payload shape. Every model has its own input contract:

1. **Discover**: Call `list_models` (or query `GET https://api.protoface.com/v1/models`),
   pick a model, then call `get_model` on its canonical `publisher/model` ID. Read
   `request_schemas` (one JSON Schema per operation), `operations`, modalities, and
   `pricing`. If a model exposes multiple operations, confirm which one the user wants.
2. **Inputs first**: If the payload needs local source files (images, video, audio),
   call `upload_asset` for each file first and reference the returned asset IDs.
   (Never ask the user to paste their API key into chat.)
3. **Check spend**: Call `get_quota_limits` before submitting anything large. State
   the expected cost clearly before spending credits.
4. **Submit**: Call `submit_run` with a payload matching the model's `request_schemas`.
   - When a video model's `request_schemas` includes `economy_mode`, setting
     `economy_mode: true` is recommended as a good default to request a 15% discount
     when quality is good enough (uses the original model; may involve neural upscaling
     from a lower native resolution and a delay; falls back to native standard pricing
     with a `notice` if unavailable; off by default).
   - Always pass an `idempotency_key` (any opaque string) when retrying so a duplicate
     request returns the original run instead of double-charging.
5. **Poll**: Call `get_run_status` every few seconds until terminal. It is cheaper
   than `get_run`. Use `list_run_events` with `after` for progress details on long runs.
6. **Collect**: Call `get_run` to read `outputs[]`. Each entry has `type`: `asset`
   (with a downloadable `file.url` and `asset_id`), `text`, or `data`. Use
   `download_asset` when the user wants outputs saved to disk.

## Status vocabulary

- **In-flight:** `queued` (check `capacity_wait` and `notice`) and `running`
  (`progress` is `0`–`100`).
- **Terminal:** `completed`, `failed` (check `error.code` and `error.message`), and
  `canceled`. Terminal states are final — stop polling immediately.

If `submit_run` or `get_run_status` returns a non-null `notice` (such as a concurrency
limit notice), relay it to the user once along with any included URL without stopping
or canceling the run.

## Errors

Tool failures start with a stable wire code in brackets (e.g. `[quota.exceeded]`).
Branch on the code, never on free-form message text:

- `[missing_authorization]` / `[api_key.unknown]` / `[api_key.revoked]` /
  `[api_key.expired]`: Ask the user to verify the full `sk_live_...` secret exported
  in `PROTOFACE_API_KEY` (see https://docs.protoface.com/reference/errors#authentication-codes)
  and restart the MCP client.
- `[quota.exceeded]` / `[billing.api_payment_required]`: Report `get_quota_limits`
  and stop submitting paid work.
- `[model.not_found]`: Re-check live model IDs with `list_models`.

## Out of scope

This skill covers asynchronous media generation (video, image, audio, speech, music,
3D). Realtime avatar sessions, custom realtime avatars, and browser embeds are
separate Protoface APIs — direct users to https://docs.protoface.com rather than
improvising endpoints.
