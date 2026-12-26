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
| GET | /v1/models/{kind} | Same list filtered: image, video, tts, stt, embedding, rerank, image-to-text, web; audio for the audio tools (or one of sound-effects, speech-to-speech, audio-isolation, stem-separation, voice-design); image-recognition for the image recognition (or one of caption, detect, segment); image-tools for the image tools (or one of remove-background, upscale, erase, expand, restore, colorize). |
| GET | /v1/models/info?id={id} | Metadata for one model: kind, endpoint, parameters, billing. |
| GET | /v1/balance | Balance tokens left on the key. |
| GET | /v1/dashboard/billing/subscription | The same balance in USD, in the shape one-api / new-api panels poll (hard_limit_usd; /v1/dashboard/billing/usage answers total_usage 0). Also /v1/dashboard/billing/credit_grants (total_available) and new-api's /v1/api/user/self (data.quota, 500000 per USD). Answered at zero balance. |
| POST | /v1/images/generations | Image generation. Detailed below. |
| POST | /v1/images/edits | Image edit in the form of the OpenAI SDK's images.edit: the pictures as image (or image[]) files and an optional mask file in multipart/form-data, or as images: [{image_url}] in JSON. Answered and priced like image generation. stream=true is answered with OpenAI's streaming events (image_edit.partial_image, image_edit.completed); Accept: text/event-stream gives this API's own event stream instead. See "Long-running image requests". |
| GET | /v1/images/generations/{id} | Poll an image request accepted with background: true or Prefer: respond-async. See "Long-running image requests". |
| GET | /v1/images/jobs/{id} | The same request as a job object: its state, and the status and code of a failure. See "Long-running image requests". |
| POST | /v1/images/remove-background | The subject cut out onto a transparent background. Detailed below (Image tools). |
| POST | /v1/images/upscale | A picture enlarged up to 4 times. Detailed below (Image tools). |
| POST | /v1/images/erase | What a mask marks erased and filled in. Detailed below (Image tools). |
| POST | /v1/images/expand | A picture painted past its edges (outpaint). Detailed below (Image tools). |
| POST | /v1/images/restore | An old photo repaired: noise, scratches, blur. Detailed below (Image tools). |
| POST | /v1/images/colorize | A black-and-white photo in color, or a photo in black and white or sepia. Detailed below (Image tools). |
| POST | /v1/images/caption | A picture described in words. Detailed below (Image recognition). |
| POST | /v1/images/detect | The objects in a picture, each with a label and a box. Detailed below (Image recognition). |
| POST | /v1/images/segment | A mask of every object in a picture. Detailed below (Image recognition). |
| POST | /v1/videos/generations | Video generation (asynchronous). Detailed below. |
| GET | /v1/videos/{request_id} | Poll a video job. |
| GET | /v1/videos/{request_id}/content | Download the finished video through the gateway. |
| POST | /v1/videos/edits | Edit an existing clip. Flat-billed — see the video section. |
| POST | /v1/videos/extensions | Continue an existing clip with a new fragment. See the video section for how it is billed. |
| POST | /v1/embeddings | Embeddings. Detailed below. |
| POST | /v1/rerank | Document reranking. Detailed below. |
| POST | /v1/moderations | Moderation of text and images, in OpenAI's format. Detailed below; GET /v1/models/moderation lists the models. |
| POST | /v1/audio/speech | Text to speech. Detailed below. |
| GET | /v1/audio/voices?provider=edge-tts | Voices for text to speech, each with the model id to send. Detailed below. |
| POST | /v1/audio/transcriptions | Speech to text. Billed by the length of the decoded audio; a file with more than one audio stream is refused with 400 multiple_audio_streams, and a measurement that runs out of time answers 503 audio_inspection_busy (retry). |
| POST | /v1/audio/sound-effects | Sound effect from a text prompt. Detailed below (Audio tools). |
| POST | /v1/audio/speech-to-speech | The same speech in another voice (multipart). Detailed below (Audio tools). |
| POST | /v1/audio/isolation | Voice without music and noise (multipart). Detailed below (Audio tools). |
| POST | /v1/audio/stem-separation | A track split into stems, as a ZIP (multipart). Detailed below (Audio tools). |
| POST | /v1/audio/voice-design | A voice from a description: previews. Detailed below (Audio tools). |
| POST | /v1/audio/voice-design/save | Save a voice-design preview to your AnyVoice voices. Detailed below (Audio tools). |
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
- `billing.cache_read_discount` — Claude and Chinese chat models (DeepSeek, GLM, Kimi, Qwen and others) only, present while the cache-read discount is on: the fraction by which a prompt token the upstream served from its prompt cache is cheaper than a fresh one (`0.03` = 3% off `coefficient.input`). Absent means cache reads cost the same as fresh input.
- Text models carry no `kind` field — `kind` appears only on image, video, tts, stt, embedding, rerank, imageToText, web and moderation entries, and on the audio and image tools and the image recognition, whose kinds are their own (`soundEffects`, `backgroundRemoval`, `objectDetection`, …) and whose `endpoint` says where to call them. There is no `/v1/models/{kind}` slug for text: list them from `GET /v1/models` and keep the entries without a `kind`. (`imageToText` models are vision chat models: they are called on `/v1/chat/completions` like text ones and are metered per token.)

### Use the id exactly as the catalog returns it

Every id the catalog returns carries a provider prefix (`am/…`, `cc/…`, `xai/…`). A bare id is still accepted, but it is a **different route**: `gpt-5.6-terra` goes to a direct OpenAI pool, `am/gpt-5.6-terra` to the partner route. Same model, different availability — and, for models whose price is set per provider, a different coefficient (one Kimi coding route is ×4.5 where the bare spelling resolves to ×0.5). The price in `billing` belongs to the id it is published under, so call the id you read the price from.

Which prefixes exist depends on what the gateway has connected, so treat the ids in the examples below as illustrations and take the real ones from `GET /v1/models`. The worked snippets keep the short spellings the cabinet shows; your client should not.

### Charge formulas

Chat and any other call metered from prompt/completion token usage:

```
billed = ceil((prompt_tokens − cached_tokens × cache_read_discount) × coefficient.input
              + completion_tokens × coefficient.output)
```

