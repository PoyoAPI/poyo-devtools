---
name: poyo-ai-models
description: Discover, price, and execute PoYo chat, media-generation, and content-moderation models through PoYo MCP or CLI. Use when Codex needs to choose a PoYo model, inspect its input schema, run non-streaming chat, stream chat through the CLI, submit image/video/audio/3D generation or content moderation, poll a task, or report credits and failures.
---

# PoYo AI Models

Use the production Capability Catalog as the source of truth. Never invent model IDs or parameters.

## Choose the integration

1. Prefer hosted MCP at `https://api.poyo.ai/mcp`.
2. After discovery, prefer `?models=MODEL_A,MODEL_B` when a small strongly typed tool set is useful. Use `?categories=...` only for bounded exploration, and never combine both filters.
3. Use `npx -y @poyoapi/mcp` for clients that only support stdio.
4. Use `npx -y @poyoapi/cli` for chat SSE or when MCP is unavailable. On Windows shells, inline `--input '{...}'` JSON is often broken by quoting; pass schema fields as flags such as `--prompt "..." --resolution 1K`, or write the JSON to a file and use `--input-file`.
5. Mark Skill executions with `_request_source: "skill"` in MCP or `--request-source skill` in CLI.

Keep `POYO_API_KEY` in the environment or system keyring. Never put it in prompts, query strings, committed files, or retained shell history. If the CLI reports an invalid key, run `npx -y @poyoapi/cli auth status`: an environment `POYO_API_KEY` takes priority over the key saved by `auth login`.

Inspect `tools/list` on the selected connection before calling a tool. A filtered connection exposes model-specific tools and `poyo_check_job`; generic execution tools such as `poyo_submit_job` are available on the unfiltered `/mcp` connection. The same rule applies to stdio `--models` and `--categories` filters.

## Execute

1. Restate the desired modality, model constraints, inputs, output requirements, and budget.
2. Search the catalog and inspect the selected model's schema and pricing.
3. Validate every input against that schema.
4. For chat, use the model-specific tool on a filtered connection or `poyo_chat` on the unfiltered connection; use CLI `poyo chat MODEL --stream` only when incremental output is required.
5. For generation or moderation on a filtered connection, call the model-specific tool with `_wait_seconds: 0` for video, 3D, music, or other long work. On the unfiltered connection, use `poyo_submit_job` for long work or `poyo_run_model` for short generation. Never call a generic execution tool that is absent from `tools/list`.
6. Treat queued and running as incomplete. Poll with `poyo_check_job` until succeeded or failed.
7. Report model ID, final status, credits, output URLs or structured output, and any partial or failed result.

Read the generated reference matching the requested category when it exists in `references/`.

For Flux 3 Klein generation or editing, also read `references/flux-3-klein.md` for reference images, resolution tiers, exact pixel sizes, and safety checking. For Flux 3 Max, read `references/flux-3-max.md` to select text, starting/ending-image, or positioned-keyframe video generation. Submit only user-selected fields; do not inject defaults.

For Omni Moderation, read `references/moderation.md`. Reviews run in the background and cost 0 credits. Provide a non-empty `prompt`, one HTTPS image URL in `image_urls`, or both. `image_urls` remains an array with at most one image; submit additional images as separate tasks. Base64 and data URLs are unsupported. On filtered MCP, use `poyo_omni_moderation_latest` with `_wait_seconds: 0`, then poll `poyo_check_job`. On unfiltered MCP, use `poyo_run_model` for short waits or `poyo_submit_job` with optional top-level `callback_url`. For CLI polling, use `poyo run omni-moderation-latest --prompt "Text to review" --format json --request-source skill`; for callbacks, use `poyo submit omni-moderation-latest --prompt "Text to review" --callback-url "https://example.com/moderation-callback" --format json --request-source skill`. Keep `callback_url` outside model input; filtered tools and `poyo_run_model` continue through polling. Keep the single image URL inside the `image_urls` array. Read the complete OpenAI moderation response from `output`; a flagged result is a successful review. Report category flags and scores. Streaming is unsupported.

For every Suno model or workflow, also read `references/suno.md` before validating inputs or submitting a task.

For GPT Image 2.5 Flare or Sunburst, also read `references/gpt-image-2-5.md` for single-image inputs, aspect-ratio versus exact-pixel sizes, and mask editing examples.

For GPT Image 2.6 Fixed, also read `references/gpt-image-2-6-fixed.md` for `version` selection, aspect-ratio sizes, and fixed `1K` per-image pricing.

For H3 Max, read `references/h3-max.md` for mode selection, reference limits, and server-calculated reference charges. Check live availability before submitting. Both H3 models accept the optional boolean `enable_safety_checker` (default `true`); use `--enable-safety-checker false` in CLI or `enable_safety_checker: false` in MCP to disable it when requested. Omit it unless the user selects a value.

For `h3-max-turbo`, omit `image_urls` or pass `[]` for text-to-video; one image sets the first frame, and two set the first and last frames. Omit `aspect_ratio` when using images. Only `prompt`, `duration`, `resolution`, `aspect_ratio`, `image_urls`, and `enable_safety_checker` are supported; reference media, seed, custom audio, and prompt-expansion controls are unavailable. Always describe the model before submitting.

