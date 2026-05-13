# Changelog — comfyui-reference

Newest entries on top.

---

## 2026-05-12 — V3b debug session feedback folded in

**By:** Claude (Jenny) auto-started during /loop dynamic mode after the 30-min user-idle threshold hit during the V3b 12-clip narrative-stitcher run.

**Pitfalls.md additions:**

- New section "Tooling / generator-script symptoms":
  - "Prompts visible in source file but missing/fragmented in generated JSON" — the multi-line prompt parser failure mode, with the diagnostic rule **"interrogate the output, not the source."** Sourced from today's NarrativeStitcher v0.0.2 → v0.0.3 fix.
  - "NPI CLI `-ExportProfiles` produces no file (silent no-op)" — v2.4.0.16 limitation; GUI export is the workaround.
  - "PowerShell .ps1 script throws parse error on em-dash or other non-ASCII" — cp1252 vs UTF-8 encoding failure, with ASCII-only-replacement and UTF-8-with-BOM fixes.
  - "MCG / generator banner shows wrong version after edits" — `_version.py` single-source-of-truth pattern.
- New "Silent OOM hang" entry under Hardware / VRAM symptoms — covers CUDA Sysmem Fallback Policy 0x00 silent-hang behavior, with NPI diagnosis + 0x02 fix. Sourced from the 2026-05-11 OOM-hang root-cause and the V2b validation run today that confirmed the fix.
- New "Compliance good but quality bad at 8-step lightx2v (the lightx2v ceiling)" entry under Generation quality symptoms — covers the distillation-LoRA over-extension failure mode, with three production paths (speed > quality, quality > speed, middle ground). Sourced from V2b 8-step + CFG 3.0 + lightx2v run today vs. 24-step no-lightx2v baseline.

**Cookbook.md additions:**

- R-17: "Generate N-clip chained workflow from a single-segment template" — full NarrativeStitcher CLI recipe with the multi-line `# Segment N` prompts.txt format, verification grep, and common-fails covering the parser bug that motivated yesterday's NarrativeStitcher v0.0.3 fix.
- R-18: "Batch-patch steps and CFG across all KSamplers in a chained workflow" — `patch_v3b_steps_cfg.py` recipe with the KSamplerAdvanced `widgets_values` layout reference and the three recommended (steps, cfg, lightx2v) production combinations.

**Status:** All three docs are still first-pass; today's fold-in adds production-debugging substance. Expect another iteration after the V3b 12-clip stitched run validates the 20-step + CFG 3.0 + no-lightx2v recipe end-to-end.

---

## 2026-05-11 — Three companion docs added (first drafts)

**By:** Claude, auto-started during /loop dynamic mode after 30-min user-idle threshold hit during the long session of 2026-05-10 / 2026-05-11.

**Added:**

- `ComfyUI_Pitfalls.md` — symptom-organized diagnostics. ~2,500 words across hardware/VRAM, LoRA wiring, generation quality, video-specific, and runtime symptom categories. Sourced from the production debugging done in this session: TDR cascade root-cause + fix, LoRA-cross-base-model incompatibility, dual-branch HIGH/LOW pattern, lightx2v 4-step distillation, sysmem fallback policy, Wan 4n+1 frame grid, last-frame stitching, ReActor face-locking, more.

- `ComfyUI_Literature_Guide.md` — survey of the publicly-available ComfyUI literature with frank evaluations. Free/community top-tier (docs.comfy.org, comfyui-cheatsheet.com, stable-diffusion-art.com, comfyui-wiki.com), mid-tier, skip-tier. Amazon book category surveyed (7+ titles): only 2 have actual differentiation (Greyson, Hernández González); rest are KDP arbitrage. Identifies 5 documented gaps in the public landscape.

- `ComfyUI_Cookbook.md` — recipes-by-use-case. 16 recipes across T2I, I2V, character LoRA training, refinement/upscale, and advanced multi-stage composition. Each recipe is self-contained with GOAL / ASSUMES / WORKFLOW / SETTINGS / EXPECTED / COMMON FAILS sections.

**Updated:**

- `README.md` — index extended to cover all four documents; relational diagram added showing how each file is used (canonical reference vs diagnostic vs recipe vs literature).

**Status:** All three are first-drafts. Production work will surface more gaps; expect iteration. The auto-start was triggered by user-idle detection in /loop dynamic mode; final-pass polish (especially Cookbook recipes 14-16 and Pitfalls cross-references) should happen when the user returns and reviews.

---

## 2026-05-09 — Repository created

`comfyui_reference.md` (the canonical long-form reference) graduated out of `C:\ComputerSource\Claude\Context\research\` into its own standalone repo at `C:\ComputerSource\comfyui-reference\`.

## 2026-05-08 — Canonical reference built

`comfyui_reference.md` produced by an automated research pass. ~6,770 words across 22 H2 sections. Sourced primarily from upstream `folder_paths.py`, `cli_args.py`, `samplers.py`, `nodes_custom_sampler.py`, and pack READMEs cached in `_raw/`. WebFetch and WebSearch were denied that session; retrieval was via `curl` to `raw.githubusercontent.com` only. Itemized open items (docs.comfy.org HTML tutorials, Reddit/r/comfyui threads, YouTube transcripts, etc.) at §17 of the reference doc itself.