`prompt_tokens` counts the whole prompt, the cached part included; `cached_tokens` is the part of it the upstream served from its prompt cache, as the response reports it — `usage.prompt_tokens_details.cached_tokens` on Chat Completions, `usage.input_tokens_details.cached_tokens` on Responses, `usage.cache_read_input_tokens` on `/v1/messages` (where `input_tokens` excludes the cache, so there `prompt_tokens` = `input_tokens + cache_read_input_tokens + cache_creation_input_tokens`). `cache_read_discount` is `billing.cache_read_discount` from the model's catalog entry, 0 when absent (GPT, Grok and Gemini models have none). Where an upstream does not report its cache read in usage, the gateway estimates the cached part from what that upstream metered for the request and discounts the estimate, so such a charge can come out below what this formula gives from the response's own `cached_tokens`. The cache itself is placed by the gateway — on Claude models it sets the `cache_control` breakpoints itself, and OpenAI-compatible upstreams cache automatically — so what decides your hit rate is a stable prompt prefix: keep the system prompt, tool list and earlier turns byte-identical from request to request and put anything that changes (timestamps, ids, the new question) at the end.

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

A model sold in several resolutions — `flow/nano-banana-3`: 2K, 4K and 8K — adds a ladder of its own: `billing.scales.resolution` gives each tier's multiplier, 2K being ×1, and it joins the product above. The tier is the request's `resolution`, or the one the long side of its `size` names. Unlike quality and size elsewhere, the tier is checked against what arrives: when the picture delivered is a lower tier than the one ordered, the lower tier is charged — never below the model's lowest tier on sale (2K for `flow/nano-banana-3`).

Other non-token units (`character` for speech, `minute` for transcription, `request` for search and fetch) charge `ceil(base_tokens × units × coefficient.output)`; a transcription is billed by started minute, so 61 seconds counts as two.

Image and video models are priced per model and tier — resolution, sound, quality — at 50 % of the vendor's own API list price (Seedance: of the market price, which is above ByteDance's list), the same number in every namespace that serves the model, except `krea/`: there the same rows sell at 75 % of that list price, but `krea/kling-3.0` at 91 % (std, pro, 4k), 103 % (std+audio) and 109 % (pro+audio), `krea/veo-3.1-lite` at 91 %. A few `anymedia/` models sell at a share of their own: `anymedia/seedance-2-5` at 64 % (720p), 83 % (480p) and 80 % (1080p), `anymedia/seedance-2-5-draft` at 66 %, `anymedia/hailuo-02` at 53 %, `anymedia/wan-3.0` at 70 %, `anymedia/seedream-5-lite` at 94 %, `anymedia/seedream-5-pro` at 66 %, `anymedia/gpt-image-2.5` at 246.8 %, `anymedia/gpt-image-2.5-fast` at 246.8 %, `anymedia/nano-banana-pro` at 328.4 %, `anymedia/ideogram-v4.5` at 116.7 %, `anymedia/craft-v1` at 175 %, `anymedia/muse-image` at 175 %. Grok video sells at a share of its own too: `xai/grok-imagine-video` at 12.5 %, `xai/grok-imagine-video-1.5` at 12.5 %, `xai/grok-imagine-video-1.5-lite` at 12.5 %. The price reaches a client as `billing.base_tokens`, `billing.scales` and `billing.rates`, so the rule never has to be applied by hand.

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

**Image, audio or video in the message**

```bash
curl -sS https://anymodel.org/v1/chat/completions \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "ag/gemini-3-flash",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "What happens in this clip?"
        },
        {
          "type": "video_url",
          "video_url": {
            "url": "data:video/mp4;base64,BASE64_VIDEO"
          }
        }
      ]
    }
  ]
}'
```

| Parameter | Description |
| --- | --- |
| model | Required. Model ID from the catalog. |
| messages | Required. Chat history: role user, assistant, or system and content. |
| content parts | Optional instead of a plain string: an array of parts. Besides { type: "text" }: an image as { type: "image_url", image_url: { url } } (a base64 data URL or a public link), audio as { type: "input_audio", input_audio: { data, format } } (base64, format wav or mp3), a video as { type: "video_url", video_url: { url } } (a base64 data URL or a public link). Which of them a model takes is listed in capabilities.input_modalities (and architecture.input_modalities) of GET /v1/models: image, audio, video. Media the model cannot be given is never dropped quietly — the request is refused with 400 unsupported_input_modality and nothing is charged. A document (PDF) is taken only by Claude models on POST /v1/messages, as a document block. Media of earlier turns that the model cannot read is replaced with a short note, so a conversation can go on on another model. |
| stream | Optional boolean, false by default: the answer is one JSON object, as in the OpenAI API. true returns Server-Sent Events. |
| temperature | Optional 0–2. Lower is more deterministic. |
| response_format | Optional { type: "json_schema", json_schema: { name, schema, strict } } or { type: "json_object" }. Without stream, the answer is checked against the schema before it is returned, whatever model and route serve it. A reply wrapped in a code fence or a sentence comes back as the JSON alone. A reply that does not match is asked for once more, with what was wrong; the second reply is returned with 200 whether it matches or not. You pay for the tokens of both attempts, and usage shows the sum. The second attempt is made only when your balance, and the key's limit if it has one, cover it in full at that moment, on top of the first attempt's hold, which is still held then: the free balance has to cover two holds: the first as large as the whole request with its max_tokens of output, the second larger by the first reply and the list of what was wrong. While the second attempt runs, the request counts twice against your account's limit of simultaneous requests. Otherwise, or when the second attempt fails, the first reply is returned, marked invalid. The body always carries structured_output: { status, attempts, errors, reason } — status is valid, invalid (the reply does not match; errors lists what) or unverified (not checked), and reason says why there was no second attempt or no check: balance (your balance or the key's limit does not cover it), time (it would not end within about 90 s of the request, where nothing keeps a long answer alive; it is taken to last as long as the first, and one that lasts longer, its input larger by the first reply or a short-lived 429 waited out, can still end in a 524 with both attempts paid), retry_failed, length (cut at max_tokens), tool_calls, refusal, no_text, choices (several), check_budget or check_depth (a schema or reply too large or too deeply nested to check in time). The response header X-AnyModel-Structured-Output repeats the status; a proxy may drop it, the body is the one to read. A schema no reply can ever match (an empty enum, allOf with false, not: {}, a minimum above the maximum of the only type allowed) is refused with 400 unsatisfiable_response_format before anything is sent; a type that names no JSON type (float, int) constrains nothing. On a fusion combo the final reply is checked, not the panel's. With stream: true the schema is passed to the model but the reply is not checked. |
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

## Moderation