For Qwen Image 2.1, also read `references/qwen-image-2-1.md` for reference images, transparent backgrounds, and mask editing constraints.

For Seedream 5.0 Flash, also read `references/seedream-5-0-flash.md` for text generation, editing references, and the `size` versus `resolution` mapping.

For Seedream 5.5 or Seedream 5.5 Layerize, read `references/seedream-5-5.md`. `seedream-5.5` generates or edits one image with up to 10 references and supports transparent PNG backgrounds; `seedream-5.5-layerize` splits exactly one image into a base image and transparent PNG layers, and settles credits by the images actually returned.

For MiniMax H3 Image, read `references/minimax-h3-image.md` for `<Picture N>` reference tags, aspect-ratio versus custom `WIDTHxHEIGHT` sizes, and custom-size billing tiers.

For MAI Image 2.6 or MAI Image 2.6 Flash, read `references/mai-image-2-6.md` for text-to-image sizes, reference-image editing at about 1 megapixel, web search grounding, and token billing.

For MAI Image 2.7 or MAI Image 2.7 Flash, read `references/mai-image-2-7.md` for aspect-ratio and custom sizes up to 4,194,304 pixels, editing and composition with up to 5 references, transparent PNG or WebP backgrounds, and token billing.

For Kling Image 4.0 or Kling Image 4.0 Long Image, read `references/kling-4-0-image.md`. `kling-4.0-image` generates or edits images at 2K, 4K, or 8K with up to 10 references and elements, and image series of 2–10 images; `kling-4.0-long-image` designs a full webpage or ecommerce detail page as one tall image. Send `kling_elements` through JSON or CLI `--input-file`.

In CLI flags, pass several array values as one comma-separated argument, for example `--image-urls https://example.com/a.png,https://example.com/b.png`, or use `--input-file`.

For Nano Banana 2.1, also read `references/nano-banana-2-1.md` for its shared image parameters and single model ID for generation and editing.

For Ideogram V4.5 generation or editing, read `references/ideogram-v4-5.md` for primary images, references, mask limits, and precision-dependent sizes.

For Ideogram Vector 1.0, read `references/ideogram-vector-1.0.md`. Use `ideogram-vector-1.0/text-to-vector` for prompt generation; its `image_urls` are optional reference images. Use `ideogram-vector-1.0/image-to-vector` when `image_urls` contains exactly one image to convert.

For ElevenLabs V4, V4 Turbo, or Gemini 3.8 speech, read `references/speech-v4-gemini-3-8.md` for original audio formats and mutually exclusive transcript/dialogue inputs. Send structured dialogue arrays through JSON or CLI `--input-file`.

For Meshy 7.1, read `references/meshy-7-1.md` for text/image/multi-image selection, topology limits, and rigging requirements. Omit optional values unless the user chooses them.

For PixVerse V6 Max, read `references/pixverse-v6-max.md` for text-to-video and single-image modes. Submit only user-selected fields, and do not send `aspect_ratio` with an image.

For Gemini Omni 1.2 Flash, read `references/gemini-omni-1-2-flash.md` for automatic text, first/last-frame, reference, or editing mode selection and per-mode field limits. Submit only user-selected values and let the server probe video durations.

For Vidu Q4, read `references/vidu-q4.md` for starting-frame and reference-image modes; images are required, and reference audio must accompany reference images. For OmniHuman 2.0, read `references/omnihuman-2-0.md` for image/audio inputs and final output-duration billing. Supply only user-selected fields; omit seed and internal timing or billing fields.

For Kling 4.0, read `references/kling-4-0.md` for automatic text, image, reference, or editing mode selection, positional subjects, and multi-shot inputs. Send complex arrays through JSON or CLI `--input-file`; submit only user-selected values and let the server probe video durations.

For Kling 4.0 Flash, read `references/kling-4-0-flash.md` for the same automatic mode selection at 720p with 3–20 second output, one starting frame, no `multi_prompt`, and editing that also accepts reference and subject videos. Submit only user-selected values and let the server probe video durations.

For Seedance 2.5 Flash, read `references/seedance-2-5-flash.md` for automatic text, first/last-frame, or multimodal reference mode selection at 480p or 720p with 4–30 second output, `@Image1`/`@Video1`/`@Audio1` roles, and per-second billing that adds reference video seconds. Submit only user-selected values and let the server check reference durations.

For HeyGen Avatar 6 or HeyGen Avatar 6 Turbo, read `references/heygen-avatar-6.md` for photo, reference video, and public avatar modes selected by the supplied inputs, audio or text speech with the 102 listed voices, and per-second billing. Submit only user-selected values and let the server check audio and video durations.

## Guardrails

- Check account credits before expensive or repeated generation.
- Do not automatically resubmit a paid request after a timeout or transport failure; first determine whether a task was created.
- Do not claim completion while a task is queued or running.
- Do not pass `stream: true` to MCP chat; MCP returns one complete tool result.
- Preserve task IDs so interrupted work can resume without resubmission.
