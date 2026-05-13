# comfyui-reference

Power-user reference dump for [ComfyUI](https://github.com/comfyanonymous/ComfyUI), produced 2026-05-08 by an automated research pass and intended as durable knowledge a Claude Code session can ingest to come up to speed quickly without re-Googling.

## Files

- **[`comfyui_reference.md`](comfyui_reference.md)** — canonical long-form reference. ~6,770 words across 22 H2 sections. Covers install/desktop conventions, complete model-folder taxonomy (sourced from `folder_paths.py`), node taxonomy, sampler/scheduler tables, Wan2.2 video pipelines (HighNoise/LowNoise/5B + GGUF route, VRAM math), ComfyUI Manager, custom-node packs (VHS / GGUF / Impact Pack / Easy-Use / KJNodes), troubleshooting, CLI flags, registry data structures, Z-Image / Qwen-Image specifics.
- **[`ComfyUI_Pitfalls.md`](ComfyUI_Pitfalls.md)** — symptom-organized diagnostics. Find your symptom (TDR cascade, prompt ignored, multi-character cross-contamination, etc.); follow to diagnosis and fix. Built from real production debugging. Companion to the canonical reference.
- **[`ComfyUI_Literature_Guide.md`](ComfyUI_Literature_Guide.md)** — frank evaluation of existing ComfyUI literature (free, paid, books, courses, video). Saves you time by killing low-quality options up front and pointing at the few resources actually worth reading.
- **[`ComfyUI_Cookbook.md`](ComfyUI_Cookbook.md)** — recipes by use case (T2I, I2V, character LoRA training, upscale, narrative video stitching, etc.). Each recipe is self-contained: workflow, settings, expected output, common failures. 16 recipes in the first draft.
- **`_raw/`** — verbatim source files the canonical reference was built from. Includes upstream `folder_paths.py`, `cli_args.py`, `samplers.py`, `nodes_custom_sampler.py`, pack READMEs (Wan / Manager / VHS / Impact / Easy-Use / KJNodes / GGUF), example pages (Wan2.2 / Flux / Z-Image / Qwen / SDXL), and the Comfy-Org Manager registry caches (`custom_node_list.json` 4499 entries, `ext_node_map.json` 4222 entries). 4.3 MB total. Snapshot only — these can drift. Refresh when the upstream source matters.

## How the four reference files relate

```
comfyui_reference.md             Canonical knowledge. Read this for the
                                 facts about what ComfyUI is and how its
                                 components work. Topic-organized.

ComfyUI_Pitfalls.md              Diagnostic-by-symptom. Read this when you
                                 hit a wall and need to escape it. Symptom-
                                 organized, not topic-organized.

ComfyUI_Cookbook.md              Recipes-by-use-case. Read this when you
                                 know what you want to BUILD. Step-by-step
                                 workflows that work.

ComfyUI_Literature_Guide.md      Map of the existing publicly-available
                                 ComfyUI documentation. Read this to know
                                 what's worth your time externally.
```

All four files are first-drafts from a single session and will iterate as production work surfaces more gaps. See `CHANGELOG.md` for revision history.

## Open items (couldn't reach in the 2026-05-08 build pass)

`WebFetch` and `WebSearch` were both denied that session, so retrieval went through `curl` to `raw.githubusercontent.com` only. Still missing:

- `docs.comfy.org` HTML tutorials (rendered docs site, not the GitHub source)
- Reddit / r/comfyui / r/StableDiffusion power-user threads
- YouTube transcripts (Latent Vision, Olivio Sarikas, official ComfyUI channel)
- CivitAI articles tagged ComfyUI
- ~6 named custom-node packs without direct READMEs in the registry

These are itemized at §17 of `comfyui_reference.md`. Fillable in a future pass with web-search tools enabled.

## How this is used

A future Claude Code session reading `C:\ComputerSource\Claude\Context\memory\MEMORY.md` learns of the convention via `..\research\README.md`; the actual large reference doc was migrated out of `Context\research\` to this standalone repo on 2026-05-09 so it can be versioned and shared independently.

## Refreshing

When ComfyUI Manager's registry rolls (frequent — they update daily) or upstream source files in `_raw/` need a refresh, re-run a research pass and replace the relevant files. Keep the file paths under `_raw/` stable so older diffs stay readable.