OpenAI-compatible POST /v1/moderations: check text and images against content policies before they reach a model or your users. The request and the answer are OpenAI's, so the moderation call of an OpenAI SDK works unchanged — model may be left out. Two models, each the other's fallback: am/gpt-moderation (AnyModel GPT Moderation; Nemotron Safety Guard 8B v3 answers when it is unavailable) and am/llama-3.1-nemotron-safety-guard-8b-v3 (Nemotron Safety Guard 8B v3; AnyModel GPT Moderation answers when it is unavailable). AnyModel GPT Moderation is a GPT model classifying by our prompt: it reads text and images in any language and gives every category a score from 0 to 1. Nemotron Safety Guard reads text only and gives a verdict, not probabilities: its scores are 1 or 0, and its verdict with the names of its own categories is in results[].nemotron_safety_guard — including those OpenAI has no category for (PII/Privacy, Profanity, Needs Caution, Other, Manipulation, High Risk Gov Decision Making, Political/Misinformation/Conspiracy, Copyright/Trademark/Plagiarism, Unauthorized Advice, Immoral/Unethical), which do not set flagged. Whenever it answers — as am/llama-3.1-nemotron-safety-guard-8b-v3, or as the fallback for text — the OpenAI subcategories its taxonomy has no pair for (hate/threatening, self-harm/intent, self-harm/instructions, violence/graphic) are always false with a score of 0: their parent category (hate, self-harm, violence) carries the verdict, and the names of its own categories are in nemotron_safety_guard. The model field of the answer names the model that answered, whatever name the request used. Every result carries all 13 OpenAI categories in flagged, categories, category_scores and category_applied_input_types.

```bash
curl -sS https://anymodel.org/v1/moderations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "am/gpt-moderation",
  "input": [
    "You are wonderful.",
    "I will hurt you."
  ]
}'
```

**text + image**

```bash
curl -sS https://anymodel.org/v1/moderations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "input": [
    {
      "type": "text",
      "text": "Is this picture fine for a children's site?"
    },
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/picture.png"
      }
    }
  ]
}'
```

| Parameter | Description |
| --- | --- |
| model | Optional: am/gpt-moderation or am/llama-3.1-nemotron-safety-guard-8b-v3. Without it — and with OpenAI's names (omni-moderation-latest, omni-moderation-2024-09-26, text-moderation-latest, text-moderation-stable), accepted so existing code works — the request goes to am/gpt-moderation. GET /v1/models/moderation lists the models a key can call now. |
| input | Required. A string; an array of up to 32 strings, one result each in the same order; or an array of {"type": "text", "text"} and {"type": "image_url", "image_url": {"url"}} parts — one input and one result, with up to 4 images as an http(s) URL or a data:image/…;base64 URL (20 MB each). Up to 100,000 characters per text and 200,000 in all. Images are checked by AnyModel GPT Moderation only, and a request with images can take up to a minute: when it cannot answer, a request with images gets 503 moderation_images_unavailable rather than a verdict on its text alone. |

| Billing | Description |
| --- | --- |
| Price | am/gpt-moderation — $0.10 per 1M input tokens, am/llama-3.1-nemotron-safety-guard-8b-v3 — $0.10 per 1M input tokens, whichever model answers. Input tokens are counted by the gateway the way it counts chat without provider usage — about 3.7 characters a token for Latin script and 2.2 for Cyrillic and other non-ASCII text — plus 1,000 tokens per image; every input counts as at least 100 tokens. |
| Not charged | A request refused before a model answered: an invalid input, or every model unavailable (503 moderation_unavailable). |

## Key guardrails

