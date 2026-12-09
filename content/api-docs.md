# AnyModel API

AnyModel is an OpenAI-compatible gateway: one API key and one base URL for models from many vendors (GPT, Claude, Gemini, DeepSeek, Qwen, Kimi, GLM and more), plus image, video, audio, embedding, reranking and web-search endpoints.

It is meant to be given to a coding assistant as-is — download it from https://anymodel.org/api-docs.md or paste it into the model's context. Chat, embeddings, reranking, research, image, video and speech are documented in full below. Transcription, search and fetch appear in the endpoint table with the rule that prices them; their own rates and parameters come from `GET /v1/models` and `GET /v1/models/info`.

## Quick start

```bash
export ANYMODEL_API_KEY="<YOUR_API_KEY>"

curl -sS https://anymodel.org/v1/chat/completions \
  -X POST \
  -H "Authorization: Bearer $ANYMODEL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "am/gpt-5.6-terra", "messages": [{"role": "user", "content": "Hello"}]}'
```

- **Base URL:** `https://anymodel.org/v1`
- **Authentication:** `Authorization: Bearer <key>` (`x-api-key: <key>` also works).
- **Compatibility:** any OpenAI SDK works by pointing `base_url` at `https://anymodel.org/v1`. Anthropic-format clients can call `/v1/messages` instead; both formats reach the same models.

### Your API key

Get one in the AnyModel cabinet, under API Keys. **Replace `<YOUR_API_KEY>` with it in your own code — do not paste the real key into a chat with an AI assistant, a public repository, or a screenshot.** Keep it in an environment variable, as the examples do, and the assistant only ever sees the variable name.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | /v1/chat/completions | Chat completions (OpenAI format). Detailed below. |
| POST | /v1/messages | Messages (Anthropic format). Vendor-executed server tools are forwarded as sent: web_search and friends need an Anthropic pool, google_search needs a Gemini one; a pool that cannot run the requested tool is refused with 400 unsupported_builtin_tool. Sources come back as annotations[].url_citation. |
| POST | /v1/responses | Responses API, used by Deep Research routes. Detailed below. |
| GET | /v1/models | Catalog of callable models with prices. Detailed below. |
| GET | /v1/models/{kind} | Same list filtered: image, video, tts, stt, embedding, rerank, image-to-text, web. |
| GET | /v1/models/info?id={id} | Metadata for one model: kind, endpoint, parameters, billing. |
| GET | /v1/balance | Balance tokens left on the key. |
| GET | /v1/dashboard/billing/subscription | The same balance in USD, in the shape one-api / new-api panels poll (hard_limit_usd; /v1/dashboard/billing/usage answers total_usage 0). Also /v1/dashboard/billing/credit_grants (total_available) and new-api's /v1/api/user/self (data.quota, 500000 per USD). Answered at zero balance. |
| POST | /v1/images/generations | Image generation. Detailed below. |
| POST | /v1/images/edits | Image edit in the form of the OpenAI SDK's images.edit: the pictures as image (or image[]) files and an optional mask file in multipart/form-data, or as images: [{image_url}] in JSON. Answered and priced like image generation. stream=true is answered with OpenAI's streaming events (image_edit.partial_image, image_edit.completed); Accept: text/event-stream gives this API's own event stream instead. See "Long-running image requests". |
| GET | /v1/images/generations/{id} | Poll an image request accepted with background: true or Prefer: respond-async. See "Long-running image requests". |
| GET | /v1/images/jobs/{id} | The same request as a job object: its state, and the status and code of a failure. See "Long-running image requests". |
| POST | /v1/videos/generations | Video generation (asynchronous). Detailed below. |
| GET | /v1/videos/{request_id} | Poll a video job. |
| GET | /v1/videos/{request_id}/content | Download the finished video through the gateway. |
| POST | /v1/videos/edits | Edit an existing clip. Flat-billed — see the video section. |
| POST | /v1/videos/extensions | Continue an existing clip with a new fragment. See the video section for how it is billed. |
| POST | /v1/embeddings | Embeddings. Detailed below. |
| POST | /v1/rerank | Document reranking. Detailed below. |
| POST | /v1/audio/speech | Text to speech. Detailed below. |
| GET | /v1/audio/voices?provider=edge-tts | Voices for text to speech, each with the model id to send. Detailed below. |
| POST | /v1/audio/transcriptions | Speech to text. |
| POST | /v1/search | Web search, for any API key with a balance: 40000 balance tokens per 10 results asked for (`max_results`, up to 50), at most 120 requests an hour per key. |
| POST | /v1/web/fetch | Web page fetch. Operator keys only. |
| POST | /v1/alpha/search | Codex CLI's built-in web tool (web.run). Called by Codex itself; billed as one search per call, see below. |

## Models and what they cost

Balance is denominated in **balance tokens**. Every model carries a **coefficient**: how many balance tokens one raw token of that model burns. A cheap model can cost ×0.05 and a flagship ×16, so the coefficient — not the raw token count — decides how fast a balance drains.

`GET /v1/models` returns the callable catalog with that coefficient attached:

```bash
curl -sS https://anymodel.org/v1/models -H "Authorization: Bearer $ANYMODEL_API_KEY"
```

```json
{
  "object": "list",
  "data": [
    {
      "id": "am/gpt-5.6-terra",
      "object": "model",
      "owned_by": "am",
      "billing": {
        "unit": "token",
        "coefficient": {
          "input": 1.5,
          "output": 1.5
        }
      }
    },
    {
      "id": "am/gpt-image-2",
      "object": "model",
      "owned_by": "am",
      "kind": "image",
      "billing": {
        "unit": "image",
        "base_tokens": 100000,
        "scales": {
          "quality": {
            "low": 0.25,
            "medium": 1,
            "auto": 1,
            "standard": 1,
            "high": 4,
            "hd": 4
          },
          "size": {
            "256x256": 0.4,
            "512x512": 0.6,
            "1024x1024": 1,
            "auto": 1,
            "1024x1536": 1.5,
            "1536x1024": 1.5,
            "1024x1792": 1.75,
            "1792x1024": 1.75
          }
        },
        "coefficient": {
          "input": 5.3,
          "output": 5.3
        }
      }
    }
  ]
}
```

- `billing.unit` — what the coefficient multiplies: `token`, `image`, `character`, `minute`, `second` or `request`.
- `billing.base_tokens` — fixed charge for one unit, present when a unit is not a token.
- `billing.scales` — further multipliers that unit is scaled by before the coefficient (images: `quality` and `size`). `base_tokens` alone is the cheapest variant, not the price of an arbitrary request.
- `billing.rates` — per-unit charge that depends on a request parameter rather than one fixed number (video: balance tokens per second for each resolution).
- `billing.coefficient` — whenever a `billing` block is present, it is `{ "input": number, "output": number }`, never a bare number. A flat-rate model reports the same value in both directions; partner routes priced per direction report two. Outside chat there is no direction: both numbers are equal and the charge uses `output`.
- Text models carry no `kind` field — `kind` appears only on image, video, tts, stt, embedding, rerank, imageToText and web entries. There is no `/v1/models/{kind}` slug for text: list them from `GET /v1/models` and keep the entries without a `kind`. (`imageToText` models are vision chat models: they are called on `/v1/chat/completions` like text ones and are metered per token.)

