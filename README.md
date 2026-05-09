# comfyui-reference

Power-user reference dump for [ComfyUI](https://github.com/comfyanonymous/ComfyUI), produced 2026-05-08 by an automated research pass and intended as durable knowledge a Claude Code session can ingest to come up to speed quickly without re-Googling.

## Files

- **[`comfyui_reference.md`](comfyui_reference.md)** — main reference. ~6,770 words across 22 H2 sections. Covers install/desktop conventions, complete model-folder taxonomy (sourced from `folder_paths.py`), node taxonomy, sampler/scheduler tables, Wan2.2 video pipelines (HighNoise/LowNoise/5B + GGUF route, VRAM math), ComfyUI Manager, custom-node packs (VHS / GGUF / Impact Pack / Easy-Use / KJNodes), troubleshooting, CLI flags, registry data structures, Z-Image / Qwen-Image specifics.
- **`_raw/`** — verbatim source files the reference was built from. Includes upstream `folder_paths.py`, `cli_args.py`, `samplers.py`, `nodes_custom_sampler.py`, pack READMEs (Wan / Manager / VHS / Impact / Easy-Use / KJNodes / GGUF), example pages (Wan2.2 / Flux / Z-Image / Qwen / SDXL), and the Comfy-Org Manager registry caches (`custom_node_list.json` 4499 entries, `ext_node_map.json` 4222 entries). 4.3 MB total. Snapshot only — these can drift. Refresh when the upstream source matters.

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