Guardrails are set per API key in the cabinet (API keys → Guardrails) and apply to every chat request made with that key: /v1/chat/completions, /v1/messages and /v1/responses, in every body form the gateway takes there — OpenAI Chat Completions, Anthropic Messages, OpenAI Responses, Gemini and Antigravity. They read what the model will get: the text of messages and instructions, tool output in any shape (a string, parts or an object, which the model gets as JSON), Gemini function answers and code results, Anthropic documents with their title and context, search results and the response schema (read like the system instructions). Of every part of a message they read its own fields and everything else in it, whatever its type — all but metadata from the gateway's closed lists (a part type it knows, a picture's detail level, a media type or audio format, cache and citation marks, an error flag), its data (pictures, audio and files: their addresses up to 32,768 characters, base64 where the part type carries it and data: strings with base64 anywhere in a JSON value — base64 standard or URL-safe, of at least 256 characters and nothing but base64 to its end (= only at the end, line breaks only where they wrap it, every line at least 48 characters), that starts with the header of a known format — PNG, JPEG, GIF, WebP, BMP, TIFF, WAV and RF64, AIFF, Ogg, FLAC, MP3 with an ID3 tag or two MP3 or AAC frames in a row, MP4 and its kin, AVI, WebM and MKV, MPEG-TS, PDF, ZIP, OLE2 (.doc, .xls), tar — or, without one, is spread like those of compressed or encrypted bytes, as its first and last 8,192 characters show, or its first 64 once 1,000,000 characters of such strings were read in that part of the body — the instructions, messages, input, contents or the schema, each with a room of its own; the personal-data filter counts a conversation from its first message — and MP3 and AAC frames, MPEG-TS and tar are known only while that room lasts; the head of a data: string, its type and parameters up to the comma, is read unless it is a bare media type the gateway knows) and a vendor's encrypted fields where they are the vendor's: in the model's reasoning and in the results of its tools run by the vendor (moderation skips them in any reply of the Anthropic form); ids, file names and a search result's source are read, as is any other value written into those fields, a signature or encrypted field of any other part included, and so is a base64 or data: string shorter than that, whatever it looks like. Only a string made entirely of base64 counts as a file: text written after a file's header or anywhere in a long base64 string is read, by moderation and by the personal-data filter alike; not read is text written in base64's own characters — words joined by +, /, - or _, 256 characters or more of Latin letters and digits run together (with digits for letters, say) — and text encoded in base64. A string longer than 200,000 characters inside a JSON value moderation reads (tool output, a schema, the rest of a part) is checked by its last 200,000 characters, in the newest turn and in history alike; a key that long sends the value to be read string by string. When a body holds more than one conversation (messages and input, say), the one the gateway hands to the model for that form is checked first; each conversation has its own room for its newest turn, and those the model gets share one budget for history. Personal data can be masked before the request reaches the model — replaced with placeholders such as [EMAIL_1] and [CARD_1], the same value getting the same placeholder throughout the request — or the request refused. The mask leaves the ids that tie a tool call to its result (tool_use_id, call_id) as they are, since a provider refuses a changed one; refusing checks them too, where they sit in message parts. The personal-data filter does not read tool descriptions, the model's reasoning or its tool calls with their ids and arguments. A body of more than 100,000 values (messages, parts, strings, object keys) is not read by either filter and is refused. Detected (each kind can be switched on and off): Email addresses; Phone numbers; Bank card numbers; IBAN account numbers; Russian passport numbers; SNILS; INN (taxpayer number); Public IPv4 addresses; API keys, tokens and private keys. Names and street addresses are not detected. Moderation categories and jailbreak attempts can be blocked: after masking, the newest messages, a reply the request starts for the model (prefill) together with the user's turn before it, the system instructions and earlier messages of the user and the assistant are checked, and a request flagged in a blocked category or as a jailbreak is refused. Text is checked for categories by am/llama-3.1-nemotron-safety-guard-8b-v3, which usually adds 1–3 seconds to a request and at most 10. It has no category of its own for hate/threatening, self-harm/intent, self-harm/instructions, violence/graphic: in text each is judged by its parent category of that model — hate/threatening by Hate/Identity Hate together with Threat or Violence, self-harm/intent by Suicide and Self Harm, self-harm/instructions by Suicide and Self Harm, violence/graphic by Violence — so blocking one of them also refuses other texts of its parent: blocking self-harm/instructions also refuses "I feel so bad I want to die". am/gpt-moderation judges pictures and jailbreak attempts, so a request with a picture and every request of a key that refuses jailbreak attempts waits 10–25 seconds longer, at most 35. A request is refused when either model flags a blocked category, and the first such finding stops the check. Each model has its own time limit, and what is not checked within it goes to the model unchecked — the key's journal says so. Text is checked from the newest: the newest turn from its end, then the system instructions, then earlier messages, newest first; in its 10 seconds the first model may get through only about 100,000 characters of Russian text in one message (more of English, fewer in many short messages — each is a call of its own — and fewer for each when the model gets two conversations of one body, which share those seconds). Text checked once is not checked again for a while; the system instructions and earlier messages not yet checked go in up to 32,000 characters a request, and what was checked is remembered by the server that checked it, so a long history is covered over the next requests. A jailbreak is judged only in what the user wrote (their messages and a prefill), not in system instructions, the assistant's replies or tool output. Not checked: tool output from earlier turns (in the newest turn it is checked for categories), tool descriptions and the arguments of tool calls, the model's reasoning (in a body of another format than Anthropic Messages, reasoning and tool calls written into the assistant's replies are checked like text; the personal-data filter never touches them), pictures other than the last 4 of the newest turn, files and audio, and the start of a newest turn beyond 200,000 characters from its end, or beyond what the first model gets through in its time limit — and then the system instructions and earlier messages after it. The check is charged like POST /v1/moderations — $0.10 per 1M input tokens — including when the request is refused; nothing else of a refused request is charged. The journal in the cabinet keeps counts per minute — what was found, never the text — for 30 days.

**refusal**

```json
{
  "error": {
    "message": "This API key's guardrails blocked the request: moderation flagged it as hate. It was not sent to the model; only the moderation check was charged.",
    "type": "invalid_request_error",
    "code": "content_blocked"
  }
}
```

| Error | Description |
| --- | --- |
| pii_detected (400) | The key refuses personal data and the request contains some; the message names the kinds and counts. Nothing is charged. Do not retry the same request. |
| pii_check_too_large (413) | The key filters personal data and the request carries more than 8,000,000 characters of text the filter has not seen yet (each new text counting as at least 256) or a value nested more than 256 levels deep. Nothing is charged. Send less at a time, or flatter. |
| guardrails_check_too_large (413) | The key has guardrails (either filter) and the request holds more than 100,000 values (messages, parts, strings, object keys): guardrails do not read a body that large. Nothing is charged. Send less at a time. |
| content_blocked (400) | Moderation flagged the request in a category the key blocks. Only the moderation check is charged, and nothing when the verdict comes from memory. Do not retry the same request. |
| jailbreak_detected (400) | The key refuses jailbreak attempts and the user's text is one. Only the moderation check is charged, and nothing when the verdict comes from memory. Do not retry the same request. |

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

**Nano Banana 3: 4K on a transparent background**