### Use the id exactly as the catalog returns it

Every id the catalog returns carries a provider prefix (`am/…`, `cc/…`, `xai/…`). A bare id is still accepted, but it is a **different route**: `gpt-5.6-terra` goes to a direct OpenAI pool, `am/gpt-5.6-terra` to the partner route. Same model, different availability — and, for models whose price is set per provider, a different coefficient (one Kimi coding route is ×4.5 where the bare spelling resolves to ×0.5). The price in `billing` belongs to the id it is published under, so call the id you read the price from.

Which prefixes exist depends on what the gateway has connected, so treat the ids in the examples below as illustrations and take the real ones from `GET /v1/models`. The worked snippets keep the short spellings the cabinet shows; your client should not.

### Charge formulas

Chat and any other call metered from prompt/completion token usage:

```
billed = ceil(prompt_tokens × coefficient.input + completion_tokens × coefficient.output)
```

Embeddings and reranking are metered from input token usage (estimated from text when the provider omits it), and that whole count is charged at `coefficient.output` — the same side every non-chat modality uses.

A route priced at coefficient 0 costs nothing; any other charged request costs at least 1 balance token.

Built-in web search is metered on top of the tokens. When the model runs its provider's own web search — a request carrying `{"type": "web_search"}`, Anthropic's dated `web_search_*` tool, or the search the web chat asks for — each search that actually ran is charged a flat 40000 balance tokens (the `/v1/search` rate) with no model coefficient applied. The count comes back as `usage.web_search_requests`, present only when a search ran, so the surcharge is verifiable the same way as the tokens. On the Responses API routes (`cx/…`) the vendor reports no counter in `usage`; there every completed `web_search_call` output item counts as one search, and the same surcharge applies. Grok searches are counted the same way: xAI runs its web search only on its Responses API, so a Chat Completions request that carries `{"type": "web_search"}` and is served from xAI's own capacity is sent there for you and answered in the Chat Completions format, sources included. Codex CLI on gpt-6-astra and the gpt-5.6 line runs its web tool (`web.run`) itself and posts it to `/v1/alpha/search`; the gateway serves that call from the same Codex pool as the chat, and each call — whatever mix of searches, page opens and finds it carries — is one search at the same flat rate; because the rate is flat, the request body is capped at 256 KiB and a larger one is refused with `413` (Codex's own body is a few KB). A model may also be served by borrowed capacity that has no search facility of its own; a request that asks for search is then routed to the model's native pool first, within a rate limit, and past that limit it is answered without a search — and without the surcharge. A model whose native pool is gone and that borrowed capacity alone still serves (Gemini 3.1 Pro on `ag/`) is always answered that way.