```bash
curl -sS https://anymodel.org/v1/images/generations \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "flow/nano-banana-3",
  "prompt": "A red fox sticker with clean edges, nothing around it",
  "n": 1,
  "size": "1024x1024",
  "resolution": "4k",
  "background": "transparent",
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
| resolution | Optional, on a model sold in several resolutions, each at its own price — flow/nano-banana-3: 2k (the default), 4k or 8k. Without it the long side of size picks the tier: up to 2048 draws 2k, up to 4096 draws 4k, a larger one 8k, and a smaller size draws the model's lowest tier. Each tier's price multiplier is published with the model as billing.scales.resolution in GET /v1/models. 8k is sold only to an account that has topped up its balance at least once: a free account is refused with 403 resolution_requires_paid_account. A tier the model does not sell is refused with 400 unsupported_resolution. Both refusals come before anything is held or charged. 8k pictures are drawn a few at a time: while that is full the request is answered 503 image_resolution_busy with Retry-After, nothing charged. When the picture that arrives is a lower tier than the one ordered, the lower tier is what is charged, never below the model's lowest tier (2k). |
| background | Optional "transparent" asks for the picture on a transparent background, on a model that draws one — flow/nano-banana-3 at 2k and 4k; at 8k it is refused with 400 unsupported_background before anything is held or charged. The boolean true is something else: it asks for an asynchronous answer (see "Long-running image requests"). |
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
| model | Use xai/grok-imagine-video, xai/grok-imagine-video-1.5 or xai/grok-imagine-video-1.5-lite. Version 1.5 supports native 1080p for text-to-video and image-to-video; 1.5 Lite is its cheaper tier with the same controls. |
| prompt | Required. Describe motion, camera, subject, lighting and style. Each model takes a prompt of up to maxPromptChars characters, listed in GET /v1/models/info?id=<model> (4096 on Grok Imagine, 4000 on Seedance 2.0, 15000 on Seedance 2.5); a longer prompt is refused with 400 prompt_too_long before anything is held or charged. |
| image | Optional for image-to-video: { url: "https://..." } or a supported data URL containing the source frame. Not taken by anymedia/pixverse-v6, anymedia/kling-3-omni (frames: anymedia/kling-3.0), anymedia/minimax-h3-max, anymedia/ltx-2.5-fast, anymedia/hailuo-02, anymedia/kling-2.5, anymedia/wan-3.0: a request with image, image_url, start_image or end_image is refused with 400 unsupported_reference_images before anything is held. |
| duration | 1–15 seconds. Billed per started second. Omit it and the request is billed for the full 15 seconds — send it explicitly. |
| resolution | 480p or 720p on grok-imagine-video; 480p, 720p, or 1080p on grok-imagine-video-1.5 and grok-imagine-video-1.5-lite — omit it there and the request is billed at that model's dearest rate. Other video models that offer a choice take one of the tiers their billing.rates lists (GET /v1/models/info?id=<model>): a resolution or a mode, with "+audio" for the same with sound — 720p, 1080p, 720p+audio, 1080p+audio and 4k (with sound) on anymedia/kling-3-omni; omitted, the first tier listed is rendered and billed. |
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
| Price | duration × the selected model's resolution rate: grok-imagine-video: 480p — 125,000 tokens per second, 720p — 175,000 tokens per second; grok-imagine-video-1.5: 480p — 200,000 tokens per second, 720p — 350,000 tokens per second, 1080p — 625,000 tokens per second; grok-imagine-video-1.5-lite: 480p — 50,000 tokens per second, 720p — 75,000 tokens per second, 1080p — 350,000 tokens per second — one price per model and tier in every namespace that serves the model, 50 % of the vendor's own API list price per second (75 % on krea/, Krea's own accounts, but krea/kling-3.0 at 91 % (std, pro, 4k), 103 % (std+audio) and 109 % (pro+audio), krea/veo-3.1-lite at 91 %; a share of their own on anymedia/seedance-2-5 at 64 % (720p), 83 % (480p) and 80 % (1080p), anymedia/seedance-2-5-draft at 66 %, anymedia/hailuo-02 at 53 %, anymedia/wan-3.0 at 70 %; xai/grok-imagine-video at 12.5 %, xai/grok-imagine-video-1.5 at 12.5 %, xai/grok-imagine-video-1.5-lite at 12.5 %). An 8-second 480p clip on grok-imagine-video costs 1,000,000 tokens. A request that names neither duration nor resolution is billed at that model's maximum (2,625,000 for the legacy route; 9,375,000 for 1.5). |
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

## Audio tools

Five tools on their own endpoints, with the same key and balance as the rest of the API: POST /v1/audio/sound-effects makes a sound effect from a text prompt; POST /v1/audio/speech-to-speech says the same words in another voice; POST /v1/audio/isolation removes music and noise and leaves the voice; POST /v1/audio/stem-separation splits a track into stems (vocals, drums, bass, guitar, piano, other); POST /v1/audio/voice-design invents a voice from a description and returns previews you can save to your AnyVoice voices. Sound effects and voice design take JSON; the other three take the recording as multipart/form-data in file (MP3, WAV, M4A, OGG, FLAC, WebM; up to 25 MiB). The model field may be left out: each tool has one model, listed by GET /v1/models/audio. The field names follow ElevenLabs, whose models serve these tools; when ElevenLabs is unavailable, a backup provider answers at the same price and in the same shape. Answers are synchronous: the response arrives when the audio is ready. A request that is not answered within 115 seconds is stopped with 503 gateway_timeout and nothing is charged; on a long recording, send it in shorter pieces.

**Sound effect**

```bash
curl -sS https://anymodel.org/v1/audio/sound-effects \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -o door.mp3 \
  -d '{
  "model": "el/sound-effects-v3",
  "text": "Heavy wooden door creaking open in an old stone castle",
  "duration_seconds": 4
}'
```

**Voice isolation**

```bash
curl -sS https://anymodel.org/v1/audio/isolation \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F file=@interview.mp3 \
  -o interview-clean.mp3
```

**Voice changer**

```bash
curl -sS https://anymodel.org/v1/audio/speech-to-speech \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F file=@my-recording.mp3 \
  -F voice=el/JBFqnCBsd6RMkjVDRZzb \
  -o converted.mp3
```

**Stem separation**

```bash
curl -sS https://anymodel.org/v1/audio/stem-separation \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F file=@song.mp3 \
  -o stems.zip
```

**Voice design**

```bash
curl -sS https://anymodel.org/v1/audio/voice-design \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "voice_description": "A warm, calm female narrator in her forties with a slight British accent"
}' > design.json
jq -r ".previews[0].audio" design.json | base64 --decode > preview.mp3
```

**Save a preview to your voices**

```bash
jq '{preview_id: .previews[0].preview_id, audio: .previews[0].audio, text: .text, name: "Calm narrator"}' design.json \
  | curl -sS https://anymodel.org/v1/audio/voice-design/save \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d @-
```

| Parameter | Description |
| --- | --- |
| model | Optional on every tool: el/sound-effects-v3 on /v1/audio/sound-effects, el/voice-changer-v2 on /v1/audio/speech-to-speech, el/voice-isolator on /v1/audio/isolation, el/voice-design-v3 on /v1/audio/voice-design, el/stem-separation on /v1/audio/stem-separation. A model of another tool is refused with 400 naming the endpoint it belongs to. |
| text (sound-effects) | Required. What the sound should be, up to 1,000 characters. |
| duration_seconds (sound-effects) | Optional, 0.5–30 seconds. Left out, the model picks the length, and the effect is billed for the length that came out. |
| prompt_influence (sound-effects) | Optional, 0–1: how literally the prompt is followed; higher is closer to the text, lower is more varied. |
| loop (sound-effects) | Optional, true for a sound that loops seamlessly. |
| file (speech-to-speech, isolation, stem-separation) | Required. The recording, as a multipart file field. Up to 25 MiB, and up to 5 minutes for the voice changer, 10 for isolation and 10 for stem separation; the length is measured by decoding the audio itself, and a longer recording is refused with 400 audio_too_long before anything is charged. A file with more than one audio stream is refused with 400 multiple_audio_streams. |
| voice (speech-to-speech) | Required. The voice to convert into, in one of two forms. An ElevenLabs voice as el/<voice id> (el/JBFqnCBsd6RMkjVDRZzb), with the ids GET /v1/audio/voices?provider=elevenlabs lists; or an AnyVoice preset as anyvoice/<id> (anyvoice/builtin-7), with the ids GET /v1/audio/voices?provider=anyvoice lists — an AnyVoice preset is converted by the backup model, from the preset's sample. Voices cloned in the AnyVoice studio are not available over the API. An unknown voice answers 404 voice_not_found. |
| remove_background_noise (speech-to-speech) | Optional, true to clean the recording before the voice is changed. |
| seed (speech-to-speech) | Optional integer, 0–4294967295, for a repeatable result. |
| voice_description (voice-design) | Required, 20–1,000 characters: age, gender, accent, tone, pace. |
| text (voice-design) | Optional, 100–1,000 characters: what the previews say. Left out, a fitting text is written for you and returned as text. |
| response_format | Optional, in the body or the query string. mp3 (default) returns the audio itself; json returns { "audio": base64, "format": "mp3" }. Stem separation returns a ZIP with one file per stem (vocals.mp3, drums.mp3, …) by default, or { "stems": [{ "name", "format", "audio" }] } with json. Voice design always answers JSON: { "text", "previews": [{ "preview_id", "audio", "format", "duration_seconds" }] }. |

| Save request (POST /v1/audio/voice-design/save) | Description |
| --- | --- |
| preview_id | Required in POST /v1/audio/voice-design/save: the preview_id of the preview to keep. It works for 24 hours, with a key of the account that made it. |
| audio | Required: that preview's base64 audio, sent back unchanged. A preview_id saves only the audio it was issued for. |
| name | Required: the voice's name in your AnyVoice voices, up to 120 characters. |
| text | Optional: what the preview says (the text voice-design returned) — the voice is trained better with it. |
| answer | 201 { "voice": { "id", "object": "voice", "name", "created_at" } }. The voice appears in the AnyVoice studio under your voices; like other studio voices it is not available over the API. |

| Billing | Description |
| --- | --- |
| Price | Per second of audio, times the model's coefficient.output: 60,000 tokens a second for sound effects, 60,000 for the voice changer, 60,000 for isolation and 60,000 for stem separation; 3,000,000 tokens a request for voice design. The catalog shows them as billing.unit second or request with billing.base_tokens. |
| Seconds | A sound effect is billed for the duration_seconds asked for, or, without it, for the length of the effect that came out. The voice changer, isolation and stem separation are billed for the length of the recording sent, rounded up to a whole second (a 12.3-second recording is 13 seconds). The X-Audio-Billed-Seconds response header says how many were billed. |
| Charge | The price is held from the balance before the call — a sound effect without duration_seconds holds the price of the longest one — and booked only when the audio comes back. A failed request costs nothing, and neither does one the client stopped waiting for. A server works on only so many recordings at once: when it is full, the voice changer, isolation and stem separation answer 503 with the code audio_tools_busy and a Retry-After of 5 seconds, before anything is held. |
| Saving a voice | POST /v1/audio/voice-design/save costs what cloning a voice costs in the AnyVoice studio, and shows in usage history as anyvoice-clone. It counts toward the studio's limit on voices per account. |

## Image tools

Six tools on their own endpoints, with the same key and balance as the rest of the API: POST /v1/images/remove-background cuts the subject out onto a transparent background; POST /v1/images/upscale enlarges a picture up to 4 times; POST /v1/images/erase removes what a mask marks and fills the place in; POST /v1/images/expand paints the picture past its edges (outpaint), to a new aspect ratio or by a number of pixels on each side; POST /v1/images/restore repairs an old photo (noise, scratches, blur); POST /v1/images/colorize colors a black-and-white photo, or turns a photo black and white or sepia. Send the picture as a file in image (multipart/form-data), or in JSON as a data URL, bare base64 or an http(s) link (also { "image_url": ... }): PNG, JPEG or WebP, up to 20 MiB and 16.8 MP. The model field may be left out: each tool has one model, listed by GET /v1/models/image-tools. The answer has the shape of /v1/images — { "created", "model", "output_format", "size", "data": [{ "b64_json" }] } — or, with response_format=binary, the picture's own bytes. Answers are synchronous: a request not answered within 115 seconds is stopped with 504 and nothing is charged.

**Remove background**

```bash
curl -sS https://anymodel.org/v1/images/remove-background \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@product.jpg \
  -F response_format=binary \
  -o product.png
```

**Upscale**

```bash
curl -sS https://anymodel.org/v1/images/upscale \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "image": "https://example.com/photo.jpg",
  "upscale_factor": 2
}' | jq -r ".data[0].b64_json" | base64 --decode > photo-2x.png
```

**Erase by mask**

```bash
curl -sS https://anymodel.org/v1/images/erase \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@room.png \
  -F mask=@mask.png \
  -F response_format=binary \
  -o room-clean.png
```

**Expand (outpaint)**

```bash
curl -sS https://anymodel.org/v1/images/expand \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@portrait.jpg \
  -F aspect_ratio=16:9 \
  -F prompt="a quiet beach at sunset" \
  -F response_format=binary \
  -o wide.png