The token counts come back in the response, so the charge is verifiable from the client side:

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "am/gpt-5.6-terra",
  "choices": [
    { "index": 0, "finish_reason": "stop",
      "message": { "role": "assistant", "content": "..." } }
  ],
  "usage": { "prompt_tokens": 10000, "completion_tokens": 2000, "total_tokens": 12000 }
}
```

With the coefficient above, that answer costs `ceil(10000 × 1.5 + 2000 × 1.5)` = 18 000 balance tokens.

Images (`unit: "image"`), counted over the images actually delivered — a batch that comes back short costs what arrived, and a "success" with no image costs nothing:

```
billed = ceil(round(base_tokens × quality_multiplier × size_multiplier) × delivered_images × coefficient.output)
```

| Quality | Multiplier |
| --- | --- |
| low | ×0.25 |
| medium | ×1 |
| auto | ×1 |
| standard | ×1 |
| high | ×4 |
| hd | ×4 |

The gpt-image models (`gpt-image-2.6`, `gpt-image-2.5`, `gpt-image-2`) scale by a ladder of their own instead: each rung is OpenAI's own list price for that quality relative to medium, read from the media price list the gateway charges from, so `low` is a cheaper image exactly where the vendor sells it cheaper:

| Quality | `gpt-image-2.6` | `gpt-image-2.5` | `gpt-image-2` |
| --- | --- | --- | --- |
| low | ×0.57 | ×0.45 | ×0.11 |
| medium | ×1 | ×1 | ×1 |
| high | ×1.21 | ×4 | ×3.98 |

| Size | Multiplier |
| --- | --- |
| 256x256 | ×0.4 |
| 512x512 | ×0.6 |
| 1024x1024 | ×1 |
| auto | ×1 |
| 1024x1536 | ×1.5 |
| 1536x1024 | ×1.5 |
| 1024x1792 | ×1.75 |
| 1792x1024 | ×1.75 |

Size scales the same way on every route. The ladder that applies to a given model is published with it as `billing.scales`, so a client can compute the price without hardcoding these tables or guessing which one is in force. At most 10 images are billed per request: a larger `n` is clamped to that number for both the hold and the charge, and providers may return fewer images than asked for.

On `cx/gpt-image-*` quality and size are a preference, not a guarantee: the backend picks the quality and size it draws at itself, and the charge follows the quality and size the request asked for, whatever comes back.

Other non-token units (`character` for speech, `minute` for transcription, `request` for search and fetch) charge `ceil(base_tokens × units × coefficient.output)`; a transcription is billed by started minute, so 61 seconds counts as two.

Image and video models are priced per model and tier — resolution, sound, quality — at 50 % of the vendor's own API list price (Seedance: of the market price, which is above ByteDance's list), the same number in every namespace that serves the model, except `krea/`: there the same rows sell at 75 % of that list price, but `krea/kling-3.0` at 91 % (std, pro, 4k), 103 % (std+audio) and 109 % (pro+audio), `krea/veo-3.1-lite` at 91 %. A few `anymedia/` models sell at a share of their own: `anymedia/seedance-2-5` at 64 % (720p), 83 % (480p) and 80 % (1080p), `anymedia/seedance-2-5-draft` at 66 %, `anymedia/hailuo-02` at 53 %, `anymedia/wan-3.0` at 70 %, `anymedia/seedream-5-lite` at 94 %, `anymedia/seedream-5-pro` at 66 %, `anymedia/ideogram-v4.5` at 116.7 %. Grok video sells at a share of its own too: `xai/grok-imagine-video` at 12.5 %, `xai/grok-imagine-video-1.5` at 12.5 %. The price reaches a client as `billing.base_tokens`, `billing.scales` and `billing.rates`, so the rule never has to be applied by hand.

Video is priced per second by resolution (`billing.rates`), and that rate is multiplied by the model's coefficient like every other unit — the worked example in the video section below is for a model at coefficient 1. Two rules cost real money here:

- **An omitted `duration` or `resolution` is billed at that model's maximum**, not at a cheap default: 15 seconds and its dearest supported resolution. Send both explicitly.
- **`/v1/videos/edits` and `/v1/videos/extensions` are flat-billed** at the selected model's maximum (2 625 000 raw tokens on the legacy route or 9 375 000 on 1.5), multiplied by the model coefficient, regardless of what the body says: their duration fields describe the input clip, and nothing in the request predicts the cost of the result. This is the xAI shape, where the provider bills a whole clip for either operation.
- **A model that publishes `capabilities` prices a continuation by the model instead of flat.** `/v1/videos/extensions` is billed for the seconds the model actually appends — 7 on `flow/omni-video`, 8 on `flow/veo-3.1`, 7 on `flow/veo-3.1-lite` — at the same per-second rate as a clip of that model. The step is fixed by the model, so `duration` in the body changes nothing; pass `aspect_ratio`, though — the appended fragment renders landscape unless the request says otherwise. A clip can only be continued at the quality it was shot in, so `resolution` is not read on this route either.

Metadata for a single model — the same billing block plus what the catalog recorded about it (`kind`, the endpoint to call, `params`, `capabilities`, `contextWindow` where present). `params` lists what the catalog noted for that model, not the full set its endpoint accepts — the parameter tables in the sections below are the reference for that:

```bash
curl -sS "https://anymodel.org/v1/models/info?id=am/gpt-image-2" -H "Authorization: Bearer $ANYMODEL_API_KEY"
```

```json
{
  "id": "am/gpt-image-2", "name": "GPT Image 2", "kind": "image", "owned_by": "am",
  "endpoint": "/v1/images/generations", "params": ["n", "size", "quality", "response_format"],
  "billing": {"unit":"image","base_tokens":100000,"scales":{"quality":{"low":0.25,"medium":1,"auto":1,"standard":1,"high":4,"hd":4},"size":{"256x256":0.4,"512x512":0.6,"1024x1024":1,"auto":1,"1024x1536":1.5,"1536x1024":1.5,"1024x1792":1.75,"1792x1024":1.75}},"coefficient":{"input":5.3,"output":5.3}}
}
```

## Balance

```bash
curl -sS https://anymodel.org/v1/balance -H "Authorization: Bearer $ANYMODEL_API_KEY"
```

```json
{ "object": "balance", "balance": 4200000, "unlimited": false, "status": "active", "key": "sk-a1b2c3…9f4e" }
```

`balance` is in balance tokens — the same unit the coefficients above are denominated in.

## Text models

OpenAI-compatible Chat Completions. Get a model ID from Model catalog or GET /v1/models.

```bash
curl -sS https://anymodel.org/v1/chat/completions \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gpt-5.6-terra",
  "messages": [
    {
      "role": "user",
      "content": "Explain this code in simple terms."
    }
  ],
  "reasoning_effort": "high"
}'
```

| Parameter | Description |
| --- | --- |
| model | Required. Model ID from the catalog. |
| messages | Required. Chat history: role user, assistant, or system and content. |
| stream | Optional boolean, false by default: the answer is one JSON object, as in the OpenAI API. true returns Server-Sent Events. |
| temperature | Optional 0–2. Lower is more deterministic. |
| max_tokens | Optional maximum response tokens. |
| reasoning_effort | Optional for GPT reasoning models: none, low, medium, high; GPT-5.6 and GPT-6 also take xhigh and max, and run minimal as low. Those models (sol, terra, luna, astra) run at medium when the request sets no level. A level you send always wins: for the hardest reasoning tasks send "reasoning_effort": "high", for faster, cheaper answers a lower one: "reasoning_effort": "low". |

## Embeddings

OpenAI-compatible POST /v1/embeddings: send a string or an array of strings and get one vector per input, in order, in data[].embedding; usage.prompt_tokens is what was counted. Vectors of different models live in different spaces and cannot be compared: embed your documents and your queries with the same model, and re-embed the whole index when you switch models.

```bash
curl -sS https://anymodel.org/v1/embeddings \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "am/nemotron-3.5-embed-8b",
  "input": [
    "Saturn is the sixth planet from the Sun.",
    "A violin normally has four strings."
  ],
  "input_type": "passage"
}'
```

| Parameter | Description |
| --- | --- |
| model | Required. Free models: am/nemotron-3.5-embed-8b (4,096-dimensional vectors, shortened with dimensions); am/nemotron-3-embed-1b (2,048-dimensional vectors, input up to 4,096 tokens). |
| input | Required. A string or an array of strings; the answer has one vector per string, in the same order. |
| input_type | Optional: query (default) for search queries, passage for the documents you index. The model encodes the two differently, so send passage when you build the index and query when you search it. |
| truncate | Optional: NONE (default) rejects an input longer than the model accepts with an error; END or START cuts the input to fit instead. Limits: am/nemotron-3-embed-1b — 4,096 tokens. |
| dimensions | Optional, am/nemotron-3.5-embed-8b only: a shorter vector, e.g. 512 or 1024 instead of 4,096. Index and queries must use the same size. |
| encoding_format | Optional: float (default). |

| Billing | Description |
| --- | --- |
| Price | Free: am/nemotron-3.5-embed-8b, am/nemotron-3-embed-1b are charged 0 balance tokens per request. |

## Document reranking

Rank candidate passages by relevance to a query with POST /v1/rerank. The public response follows the common results/index/relevance_score shape; the model's original unbounded logit is also retained as logit.

```bash
curl -sS https://anymodel.org/v1/rerank \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "am/nemotron-3.5-rerank-8b",
  "query": "Which passage is about astronomy?",
  "documents": [
    "Tomatoes grow best in warm weather.",
    "Saturn is the sixth planet from the Sun.",
    "A violin normally has four strings."
  ],
  "top_n": 2,
  "return_documents": true,
  "truncate": "END"
}'
```

| Parameter | Description |
| --- | --- |
| model | Required. Free models: am/nemotron-3.5-rerank-8b. |
| query | Required string, or an object with a text field. |
| documents | Required array of strings or objects with a text field. Up to 1,000 passages. |
| top_n | Optional number of highest-ranked results to return; defaults to every document. |
| return_documents | Optional boolean. Include each matching document in the result. |
| truncate | END (default) truncates overlong input; NONE asks the provider to reject it. |

## Deep Research

Grok Multi-Agent is the live Research route. It runs on the Responses API — send it to /v1/responses, or use Chat Completions and we route it there for you. The model has no client-side function calling, so do not send tools.

```bash
curl -sS https://anymodel.org/v1/responses \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "xai/grok-4.20-multi-agent-0309",
  "input": "Research the AI coding-agent market. Compare products, pricing and recent launches, and cite the sources used."
}'
```

**GPT Deep Research (eligible OpenAI API pool required)**

```bash
curl -sS https://anymodel.org/v1/responses \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "openai/o3-deep-research",
  "input": "Produce a cited research report about the requested topic.",
  "tools": [
    {
      "type": "web_search_preview"
    }
  ]
}'
```

**Gemini grounded search**

```bash
curl -sS https://anymodel.org/v1/chat/completions \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gemini/gemini-3-pro",
  "messages": [
    {
      "role": "user",
      "content": "Research the requested topic and cite your sources."
    }
  ],
  "tools": [
    {
      "google_search": {}
    }
  ]
}'
```

**Claude Research (server-tool capable pool required)**

```bash
curl -sS https://anymodel.org/v1/messages \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "claude-opus-5",
  "max_tokens": 8192,
  "system": "Act as a research analyst. Search the web, compare sources, and include citations.",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Research the requested topic."
        }
      ]
    }
  ],
  "tools": [
    {
      "type": "web_search_20260209",
      "name": "web_search",
      "max_uses": 12
    }
  ]
}'
```

| Parameter | Description |
| --- | --- |
| model | Use xai/grok-4.20-multi-agent-0309 for the live Grok Research route. |
| input | The research brief. State scope, comparison criteria, dates and citation requirements. |
| stream | Optional. Research can be slow; streaming keeps the connection active when supported upstream. |
| GPT | OpenAI uses openai/o3-deep-research with a hosted data-source tool. It appears only when a direct OpenAI API pool grants that model. |
| Claude | Claude has no separate Research ID. Use /v1/messages with a Claude model and web_search_20260209 (current models) or web_search_20250305 (older ones). The tool runs on Anthropic's own backend, so the selected pool has to be an Anthropic one: anywhere else the request is refused with 400 unsupported_builtin_tool rather than answered without the tool. |
| Gemini | Google names its server-side tools by key, not by a type field: send {"google_search": {}} in tools, alongside your own functions if you have them. url_context and code_execution work the same way. The search runs on Google's backend, so a Gemini pool is required. |
| citations | Sources come back as OpenAI annotations[].url_citation whichever vendor searched — on choices[].delta.annotations while streaming, on choices[].message.annotations otherwise. A Claude client on /v1/messages keeps Anthropic's native web_search_tool_result blocks instead. |

## Image generation and references

Generate with POST /v1/images/generations. POST /v1/images/edits takes the images.edit call of the OpenAI SDK — the pictures as files in multipart/form-data (image or image[], an optional mask) or as images: [{image_url}] in JSON — and is answered and priced exactly like generation. stream=true is answered with OpenAI's streaming events, as the OpenAI SDK reads them — image_generation.* on generations, image_edit.* on edits: partial_image previews, only as many as partial_images asks for, then one completed event per picture with b64_json and usage — and charged like the plain call. On generations this answers requests from the OpenAI SDK; another client that sends stream: true keeps getting the plain JSON response. Accept: text/event-stream gives this API's own event stream instead, and stream=true cannot be combined with background: true (400 unsupported_background_stream). The free am/flux.2-klein-4b route returns base64 JPEG data and takes a prompt of up to 800 characters. Reference images are sent as data URLs in image or images; do not send a public URL unless the selected model explicitly supports it. Until an account has topped up its balance once, generated images carry a small anymodel.org mark in the corner and always arrive as b64_json — a provider link would hand over the picture without the mark. Streaming keeps working: the mark is applied to the final picture — the done event, or the completed event of OpenAI's stream — and the intermediate partial_image previews are not sent. Topping up removes all of it.

```bash
curl -sS https://anymodel.org/v1/images/generations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gpt-image-2",
  "prompt": "Editorial product photo of a ceramic coffee cup on a blue table, soft daylight",
  "n": 1,
  "size": "1792x1024",
  "quality": "high",
  "output_format": "png",
  "response_format": "b64_json",
  "images": [
    "data:image/png;base64,BASE64_REFERENCE_IMAGE"
  ]
}'
```

**Free FLUX through AnyModel**

```bash
curl -sS https://anymodel.org/v1/images/generations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "am/flux.2-klein-4b",
  "prompt": "Editorial product photo of a ceramic coffee cup on a blue table, soft daylight",
  "n": 1,
  "size": "1024x1024",
  "response_format": "b64_json"
}'
```

**Decode a b64_json image**

```bash
jq -r ".data[0].b64_json" result.json | base64 --decode > image.png
```

| Parameter | Description |
| --- | --- |
| model | Required. Image-capable model ID, for example am/flux.2-klein-4b (free) or gpt-image-2. |
| prompt | Required. Describe the result and how a reference should be used. Each model takes a prompt of up to maxPromptChars characters, listed in GET /v1/models/info?id=<model> (for example 5000 on anymedia/seedream-5-pro, 4000 on anymedia/seedream-4.5, 2500 on anymedia/nano-banana-2); a longer prompt is refused with 400 prompt_too_long before anything is held or charged. |
| n | Optional number of images, at most 10 — a larger value is clamped to that. Each delivered image is billed separately, from 100,000 tokens for a medium square one, scaled by quality and size. |
| size | Optional. Common values: 1024x1024, 1792x1024, 1024x1792. Availability depends on the model. |
| quality | Optional: low, medium, high, or auto where supported. The DALL·E-3 names standard and hd are accepted too, and are billed as medium and high. On the cx/gpt-image-* models quality and size are a preference, not a guarantee: the backend picks the quality and size it draws at itself — a 1024x1024 request may come back as 1254x1254, a high one drawn at medium — and the image is billed at the quality and size the request asked for. |
| image / images | Optional one or several base64 data URLs for references. Up to four references in Image Studio. Grok Imagine (xai/grok-imagine-image, -2.0, -quality) edits with up to five, as PNG, JPEG or WebP, and also takes public https links; it takes no mask. An edit is billed as one image of the model. A model that draws from the prompt alone refuses them with 400 reference_images_unsupported, and so does a model that edits when sent more references than it takes or a mask it takes none of; nothing is charged. While the route that takes them is down, an edit is answered 503 reference_images_unavailable. |
| output_format | Optional png, jpeg, or webp where supported. |
| response_format | Use b64_json to receive base64 in JSON. Save it as a file locally. What a model returns without this parameter depends on the model, so pass it when you need one shape. |

| Header | Description |
| --- | --- |
| Idempotency-Key | Optional, on a request with background: true (or Prefer: respond-async) and on POST /v1/images/jobs. Sent again with the same request, the same key returns the job that request already created — the same 202 and id, with Idempotent-Replayed: true — instead of creating a second one, so a retry after a lost answer is charged once. 1 to 255 visible ASCII characters, scoped to the API key, and kept as long as the job it created; the same key with a different request is refused with 422 idempotency_key_reused. A synchronous request ignores it. |

## Video generation

Video is asynchronous: create a job, save request_id and the x-9router-connection-id response header, then poll until a result URL is returned. Where the provider supports it, creation also returns interaction_id — pass it back as previous_interaction_id to continue that clip. The poll answers with the upstream provider's own job body, so read its status and result fields as that provider documents them. Download the finished clip through /v1/videos/{request_id}/content rather than the provider URL directly: the same-origin route works where the provider's own cookies block a direct download, and it supports range requests.

```bash
curl -sS https://anymodel.org/v1/videos/generations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -D video-headers.txt \
  -d '{
  "model": "xai/grok-imagine-video",
  "prompt": "Cinematic slow tracking shot through a rainy neon city alley at night",
  "duration": 8,
  "resolution": "720p",
  "aspect_ratio": "16:9"
}'
```

**Grok Imagine Video 1.5 (native 1080p)**

```bash
curl -sS https://anymodel.org/v1/videos/generations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -D video-headers.txt \
  -d '{
  "model": "xai/grok-imagine-video-1.5",
  "prompt": "Slow cinematic push-in as the subject turns toward the sunrise",
  "duration": 8,
  "resolution": "1080p",
  "aspect_ratio": "16:9"
}'
```

**Continue the clip (Flow)**

```bash
curl -sS https://anymodel.org/v1/videos/extensions \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
  "model": "flow/omni-video",
  "prompt": "The camera keeps moving forward as the character turns the corner",
  "previous_interaction_id": "INTERACTION_ID"
}'
```

**Poll job status**

```bash
curl -sS "https://anymodel.org/v1/videos/REQUEST_ID" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "x-9router-connection-id: OPAQUE_TICKET"
```

**Download the result**

```bash
curl -sS "https://anymodel.org/v1/videos/REQUEST_ID/content" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "x-9router-connection-id: OPAQUE_TICKET" \
  -o clip.mp4