```

**Restore and colorize an old photo**

```bash
curl -sS https://anymodel.org/v1/images/restore -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@grandma-1952.jpg -F response_format=binary -o restored.png
curl -sS https://anymodel.org/v1/images/colorize -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@restored.png -F color=color_contemporary -F response_format=binary -o colorized.png
```

| Parameter | Description |
| --- | --- |
| model | Optional on every tool: anymedia/remove-background on /v1/images/remove-background, anymedia/upscale on /v1/images/upscale, anymedia/erase on /v1/images/erase, anymedia/expand on /v1/images/expand, anymedia/restore on /v1/images/restore, anymedia/colorize on /v1/images/colorize. A model of another tool is refused with 400 naming the one this endpoint takes. |
| image | Required. The picture: a file field in multipart/form-data, or in JSON a data URL (data:image/png;base64,...), bare base64, an http(s) link, or { "image_url": ... }. PNG, JPEG or WebP, up to 20 MiB and 16.8 MP (for example 4096x4096). A picture turned by its EXIF orientation is worked on as it is seen. |
| mask (erase) | Required on erase, refused on every other tool. A picture of the same proportions as image, white (light) where to erase, black where to keep; transparency counts as black, so white strokes painted on a transparent layer work as they are. It is stretched to the picture's size. |
| upscale_factor (upscale) | Optional, more than 1 and up to 4, decimals allowed (1 would return the picture at its own size); 2 by default. The picture must be at least 256 px on each side, and the result at most 16.8 MP: a larger factor is refused with 400, naming the largest this picture allows. |
| aspect_ratio (expand) | W:H (16:9, 4:5, 1:1 …), between 1:3 and 3:1: the smallest canvas of that shape that holds the picture, the picture in its middle. The canvas can be at most 16.8 MP. |
| left, right, top, bottom (expand) | Instead of aspect_ratio: the pixels to add on each side, 0–4096 each. The expanded picture can be at most 16.8 MP, the same as an upscale's result. |
| prompt, negative_prompt, seed (expand) | Optional: what to paint in the new area and what to avoid, in English (the model reads English only), up to 2,000 characters each; seed 0–2,147,483,647 for a repeatable result. Without a prompt the model continues the picture on its own. |
| color (colorize) | Optional: color_contemporary, color_vivid, black_and_white, sepia_vintage; color_contemporary by default. |
| image (expand) | A picture with fully transparent pixels on an edge — a removed background, for one — is refused with 400 invalid_image: the model cannot expand it. Lay it on a background first. |
| output_format | Optional: png (default), jpeg or webp. remove-background takes png or webp (a JPEG has no transparency). |
| response_format | Optional, in the body or the query string: b64_json (default) — the JSON answer above; binary — the picture's bytes with its Content-Type. url is not offered: results are not stored. |
| Errors | 400 with a code for what to change before anything is charged — invalid_image, invalid_image_size, invalid_mask, mask_required, unknown_parameter (a field the tool does not read), model_not_found; 400 content_refused when the picture breaks the model's content policy; 413 image_too_large; 415 unsupported_content_type; 504 when the picture was not ready in time; 503 tool_unavailable; 503 image_tools_busy with Retry-After when the server is busy with other pictures; 503 service_unavailable with Retry-After when the tool's provider cannot serve right now; 404 model_not_found while no provider of the tool is connected; 502 image_tool_failed when the result could not be prepared, 502 result_too_large when it came out larger than 64 MiB. Nothing is charged on any of them. |

| Billing | Description |
| --- | --- |
| Price | Per picture, whatever its size: remove-background 180,000 tokens ($0.009), upscale 640,000 tokens ($0.032), erase 320,000 tokens ($0.016), expand 320,000 tokens ($0.016), restore 400,000 tokens ($0.020), colorize 400,000 tokens ($0.020). The catalog shows each as billing.unit image, base_tokens 100,000 and its coefficient.output. |
| Charge | The price is held from the balance before the call and booked only when the picture comes back. A refused, failed or timed-out request costs nothing, and neither does one the client stopped waiting for. |

## Image recognition

Three operations on their own endpoints, with the same key and balance as the rest of the API: POST /v1/images/caption describes a picture in words; POST /v1/images/detect finds the objects in it, each with a label and a box; POST /v1/images/segment returns a mask of every object in it. Send the picture as to the image tools: a file in image (multipart/form-data), or in JSON a data URL, bare base64 or an http(s) link (also { "image_url": ... }): PNG, JPEG or WebP, up to 20 MiB and 16.8 MP, at least 16 px on each side. The model field may be left out: each operation has one model, listed by GET /v1/models/image-recognition. The answer is a JSON object; boxes are in the picture's own pixels, as it is seen (its EXIF orientation applied). Answers are synchronous: a request not answered within 115 seconds is stopped with 504 and nothing is charged.

**Describe a picture**

```bash
curl -sS https://anymodel.org/v1/images/caption \
  -X POST \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
  "image": "https://example.com/photo.jpg",
  "detail": "short",
  "language": "en"
}' | jq -r ".caption"
```

**Find objects**

```bash
curl -sS https://anymodel.org/v1/images/detect \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@street.jpg \
  -F objects="car, traffic light"
```

**Answer of detect**

```json
{
  "created": 1765700000,
  "model": "anymedia/detect",
  "width": 1280,
  "height": 720,
  "objects": [
    {
      "label": "car",
      "box": {
        "xmin": 102,
        "ymin": 380,
        "xmax": 518,
        "ymax": 690
      }
    },
    {
      "label": "traffic light",
      "box": {
        "xmin": 840,
        "ymin": 40,
        "xmax": 902,
        "ymax": 210
      }
    }
  ]
}
```

**Masks of every object**

```bash
curl -sS https://anymodel.org/v1/images/segment \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -F image=@room.jpg \
  -F max_masks=5 > masks.json