```

| Parameter | Description |
| --- | --- |
| model | Use xai/grok-imagine-video or xai/grok-imagine-video-1.5. Version 1.5 supports native 1080p for text-to-video and image-to-video. |
| prompt | Required. Describe motion, camera, subject, lighting and style. Each model takes a prompt of up to maxPromptChars characters, listed in GET /v1/models/info?id=<model> (4096 on Grok Imagine, 4000 on Seedance 2.0, 15000 on Seedance 2.5); a longer prompt is refused with 400 prompt_too_long before anything is held or charged. |
| image | Optional for image-to-video: { url: "https://..." } or a supported data URL containing the source frame. Not taken by anymedia/pixverse-v6, anymedia/kling-3-omni (frames: anymedia/kling-3.0), anymedia/minimax-h3-max, anymedia/ltx-2.5-fast, anymedia/hailuo-02, anymedia/kling-2.5, anymedia/wan-3.0: a request with image, image_url, start_image or end_image is refused with 400 unsupported_reference_images before anything is held. |
| duration | 1–15 seconds. Billed per started second. Omit it and the request is billed for the full 15 seconds — send it explicitly. |
| resolution | 480p or 720p on grok-imagine-video; 480p, 720p, or 1080p on grok-imagine-video-1.5 — omit it there and the request is billed at that model's dearest rate. Other video models that offer a choice take one of the tiers their billing.rates lists (GET /v1/models/info?id=<model>): a resolution or a mode, with "+audio" for the same with sound — 720p, 1080p, 720p+audio, 1080p+audio and 4k (with sound) on anymedia/kling-3-omni; omitted, the first tier listed is rendered and billed. |
| aspect_ratio | Optional output aspect ratio, for example 16:9, 9:16, 1:1, 4:3, or 3:4. Image-to-video defaults to the source image ratio. |
| end_image | Optional last frame, alongside image, on models whose params list end_image: the clip travels from the first frame to this one. |
| reference_images / reference_videos / reference_audios | Seedance only (anymedia/seedance-2, -2-fast, -2-mini, -2-5, -2-5-draft): instead of image/end_image, a set of references the clip is made from — arrays of data URLs or http(s) links. Up to 9 images, 3 videos and 3 audio on Seedance 2.0 models; 30, 10 and 10 on 2.5. Images PNG/JPEG/WebP, videos MP4 (15 s each at most), audio MP3/WAV/M4A; at least one image or video. Name them in the prompt as @image1, @video1, @audio1 — numbered within each kind. A reference video adds its own length to the seconds billed. |
| previous_interaction_id | Required on /v1/videos/extensions: the interaction_id of the clip to continue. The clip must have been created with the same API key. Pass the aspect_ratio the source clip was shot in — the provider renders the appended fragment landscape by default, and a portrait scene would gain a horizontal tail. Creation returns the id next to request_id on providers that support this route, and the same value is accepted as interaction_id. A continuation keeps the characters and the voice of the clip it extends, so no frames are sent with it. |

| Header | Description |
| --- | --- |
| Idempotency-Key | Optional. Forwarded to the provider, which answers a retry with the job it already created. That answer is recognised here and is not charged a second time. |
| x-9router-connection-id | Returned on create — an opaque ticket for one job. Save it with the request_id and send it on every poll and download: that is the documented path. A client that cannot read response headers may omit it and poll with the same API key that created the job, and the gateway resolves the binding itself. |

| Billing | Description |
| --- | --- |
| Price | duration × the selected model's resolution rate: grok-imagine-video: 480p — 125,000 tokens per second, 720p — 175,000 tokens per second; grok-imagine-video-1.5: 480p — 200,000 tokens per second, 720p — 350,000 tokens per second, 1080p — 625,000 tokens per second — one price per model and tier in every namespace that serves the model, 50 % of the vendor's own API list price per second (75 % on krea/, Krea's own accounts, but krea/kling-3.0 at 91 % (std, pro, 4k), 103 % (std+audio) and 109 % (pro+audio), krea/veo-3.1-lite at 91 %; a share of their own on anymedia/seedance-2-5 at 64 % (720p), 83 % (480p) and 80 % (1080p), anymedia/seedance-2-5-draft at 66 %, anymedia/hailuo-02 at 53 %, anymedia/wan-3.0 at 70 %; xai/grok-imagine-video at 12.5 %, xai/grok-imagine-video-1.5 at 12.5 %). An 8-second 480p clip on grok-imagine-video costs 1,000,000 tokens. A request that names neither duration nor resolution is billed at that model's maximum (2,625,000 for the legacy route; 9,375,000 for 1.5). |
| Edits and extensions | On the xAI routes /v1/videos/edits and /v1/videos/extensions are flat-billed at the selected model's maximum (2,625,000 tokens on the legacy route; 9,375,000 on 1.5): their duration fields describe the input clip, so the body cannot price the result. |
| Continuations | A model that declares capabilities (flow/*) prices a continuation by the model, not flat: 7 s on flow/omni-video, 8 s on flow/veo-3.1, 7 s on flow/veo-3.1-lite for one step, at the same per-second rate as a clip of that model. duration is not read on this route: the step is fixed by the model. resolution is not read either — a clip is continued at the quality it was shot in. |
| Reference videos | On Seedance, every reference video adds its length, rounded up to a whole second, to the clip's own: a 4-second clip with a 2-second reference video is billed as 6 seconds at the clip's rate. Reference images and audio do not change the price. |
| Charge | Booked once, when the provider accepts the job. Polling and downloading are free. |
| Refund | A job that ends without a video is returned in full: automatically for jobs started in Video Studio, and on the poll that first reports the failure for jobs created through this API. Keep polling a job you have given up on — through this API the refund is what that poll triggers. |

## Text to speech

Synthesise speech with POST /v1/audio/speech. The model is either a speech model from GET /v1/models/tts, sent exactly as listed (fish-farm/s2.1-pro-free), or a voice from GET /v1/audio/voices, sent as the model value of its entry (edge-tts/en-US-AriaNeural). The voice list is read with the same API key and holds several hundred voices; the model catalog does not list them one by one. There is no voice field: the voice is part of the model id, and a voice or response_format field in the body (OpenAI SDKs always send voice) is ignored. The response body is the audio file itself, MP3 by default (Content-Type names the format). AnyVoice presets — the studio voices offered over the API — are listed with GET /v1/audio/voices?provider=anyvoice and sent the same way (anyvoice/builtin-7); voices cloned in the studio are not available over the API. Some presets imitate public figures or fictional characters; their entries carry imitation: true. They are parody stylisations, not the real voices: label the audio as AI-generated, never pass it off as words the person said, and see the terms of service (6.3–6.4) — you are responsible for what you make them say. Call the API from your server, not from a web page: a key in the page is a key anyone can copy.

```bash
curl -sS https://anymodel.org/v1/audio/speech \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -o speech.mp3 \
  -d '{
  "model": "fish-farm/s2.1-pro-free",
  "input": "Hello from AnyModel."
}'
```

**Audio as base64 in JSON**

```bash
curl -sS "https://anymodel.org/v1/audio/speech?response_format=json" \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "fish-farm/s2.1-pro-free",
  "input": "Hello from AnyModel."
}' \
  | jq -r ".audio" | base64 --decode > speech.mp3