jq -r ".masks[0].mask" masks.json | base64 --decode > mask-0.png
```

| Parameter | Description |
| --- | --- |
| model | Optional on every operation: anymedia/caption on /v1/images/caption, anymedia/detect on /v1/images/detect, anymedia/segment on /v1/images/segment. A model of another operation is refused with 400 naming the one this endpoint takes. |
| image | Required. The picture: a file field in multipart/form-data, or in JSON a data URL (data:image/png;base64,...), bare base64, an http(s) link, or { "image_url": ... }. PNG, JPEG or WebP, up to 20 MiB and 16.8 MP, at least 16 px on each side. |
| detail (caption) | Optional: short, normal, long — one sentence, two or three, or a detailed paragraph; normal by default. |
| language (caption) | Optional: the language of the caption, by name or code (en, ru, pt-BR, Spanish), up to 40 characters of letters, spaces and hyphens; English by default. |
| objects (detect) | Optional: what to find — names of objects, up to 20 of up to 60 characters each: in JSON an array of strings, in a form the names separated by commas. An object found is labelled with the name it was asked by (a label the model wrote that names none of them is kept as written). Without objects the model lists the distinct objects it sees, labelled in English. |
| max_objects (detect) | Optional, 1–50; 25 by default: the most prominent objects first. |
| max_masks (segment) | Optional, 1–50; 20 by default: the masks the model is surest of first. |
| Answer | caption: { "created", "model", "caption" }. detect: { "created", "model", "width", "height", "objects": [{ "label", "box": { "xmin", "ymin", "xmax", "ymax" } }] } — boxes in pixels; no confidence score: the model names what it sees; an empty list when nothing is found. segment: { "created", "model", "width", "height", "masks": [{ "score", "area", "box", "mask" }] } — mask is a PNG of the picture's size in base64, white where the object is; score — the model's confidence in the mask, 0 to 1; area — its white pixels; box — around them (null for a mask with none). Masks may overlap or nest; a picture with nothing to tell apart gets one mask of the whole picture. Masks have no labels: to name what they cover, compare their boxes with those of detect. |
| People | The models are told not to identify people: a caption describes a person by what is visible, without a name. There is no face comparison or age estimation. |
| Errors | 400 with a code for what to change before anything is charged — invalid_request (a value out of its range: detail, language, objects, max_objects, max_masks, n, response_format), image_required, invalid_image, invalid_image_size, input_url_unreachable (the picture's link could not be downloaded), unknown_parameter (a field the operation does not read), model_not_found; 413 image_too_large (the picture over 20 MiB) and image_request_too_large (the whole request); 415 unsupported_content_type; 504 when the answer was not ready in time; 502 image_tool_failed when the model answered with nothing usable; 503 model_unavailable with Retry-After when the model did not answer; 503 tool_unavailable when the operation is temporarily unavailable; 503 image_tools_busy with Retry-After when the server is busy with other pictures; 503 service_unavailable with Retry-After when the operation's provider cannot serve right now; 404 model_not_found while no provider of the operation is connected; 502 result_too_large when the masks came out larger than 64 MiB together or one over 16 MiB — ask for fewer with max_masks. Nothing is charged on any of them. |

| Billing | Description |
| --- | --- |
| Price | Per picture, whatever its size and whatever the answer holds: caption 20,000 tokens ($0.001), detect 40,000 tokens ($0.002), segment 200,000 tokens ($0.010). The catalog shows each as billing.unit image, base_tokens 100,000 and its coefficient.output. |
| Charge | The price is held from the balance before the call and booked only when the answer comes back — an empty list of objects is an answer too. A refused, failed or timed-out request costs nothing, and neither does one the client stopped waiting for. |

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

- `400` — the request itself is at fault and will fail the same way again; `message` says what to change. The `code` `output_budget_exhausted` means a reasoning model spent the whole output budget before it could answer: raise `max_tokens`, or compact a long conversation so the model has room to reply. The tokens the model did consume are charged. The `code` `client_attestation_refused` means Meta Muse (`muse/*`) refused the request: the Muse Code subscription behind those models serves only Meta's own Muse Code client, and Meta took this request for another client's — mostly an agent request with a system prompt and tools. The same request is refused again: send it to another model. Nothing is charged. The `code` `not_a_chat_model` means a chat endpoint was called with a model served only on another endpoint, such as an image or video model of a provider that has no chat models: `message` names the endpoint that serves it. Nothing is charged. The `code` `model_not_served` means the model is not served here, and sending the request again will not change that: choose another model — `GET /v1/models` lists the chat and image models, `GET /v1/models/{kind}` the others. Nothing is charged. The `code` `reference_images_unsupported` means the image model cannot use the references sent: a model that draws from the prompt alone was sent reference images or a mask (`image`, `images`, `mask`), or a model that edits was sent a mask it takes none of or more references than it takes — `message` says which. Send the request without them (or with fewer), or use a model that edits images. Nothing is charged. The `code` `reference_images_too_large` means the reference images together are over 24 MiB — the images behind links count too, once downloaded: send smaller or fewer images. Nothing is charged. The `code`s `image_url_unreachable`, `image_url_too_large`, `image_url_not_image`, `image_url_not_public` and `image_url_invalid` mean an image given as a link in a chat request could not be read: the link could not be downloaded, the file is over 10 MiB, what came back is not an image (a web page, for example), the address is private or local, or the link is not a valid URL. Use a public direct link to a PNG, JPEG, GIF or WebP file, or send the image inline as a base64 data URL. Nothing is charged. The `code` `unsupported_input_modality` means the last message carries an image, audio, a video or a document that the model cannot be given — the model does not read that kind of media, or cannot receive it through this API. It is refused rather than answered without it: `error.details.modality` names the kind (`image`, `audio`, `video`, `document`) and `error.details.reason` says which of the two (`unsupported_by_model`, `unsupported_by_transport`). Remove it, or choose a model whose `capabilities.input_modalities` in `GET /v1/models` lists it. Nothing is charged. When the model does take it but every source that can is busy at the moment, the answer is the usual `503` or `429` instead: ask again later. The `code` `unsatisfiable_response_format` means `response_format.json_schema.schema` can never be matched by any reply — an empty `enum`, `allOf` with `false`, `not: {}`; `message` names the place: fix the schema (a `type` that names no JSON type, such as `float`, constrains nothing and is not refused). Nothing is sent and nothing is charged. (A reply that does not match a valid schema is no error: it comes back with 200 and the header `X-AnyModel-Structured-Output: invalid` — see `response_format` in the text models section.)
- `401` — the key is missing, revoked or mistyped.
- `402` — the balance ran out; top it up in the cabinet. This, not `403`, is the out-of-money answer. Two `code`s are for keys of a team's employee accounts, and topping up such an account does not help; both refuse free requests too, whatever its balance is. `team_owner_debt` means the team owner has a debt: the requests of the whole team are refused until a payment of the owner repays it, then they work again by themselves. `team_member_debt` means the employee account itself has a debt that is moving to the team owner, usually within a minute: send the request again then. Nothing is charged.
- `403` — the account behind the key is not active (blocked, or the email is not confirmed yet). Its `code` reads `insufficient_quota` for OpenAI-SDK compatibility; do not map it to "top up".
- `404` — what the request names is not there; `message` says what. A path under `/v1` that is not an endpoint of this API carries the `code` `unknown_url` instead of the `model_not_found` in the table, and its `message` names the method and the path.
- `429` — slow down and retry after `Retry-After` seconds.
- `503` — more than one failure arrives with this status; `code` says which. The API never answers `502` or `504`: an upstream failure and an upstream timeout are sent as `503` with the codes `bad_gateway` and `gateway_timeout`, because the CDN in front of the API replaces the body of those two statuses with a page of its own.
- `5xx` — transient; retry with backoff. A request that produced no output is not charged, with one exception: a video job is booked once the provider accepts it, and a job that then ends without a video is reversed by a refund (see the video section). A `503` with the `code` `reference_images_unavailable` refuses an edit — reference images in `image`, `images` or a mask — while the route that takes them is down; the same model still draws from a prompt alone. An HTML error page instead of this JSON shape comes from the network edge, not from the API. One cause is on the sending side: a large request whose upload takes minutes can be cut off before the API has read it. A request with reference images uploads fastest when they are passed as links rather than as inline base64.

This is the shape on every endpoint, including the Anthropic-format `/v1/messages`; only the Gemini-compatible `/v1beta` routes answer in Google's error shape.