```

**List voices**

```bash
curl -sS "https://anymodel.org/v1/audio/voices?provider=edge-tts&lang=en" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  | jq -r ".data[].model"
```

**Speak with a listed voice**

```bash
curl -sS https://anymodel.org/v1/audio/speech \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -o speech.mp3 \
  -d '{
  "model": "edge-tts/en-US-AriaNeural",
  "input": "Hello from AnyModel."
}'
```

**List AnyVoice voices**

```bash
curl -sS "https://anymodel.org/v1/audio/voices?provider=anyvoice&lang=ru" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  | jq -r ".data[] | .model + \"  \" + .name"
```

**Speak with an AnyVoice voice**

```bash
curl -sS https://anymodel.org/v1/audio/speech \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -o speech.mp3 \
  -d '{
  "model": "anyvoice/builtin-7",
  "input": "Привет! Это голос AnyVoice."
}'
```

| Parameter | Description |
| --- | --- |
| model | Required. A speech model from GET /v1/models/tts, exactly as listed (fish-farm/s2.1-pro-free), or the model value of a voice from GET /v1/audio/voices (edge-tts/en-US-AriaNeural). Take the id from the list as it is: one with a quote, a slash or a tag in it is refused with 400. An AnyVoice preset is anyvoice/<voice id> (anyvoice/builtin-7); an id that is not in GET /v1/audio/voices?provider=anyvoice answers 404. |
| input | Required. The text to speak, as plain text. With a voice from GET /v1/audio/voices, markup is not interpreted: SSML or HTML tags in the input are escaped before synthesis, and characters such as & and < are safe to send as they are (Tom & Jerry, 1 < 2). |
| response_format | Optional query-string parameter, not a body field: ?response_format=json answers { "audio": base64, "format": "mp3" } instead of the audio bytes. |

| Voice list | Description |
| --- | --- |
| provider | Required query parameter of GET /v1/audio/voices: edge-tts. For AnyVoice presets: anyvoice, entries such as { "id": "builtin-7", "name": "Спокойный женский", "lang": "ru", "gender": "Female", "model": "anyvoice/builtin-7", "imitation": false }. A request without it is refused with 400. |
| lang | Optional query parameter: a language code such as en or ru, to list that language only. Case and a region part are ignored — RU, ru-RU and ru_RU all mean ru, and zh-CN returns every zh voice. A language with no voices answers an empty list; a value that is not a language code is refused with 400. |
| data | The answer is { "object": "list", "data": [...] } with one entry per voice: { "id": "en-US-AriaNeural", "name": "Aria (English (United States))", "lang": "en", "gender": "Female", "model": "edge-tts/en-US-AriaNeural" }. model is the value to send as model to POST /v1/audio/speech; lang is the code the lang parameter filters by. |

| Billing | Description |
| --- | --- |
| Price | 50 tokens per input character, times the model's coefficient.output. Characters are counted in input exactly as sent — surrounding spaces included, and an emoji counts as two (UTF-16 length). The catalog shows the rate as billing.unit character with billing.base_tokens 50. |
| Charge | The price of the whole input is held from the balance before the call and booked only when audio comes back. A failed synthesis costs nothing. |
| AnyVoice | An AnyVoice preset costs what the same voice costs in the AnyVoice studio, per input character, and shows in usage history as anyvoice-tts. One request speaks up to 40,000 characters (about 50 minutes of audio); a longer input is refused with 400, not cut. A long text is synthesized in pieces and the audio streams back as it is ready — read the body to the end, as fast as it comes: the whole synthesis has 25 minutes, and they count while the body waits to be read. A client that reads no faster than it plays, such as a player fed straight from the response, gets about 25 minutes of audio and the rest is cut; save the body as it arrives and play from the copy. If synthesis stops part-way, the audio ends there and only the characters spoken are charged. |

## Long-running image requests

An image on the slower models takes a minute or more — on the gpt-image models half of the requests finish within a minute, one in ten takes over 100 seconds and a few take three minutes — and the CDN in front of the API closes a connection that has carried no byte for about two minutes. `POST /v1/images/generations` therefore gives a caller five ways to wait. A plain request behaves as it always did.

- **Synchronous (the default).** The response arrives when the picture does. The gateway stops the request after 120 seconds and answers `503` `gateway_timeout`; a stopped request is not charged. When it can keep the connection alive — with interim responses or a stream, below — the deadline is 300 seconds.
- **Interim responses.** Over HTTP/1.1 the gateway may send `102 Processing` interim responses while the picture is drawn, so that the connection carries bytes; HTTP clients consume 1xx responses themselves and deliver the final response as usual. Python's `requests` and `urllib`, OkHttp 4 and Java's `HttpURLConnection` read the first interim response as the final answer, so a client identifying as any of them receives none — it should stream, or ask for an asynchronous answer, instead.
- **Streaming.** Send `Accept: text/event-stream` and the request is answered at once with an event stream: `: ping` comment lines as heartbeats while the model works (a provider that streams its own progress, such as the `cx/gpt-image-*` models with `progress` and `partial_image` events, keeps sending them), then one `event: done` whose `data` is the complete image response, or one `event: error` whose `data` is the error object of the Errors section. Charged exactly like the plain call.
- **Streaming with the OpenAI SDK.** `images.generate(stream=True)` and `images.edit(stream=True)` of the OpenAI SDKs are answered with OpenAI's own image streaming events, read by the SDK as they are: `image_generation.partial_image` (`image_edit.partial_image` on `/v1/images/edits`) for the previews a model sends while it draws — only when `partial_images` asks for them, and no more than it asks — then one `image_generation.completed` (`image_edit.completed`) per picture, carrying the picture in `b64_json` (a model that answers with a link has the picture fetched for you) and `usage`. A failure arrives as an `error` event, which the SDK raises as an exception. `: ping` comment lines keep the connection alive in between, so the longer deadline applies. On `/v1/images/generations` this answers the OpenAI SDK, known by the `X-Stainless-*` headers it sends; another client that sends `"stream": true` keeps getting the plain JSON response. On `/v1/images/edits` it answers every request with `stream=true`. `Accept: text/event-stream` gives this API's own stream above instead. A request cannot ask for both a stream and an asynchronous answer: `stream=true` with `"background": true` or `Prefer: respond-async` is refused with `400` `unsupported_background_stream`, before anything is charged. Charged exactly like the plain call.
- **Asynchronous (opt-in).** Send `"background": true` in the body, or the header `Prefer: respond-async`, and the request is accepted at once, generated by a background worker and collected with a second call — described below.

### Asking for an asynchronous answer

```bash
curl -sS https://anymodel.org/v1/images/generations \
  -X POST \
  -H "Authorization: Bearer $ANYMODEL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-image-2", "prompt": "Editorial product photo of a ceramic coffee cup on a blue table, soft daylight", "size": "1024x1024", "quality": "high", "response_format": "b64_json", "background": true}'
```

`-H "Prefer: respond-async"` with the ordinary body does the same; the answer then also carries `Preference-Applied: respond-async`. Only the boolean `true` is the opt-in — the strings of the gpt-image transparency parameter (`"transparent"`, `"opaque"`, `"auto"`) are passed to the model as before — and the flag itself is not forwarded.

The answer is `202 Accepted`, with `Location` naming the poll URL and `Retry-After: 5`:

```json
{
  "id": "9f1c2d3e-…",
  "object": "image.generation.job",
  "status": "queued",
  "created_at": 1760000000,
  "poll_url": "/v1/images/generations/9f1c2d3e-…"
}
```

The request is checked before it is accepted as a synchronous one would be: a missing or malformed `model`, a missing `prompt`, a model that has been withdrawn, and a balance that does not cover one image at the requested quality and size are refused on the spot with the same `400`, `404` and `402`. A key may have 16 requests queued or running and 500 kept at a time; past that the answer is `429` with `Retry-After`.

### Retrying safely: Idempotency-Key

A `202` that never reached you — a dropped connection, your own timeout — does not mean the request was not taken, and sending it again without a key starts a second picture and pays for it. Generate a key once per request, send it in the `Idempotency-Key` header, and send the same key with every retry of that request:

```bash
IDEMPOTENCY_KEY=$(uuidgen)
curl -sS https://anymodel.org/v1/images/generations \
  -X POST \
  -H "Authorization: Bearer $ANYMODEL_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
  -d '{"model": "gpt-image-2", "prompt": "Editorial product photo of a ceramic coffee cup on a blue table, soft daylight", "background": true}'
```

- The key is 1 to 255 visible ASCII characters — a UUID will do; case matters. Any other value is refused with `400` `invalid_idempotency_key` before the model or the balance is looked at.
- A key belongs to the API key that sent it and lives as long as the job it started, 24 hours; after that the same key starts a new request.
- The same key with the same request is answered as the first time — `202` with the same `id`, `Location` and `poll_url` — with the job's current `status` and the header `Idempotent-Replayed: true`. No second job is created, and nothing is held or charged again. Two identical requests sent at the same moment get one job.
- The same key with a different request — another body, or the same body on another route — is refused with `422` `idempotency_key_reused` and `X-Should-Retry: false`; a new request needs a new key. Two bodies are the same request when they hold the same fields with the same values, in any order; on `/v1/images/generations` the `"background": true` flag and the `Prefer` header are not part of it.
- A refusal that comes before the job is created — `400`, `402`, `404`, `429` — does not use the key up: send the request again with it. A job that has failed is answered again as it failed; to try again, send a new key.
- `POST /v1/images/edits` with `"background": true` and `POST /v1/images/jobs` take the header the same way, each bound to its own route. A synchronous request ignores it: nothing of its answer is kept to hand to a retry, so ask for an asynchronous answer when you need to retry safely.

### Collecting the result

```bash
curl -sS https://anymodel.org/v1/images/generations/$JOB_ID -H "Authorization: Bearer $ANYMODEL_API_KEY"
```

- `202` with the object above while the request is `queued` or `in_progress`; `Retry-After` says when to ask again.
- `200` with the image response once it is done — the same `{ "created": …, "data": [ … ] }` the synchronous call returns, decoded the same way. The result is kept for 24 hours.
- The error, with its status and `code`, once it has failed: `503` `gateway_timeout` when the model did not answer within the worker's deadline; `402` when the balance ran out before the request was run; `400` when the model is not served here, the provider's filter refused the prompt, or the model does not take the prompt, a parameter or a reference image as sent (a prompt over its length limit, a size it does not draw); `422` `image_no_output` when the model answered in text instead of drawing, or with no image at all; `404` when the model was withdrawn after the request was accepted; `503` for an upstream failure, and `503` with the `code` of the rate limit (`rate_limit_exceeded`) when one refused the request — every account of the model resting, or too many prompts in a row that drew nothing; the synchronous call answers that one `429`; `500` for a failure on our side. The failure is final: the answer carries `X-Should-Retry: false` and no `Retry-After`, and asking again returns the same error — a new request is a new job. A failed request is not charged; a charge for a picture that could not be delivered is refunded.
- `404` for an id that does not exist, has expired, or was queued by another API key.

The same request can also be read as a job object: `GET /v1/images/jobs/{id}` answers `200` whatever state the job is in, with `{ "id", "status", "result", "error", "errorStatus", "errorCode", "createdAt", "startedAt", "finishedAt", "expiresAt" }` — `status` in the job's own words (`pending`, `running`, `completed`, `failed`), `result` the image response once it is done, times in Unix milliseconds — and `404` as above. On a failed job `error` is the reason, a sentence, and `errorStatus` and `errorCode` are the status and the `code` the poll above answers it with, `503` with `rate_limit_exceeded` included. Both are `null` while the job has not failed, and can be `null` on a failure recorded without them; `error` is there either way.

Polling works at zero balance, so a picture paid for with the last tokens can still be collected. The charge is that of a synchronous call, booked when the picture arrives rather than when the request is accepted.

## Streaming

`stream` is `false` by default, as in the OpenAI API: a request without it is answered with one JSON object. Send `"stream": true` to receive Server-Sent Events in the OpenAI chunk format, terminated by `data: [DONE]`:

```
data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant"}}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"Hel"}}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

The first chunk may carry only the role, and a chunk may carry an empty `delta` — read `choices[0].delta.content` and skip what is absent. Streaming is charged exactly like a non-streamed call, by the same formula: the whole prompt plus the completion tokens actually produced, so a stream cut short pays for the answer it delivered rather than the one it was going to.

Send `"stream_options": {"include_usage": true}` to ask for a chunk with the counted usage and empty `choices` — the last one before `[DONE]`, or, in a stream that fails after its first token, the one right before the chunk that carries the `error` — most routes pass it upstream, but a provider that does not support the parameter simply drops it, so treat the usage chunk as optional and fall back to comparing `GET /v1/balance` before and after when you need the exact figure. Without the option the chunk with `finish_reason` may still carry a `usage` object, but where the provider reports nothing in a stream that object is our estimate, not the charged figure.

## Errors

Failures return the OpenAI error shape with the HTTP status repeated in the body:

```json
{ "error": { "message": "...", "type": "...", "code": "...", "status": 429, "request_id": "..." } }
```

An error response carries `X-Request-Id` (also repeated as `request_id` in the body) — quote it when reporting a problem. A `429` also carries `Retry-After` in seconds.

| Status | type | code |
| --- | --- | --- |
| 400 | invalid_request_error | bad_request |
| 401 | authentication_error | invalid_api_key |
| 402 | billing_error | payment_required |
| 403 | permission_error | insufficient_quota |
| 404 | invalid_request_error | model_not_found |
| 406 | invalid_request_error | model_not_supported |
| 422 | invalid_request_error | unprocessable_request |
| 429 | rate_limit_error | rate_limit_exceeded |
| 500 | server_error | internal_server_error |
| 503 | server_error | bad_gateway |
| 503 | server_error | service_unavailable |
| 503 | server_error | gateway_timeout |

- `400` — the request itself is at fault and will fail the same way again; `message` says what to change. The `code` `output_budget_exhausted` means a reasoning model spent the whole output budget before it could answer: raise `max_tokens`, or compact a long conversation so the model has room to reply. The tokens the model did consume are charged. The `code` `client_attestation_refused` means Meta Muse (`muse/*`) refused the request: the Muse Code subscription behind those models serves only Meta's own Muse Code client, and Meta took this request for another client's — mostly an agent request with a system prompt and tools. The same request is refused again: send it to another model. Nothing is charged. The `code` `not_a_chat_model` means a chat endpoint was called with a model served only on another endpoint, such as an image or video model of a provider that has no chat models: `message` names the endpoint that serves it. Nothing is charged. The `code` `model_not_served` means the model is not served here, and sending the request again will not change that: choose another model — `GET /v1/models` lists the chat and image models, `GET /v1/models/{kind}` the others. Nothing is charged. The `code` `reference_images_unsupported` means the image model cannot use the references sent: a model that draws from the prompt alone was sent reference images or a mask (`image`, `images`, `mask`), or a model that edits was sent a mask it takes none of or more references than it takes — `message` says which. Send the request without them (or with fewer), or use a model that edits images. Nothing is charged. The `code` `reference_images_too_large` means the reference images together are over 24 MiB — the images behind links count too, once downloaded: send smaller or fewer images. Nothing is charged. The `code`s `image_url_unreachable`, `image_url_too_large`, `image_url_not_image`, `image_url_not_public` and `image_url_invalid` mean an image given as a link in a chat request could not be read: the link could not be downloaded, the file is over 10 MiB, what came back is not an image (a web page, for example), the address is private or local, or the link is not a valid URL. Use a public direct link to a PNG, JPEG, GIF or WebP file, or send the image inline as a base64 data URL. Nothing is charged.
- `401` — the key is missing, revoked or mistyped.
- `402` — the balance ran out; top it up in the cabinet. This, not `403`, is the out-of-money answer. Two `code`s are for keys of a team's employee accounts, and topping up such an account does not help; both refuse free requests too, whatever its balance is. `team_owner_debt` means the team owner has a debt: the requests of the whole team are refused until a payment of the owner repays it, then they work again by themselves. `team_member_debt` means the employee account itself has a debt that is moving to the team owner, usually within a minute: send the request again then. Nothing is charged.
- `403` — the account behind the key is not active (blocked, or the email is not confirmed yet). Its `code` reads `insufficient_quota` for OpenAI-SDK compatibility; do not map it to "top up".
- `404` — what the request names is not there; `message` says what. A path under `/v1` that is not an endpoint of this API carries the `code` `unknown_url` instead of the `model_not_found` in the table, and its `message` names the method and the path.
- `429` — slow down and retry after `Retry-After` seconds.
- `503` — more than one failure arrives with this status; `code` says which. The API never answers `502` or `504`: an upstream failure and an upstream timeout are sent as `503` with the codes `bad_gateway` and `gateway_timeout`, because the CDN in front of the API replaces the body of those two statuses with a page of its own.
- `5xx` — transient; retry with backoff. A request that produced no output is not charged, with one exception: a video job is booked once the provider accepts it, and a job that then ends without a video is reversed by a refund (see the video section). A `503` with the `code` `reference_images_unavailable` refuses an edit — reference images in `image`, `images` or a mask — while the route that takes them is down; the same model still draws from a prompt alone. An HTML error page instead of this JSON shape comes from the network edge, not from the API. One cause is on the sending side: a large request whose upload takes minutes can be cut off before the API has read it. A request with reference images uploads fastest when they are passed as links rather than as inline base64.

This is the shape on every endpoint, including the Anthropic-format `/v1/messages`; only the Gemini-compatible `/v1beta` routes answer in Google's error shape.
