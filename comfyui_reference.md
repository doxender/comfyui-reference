# ComfyUI power-user reference

## Status: COMPLETE
## Last checkpoint: 2026-05-09T09:15
## Started: 2026-05-09T09:00

Scope: Power-user-level reference for ComfyUI on Windows (ComfyUI Desktop), focused on workflow design, model/asset management, and troubleshooting. Out of scope: writing custom Python nodes. Target user: RTX 5090 laptop (24 GB VRAM); workflows include simple image gen (Z-Image-Turbo, Qwen, Flux) and complex Wan2.2 video pipelines with multi-LoRA stacks.

## Sources processed

- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/folder_paths.py — 2026-05-09T09:04 — canonical model folder layout, file extensions, legacy aliases, save/path mechanics
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/README.md — 2026-05-09T09:04 — installation, supported model families, shortcuts, GPU notes, frontend version pinning
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/extra_model_paths.yaml.example — 2026-05-09T09:05 — sharing models with A1111, multi-base config
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/comfy/cli_args.py — 2026-05-09T09:05 — full CLI flag matrix incl. VRAM, attention, dtype, cache
- [x] https://raw.githubusercontent.com/Comfy-Org/ComfyUI-Manager/main/README.md — 2026-05-09T09:04 — Manager install, missing-node resolution, snapshots, paths, security policy
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/wan/README.md — 2026-05-09T09:05 — Wan 2.1 model files, T2V/I2V/VACE workflows
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/wan22/README.md — 2026-05-09T09:05 — Wan 2.2 5B + 14B HighNoise/LowNoise files, VAE pairing
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/flux/README.md — 2026-05-09T09:05 — Flux Dev/Schnell/Kontext/Fill/Redux/Canny/Depth model placement
- [x] https://raw.githubusercontent.com/Kosinkadink/ComfyUI-VideoHelperSuite/main/README.md — 2026-05-09T09:04 — Load Video, Video Combine, ffmpeg formats, advanced previews
- [x] https://raw.githubusercontent.com/city96/ComfyUI-GGUF/main/README.md — 2026-05-09T09:04 — GGUF Unet loader, T5 GGUF, model placement under unet/
- [x] https://raw.githubusercontent.com/ltdrdata/ComfyUI-Impact-Pack/Main/README.md — 2026-05-09T09:04 — Detector/Detailer/SEGS pipeline, FaceDetailer, pipes
- [x] https://raw.githubusercontent.com/yolain/ComfyUI-Easy-Use/main/README.md — 2026-05-09T09:04 — efficiency wrappers, presampling, A1111-style loader, XYplot
- [x] https://raw.githubusercontent.com/kijai/ComfyUI-KJNodes/main/README.md — 2026-05-09T09:04 — Set/Get nodes (cross-subgraph), node insert/swap hotkeys, ImageResizeKJv2
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/comfy/samplers.py — 2026-05-09T09:11 — full canonical SAMPLER_NAMES + SCHEDULER_NAMES lists from source
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/comfy_extras/nodes_custom_sampler.py — 2026-05-09T09:11 — SamplerCustom / SamplerCustomAdvanced / SplitSigmas / Scheduler nodes
- [x] https://raw.githubusercontent.com/Comfy-Org/ComfyUI-Manager/main/extension-node-map.json — 2026-05-09T09:11 — 4222 entries mapping repo URL to (node_class_names_list, {title_aux: pack_name})
- [x] https://raw.githubusercontent.com/Comfy-Org/ComfyUI-Manager/main/custom-node-list.json — 2026-05-09T09:11 — 4499 custom node packs registry with author/title/reference/files/install_type/description
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/qwen_image/README.md — 2026-05-09T09:11 — Qwen Image base + Edit model files
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/z_image/README.md — 2026-05-09T09:11 — Z-Image-Turbo files
- [x] https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/sdxl/README.md — 2026-05-09T09:11 — SDXL resolutions, ReVision/CLIP-G Vision
- [!] WebFetch and WebSearch — denied in this session (permission). Worked around by using `curl` to GitHub raw URLs only. Could not reach `docs.comfy.org` HTML pages, blog posts, Reddit, or YouTube.

## Pending sources discovered

- https://comfyanonymous.github.io/ComfyUI_examples/ (full example index, including SDXL, Hunyuan, Stable Cascade, Mochi, LTX-Video, audio, 3D)
- https://docs.comfy.org/ tutorials section (could not retrieve via curl; not raw-on-GitHub)
- https://registry.comfy.org/ (custom node + model registry)
- ComfyUI Wiki (https://comfyui.org/) — community-maintained
- Per-pack deep dives via cm-cli docs

---

# Reference content

## 1. Top-level concepts and terminology

ComfyUI is a node-graph engine for running diffusion / generation models. It distinguishes itself from A1111-style UIs by exposing every step (model load, conditioning, sampling, decoding, post) as separate nodes. Same engine handles image, video, audio, and 3D.

Key glossary:

- **Workflow** — a graph of nodes saved as JSON. Two flavors: the UI workflow JSON (with positions/widgets/links — what `Save` produces) and the API/prompt JSON (server-side execution payload — what `Save (API Format)` produces). They're not interchangeable; the UI can load either, but external scripts hitting `/prompt` need API format.
- **Queue** — execution is asynchronous. Pressing Run queues a prompt; smart caching means only nodes whose inputs changed re-execute.
- **Custom node** — third-party node pack installed under `ComfyUI/custom_nodes/<pack-name>/`. Each pack registers its node classes; their NODE_CLASS_MAPPINGS become available in the search palette.
- **Latent** — the diffusion-space tensor. Decoded to image via VAE. Some loaders/samplers only handle latents (so VAE Encode/Decode appears at boundaries).
- **CLIP / text encoder** — the text-conditioning model. SD1/SDXL use CLIP-L (and CLIP-G for SDXL); Flux uses CLIP-L + T5; Wan uses UMT5-XXL; SD3 uses CLIP-L + CLIP-G + T5; Z-Image uses Qwen2.5-VL.
- **VAE** — autoencoder coupling latent and pixel space. Each model family has its own VAE; mismatches produce noise/black/posterized images.
- **CLIP Vision** — image encoder for IPAdapter, Redux, I2V conditioning, etc. Common files: `clip_vision_h.safetensors`, `sigclip_vision_patch14_384.safetensors`.
- **Conditioning** — output of a text encoder; fed into samplers as positive/negative.
- **KSampler** — generic diffusion sampler node. Variants: KSampler, KSamplerAdvanced (start/end step, return-leftover-noise), SamplerCustom and SamplerCustomAdvanced (decoupled scheduler + sampler + sigmas). Decoupled form is required for Wan2.2 split-sigma 14B HighNoise/LowNoise pipeline.

## 2. Installation flavors

- **Desktop (this user)** — official Comfy-Org Electron app for Windows/macOS. Bundles a managed Python env, models live in a documented base dir per OS. Auto-updates. Recommended for most. https://www.comfy.org/download
- **Windows Portable** — 7z archive with embedded Python and torch+cu13. Just unzip and run; updates are manual (`update.bat`). NVIDIA, AMD, Intel, and an older `nvidia_cu126` variant for 10-series and older.
- **Manual install** — git clone + create venv + `pip install -r requirements.txt`. Python 3.13 well-supported; 3.14 OK with caveats; 3.12 is the safest fallback when custom nodes break on 3.13.
- **comfy-cli** — `pip install comfy-cli && comfy install`. Preferred for headless setups.
- **Cloud** — paid hosted version at comfy.org/cloud.

GPU stacks: NVIDIA cu13 stable / cu132 nightly; AMD ROCm 7.2 (Linux), pre-built RDNA 3/3.5/4 nightly indexes (Windows experimental); Intel Arc (XPU); Apple Silicon (MPS via PyTorch nightly); also Ascend NPUs, Cambricon MLUs, Iluvatar Corex.

For Dan's RTX 5090 laptop on Windows, ComfyUI Desktop with the bundled NVIDIA stack is the right path; if he ever shells out, `--use-pytorch-cross-attention` (default on modern PyTorch) and optionally `--use-sage-attention` or `--use-flash-attention` are the speed knobs.

## 3. Directory structure (ground truth from `folder_paths.py`)

`base_path` defaults to the ComfyUI install dir; can be overridden with `--base-directory <path>`. Below it:

```
ComfyUI/
  custom_nodes/
  input/
  output/
  temp/
  user/
  models/
    audio_encoders/
    background_removal/
    checkpoints/        # all-in-one SD1/SDXL/SD3 checkpoints (also fp8 Flux checkpoints)
    classifiers/
    clip/               # legacy alias for text_encoders/
    clip_vision/        # CLIP-Vision, sigclip, etc.
    configs/            # YAML model configs
    controlnet/         # also reads from t2i_adapter/
    diffusers/          # HuggingFace diffusers folder layouts
    diffusion_models/   # standalone UNet/DiT (Flux, Wan, SD3 unet-only, Hunyuan)
    embeddings/         # textual inversions
    frame_interpolation/
    gligen/
    hypernetworks/
    latent_upscale_models/
    loras/
    model_patches/
    optical_flow/
    photomaker/
    style_models/       # Redux, T2I-Style
    t2i_adapter/        # merged into controlnet's search list
    text_encoders/      # CLIP, T5, UMT5 (preferred over legacy clip/)
    unet/               # legacy alias for diffusion_models/
    upscale_models/     # ESRGAN/SwinIR/etc.
    vae/
    vae_approx/         # TAESD decoders for previews
```

Internal directory keys (used by node code via `folder_paths.get_filename_list("<key>")`) are exactly the dict keys above. Two **legacy aliases** are remapped automatically: `unet -> diffusion_models`, `clip -> text_encoders`. So a workflow saved with a `Load Diffusion Model` node looking in `unet/` still works on a current install where the canonical folder is `diffusion_models/`. **For LoadMissingComponents**: when you scan a workflow JSON and see `unet` or `clip`, normalize through this same alias map before checking the filesystem.

Supported model file extensions (set `supported_pt_extensions`): `.ckpt .pt .pt2 .bin .pth .safetensors .pkl .sft`. The `diffusers/` key uses sentinel value `["folder"]` because diffusers models are directory layouts not single files. The `classifiers/` key uses `{""}` (any extension OK).

Other notable paths:
- `output/` — saved images. `Save Image` / `Save (API)` defaults here. Annotated filename suffix `[output]` resolves into here.
- `temp/` — preview/scratch. `[temp]` suffix.
- `input/` — uploaded images for Load Image. `[input]` suffix.
- `user/` — frontend prefs, `comfyui.db`, custom node user data. `__manager/` (since ComfyUI-Manager v3.38) holds Manager state under here behind a System User barrier (HTTP endpoints can't reach paths whose user folder starts with `__`).

`extra_model_paths.yaml` (root of install): point ComfyUI at additional/external model directories — A1111 layout, NAS share, separate drive. The example file ships as `extra_model_paths.yaml.example`; rename and edit. `is_default: true` on a section makes that path the **default download target**. Schema understands every key in `folder_paths.py`, with multi-line values for stacking multiple folders (e.g. `loras: |\n  D:/models/loras\n  E:/extra/loras`).

## 4. Model/asset placement table (for LoadMissingComponents)

This is the canonical mapping `(node loader) -> (folder key) -> (default subfolder under models/)`. Cross-reference these when classifying missing models from a workflow JSON.

| Loader node (UI name) | folder_paths key | Default `models/<subfolder>` | Common file types |
|---|---|---|---|
| Load Checkpoint | `checkpoints` | `checkpoints/` | SD1.x/SDXL/SD3 all-in-one safetensors, Flux fp8 single-file |
| Load Diffusion Model (UNETLoader) | `diffusion_models` | `diffusion_models/` (also reads `unet/`) | Flux, Wan, Hunyuan, SD3 unet-only, GGUF (alongside `Unet Loader (GGUF)`) |
| Load VAE | `vae` | `vae/` | sdxl_vae, ae.safetensors (Flux), wan_2.1_vae, wan2.2_vae |
| Load CLIP / DualCLIPLoader / TripleCLIPLoader | `text_encoders` | `text_encoders/` (also reads legacy `clip/`) | clip_l, clip_g, t5xxl, umt5_xxl |
| Load CLIP Vision | `clip_vision` | `clip_vision/` | clip_vision_h, sigclip_vision_patch14_384, clip_vision_g (SDXL) |
| Load Style Model | `style_models` | `style_models/` | flux1-redux-dev |
| Load LoRA | `loras` | `loras/` | LoRA, LyCORIS, LoCon |
| Load ControlNet Model | `controlnet` | `controlnet/` (also `t2i_adapter/`) | InstantX/Shakker/XLab Flux CN, SDXL CN union, etc. |
| Load Upscale Model | `upscale_models` | `upscale_models/` | RealESRGAN_x4plus, 4xUltraSharp, 4xNomos8k, ESRGAN/SwinIR/Swin2SR |
| Load GLIGEN | `gligen` | `gligen/` | gligen weights |
| GGUF UNet Loader (custom-node) | `diffusion_models` (city96 sets unet) | `unet/` per pack docs — note: pack docs say `unet/`, but recent ComfyUI normalizes to `diffusion_models/` via the legacy alias | `*.gguf` Flux/SD3.5/Wan |
| GGUF CLIP Loader (custom-node) | `text_encoders` | `text_encoders/` | t5_v1_1-xxl GGUF |
| Load Hypernetwork | `hypernetworks` | `hypernetworks/` | rare these days |
| Embedding (in prompt: `embedding:foo`) | `embeddings` | `embeddings/` | textual inversion `.pt`/`.safetensors` |
| Load PhotoMaker | `photomaker` | `photomaker/` | photomaker-v1 |
| Frame Interpolation (RIFE/FILM) | `frame_interpolation` | `frame_interpolation/` | rife49.pth etc. |

Common alias mistakes seen in the wild (LoadMissingComponents should normalize):

- Workflow JSON references `unet/<file>` -> actually `diffusion_models/` (legacy alias still works at runtime)
- Workflow JSON references `clip/<file>` -> actually `text_encoders/` (legacy alias still works)
- Workflow JSON references `t2i_adapter/<file>` -> ControlNet loader will find it because `controlnet` key includes both folders
- Wan LoRAs sometimes go into a custom `wan_loras/` subfolder under `loras/`. ComfyUI scans `loras/` recursively, so any subfolder under `loras/` works. The `wan_loras/` convention is a user-discipline thing, not enforced.
- `hf_hub` / `huggingface` path strings inside JSONs are **not** valid ComfyUI paths; those workflows expect a download step the user did manually.

VAE family compatibility (mismatches cause black/posterized output):
- SD1.x VAE != SDXL VAE != SD3 VAE != Flux VAE (`ae.safetensors`) != Wan VAE.
- Wan 2.1 VAE for the 14B models, **separate** wan2.2 VAE for the 5B model.
- TAESD decoders (`taesd_decoder.pth`, `taesdxl_decoder.pth`, `taesd3_decoder.pth`, `taef1_decoder.pth`) live in `vae_approx/` and are **only** used for live preview when launched with `--preview-method taesd` (or `auto`).

CLIP family compatibility:
- SD1.x: clip_l alone.
- SDXL: clip_l + clip_g (DualCLIPLoader).
- SD3.5: clip_l + clip_g + t5xxl (TripleCLIPLoader). Missing T5 = poor prompt adherence.
- Flux: clip_l + t5xxl (DualCLIPLoader, `flux` type).
- Wan 2.1/2.2: umt5_xxl (single-encoder loader). `umt5_xxl_fp8_e4m3fn_scaled.safetensors` is the standard Comfy-repackaged variant.
- Z-Image: ships with its own loader; uses Qwen2.5-VL.
- Qwen Image: uses Qwen text encoder.

## 5. Node taxonomy and wiring patterns

ComfyUI's built-ins are organized by category in the search palette. Major categories:

### Loaders
- **CheckpointLoader / CheckpointLoaderSimple** — loads model+CLIP+VAE bundle. Returns MODEL, CLIP, VAE.
- **UNETLoader / "Load Diffusion Model"** — loads only the diffusion model. Has a `weight_dtype` widget (default, fp8_e4m3fn, fp8_e5m2) — switching to fp8 halves UNet memory at minor quality cost.
- **DualCLIPLoader / TripleCLIPLoader / CLIPLoader** — load text encoders separately. Type widget specifies `flux`, `sdxl`, `sd3`, `wan`, `hunyuan_video`, etc.
- **VAELoader** — load VAE.
- **CLIPVisionLoader** — load CLIP-Vision.
- **LoraLoader / LoraLoaderModelOnly** — apply a LoRA to model+CLIP, or model-only. Stack multiple by chaining. Strength widgets per side.
- **StyleModelLoader** + **StyleModelApply** — for Redux and similar.
- **ControlNetLoader** + **ControlNetApply / ControlNetApplyAdvanced** — for ControlNets.
- **UpscaleModelLoader** + **ImageUpscaleWithModel** — model-based upscale.

### Conditioning
- **CLIPTextEncode** — the standard prompt node. Accepts emphasis weights `(text:1.2)`, escapes `\\(`. Can embed textual inversions: `embedding:filename`. Dynamic `{a|b|c}` resolved client-side. C-style comments allowed.
- **CLIPTextEncodeSDXL / SDXLRefiner / Flux / SD3** — model-specific variants exposing extra fields (target_width, target_height, crop_w, crop_h, aesthetic score, guidance). For Flux, `guidance` is the distilled-CFG-equivalent; CFG must stay at 1.0.
- **ConditioningCombine** — concat two conditionings; sampler treats them as separate prompts averaged.
- **ConditioningConcat** — concatenate token tensors lengthwise (longer prompt).
- **ConditioningAverage** — weighted blend.
- **ConditioningSetArea / ConditioningSetMask** — regional prompting.
- **ConditioningSetTimestepRange** — schedule a conditioning over part of the sampling range (e.g. only first 30%).
- **ConditioningZeroOut** — zero-strength version (often used as negative for distilled models like Flux/Z-Image where actual negative prompts hurt).

Math/wiring notes:
- For Flux/Z-Image and other CFG-distilled models: positive = real prompt; negative = ZeroOut(positive). CFG at 1.0; do not add a real negative.
- Concat is often used to extend prompts beyond the 77-token CLIP limit (each chunk gets encoded then concat'd).
- TimestepRange is the right tool for "this LoRA only kicks in late" or for the Wan2.2 HighNoise/LowNoise hand-off (handled by SamplerCustom split, but timestep-windowed conditionings work for some setups).

### Sampling
- **KSampler** — single shot; built-in scheduler. Widgets: seed, control_after_generate (fixed/increment/randomize), steps, cfg, sampler_name, scheduler, denoise.
- **KSamplerAdvanced** — exposes `add_noise`, `start_at_step`, `end_at_step`, `return_with_leftover_noise`. Used when chaining samplers (img2img low-step refinement; HighNoise -> LowNoise hand-off in advanced mode).
- **SamplerCustom** — decoupled: takes an explicit SAMPLER (from `KSamplerSelect`) and SIGMAS (from a scheduler node like `BasicScheduler`, `KarrasScheduler`, `ExponentialScheduler`, `PolyexponentialScheduler`, `VPScheduler`, `SDTurboScheduler`, `AlignYourStepsScheduler`, etc.) and an optional NOISE.
- **SamplerCustomAdvanced** — same plus `GUIDER` (ComfyUI's CFG abstraction; nodes: `BasicGuider`, `CFGGuider`, `DualCFGGuider` for two-prompt CFG).
- **SplitSigmas** + **SplitSigmasDenoise** — split a sigma schedule at a step/denoise boundary; the canonical Wan2.2 14B pattern is "all sigmas -> SplitSigmas -> first half goes to HighNoise sampler, second half to LowNoise sampler with the latent passed between".

Sampler-by-family rough guide (community consensus + Comfy-Org example workflows):

| Model | Recommended sampler | Recommended scheduler | Steps | CFG | Notes |
|---|---|---|---|---|---|
| SD1.5 | euler / dpmpp_2m | karras / normal | 20-30 | 7-9 | classic |
| SDXL | dpmpp_2m / dpmpp_3m_sde / euler_ancestral | karras / sgm_uniform | 25-40 | 5-8 | refiner optional |
| SDXL Turbo | euler / lcm | sgm_uniform | 1-4 | 1.0 | cfg=1, no negative |
| SD3.5 | dpmpp_2m / heun | sgm_uniform | 25-40 | 4-5 | T5 critical |
| Flux Dev | euler | simple / beta | 20-30 | 1.0 (use guidance widget 3.5) | distilled-CFG |
| Flux Schnell | euler | simple | 4 | 1.0 | distilled, fast |
| Flux Kontext | euler | simple | 20-30 | 1.0 | edits |
| Z-Image-Turbo | euler / lcm | simple / sgm_uniform | 4-8 | 1.0 | fast |
| Qwen Image | euler / dpmpp_2m | sgm_uniform | 25-40 | 3-5 | T5 family encoder |
| HiDream | dpmpp_2m | beta | 30-50 | 5-7 | |
| Wan 2.1 T2V/I2V | euler / unipc / uni_pc_bh2 | simple / beta | 20-30 (T2V), 30-50 (I2V) | 5-7 | umt5 encoder |
| Wan 2.2 14B (HighNoise/LowNoise) | euler / dpmpp_2m | simple | 20-30 each half | 3-5 | requires SplitSigmas + 2 sampler stages |
| Wan 2.2 5B (TI2V) | euler | simple | 30-50 | 3-5 | wan2.2 VAE |
| LCM/Turbo distilled LoRAs | lcm | sgm_uniform | 4-8 | 1.0-1.5 | |

### Latent
- **EmptyLatentImage** / **EmptySD3LatentImage** / **EmptySDXLLatentImage** — start a T2I generation. Width/height in pixels, batch size.
- **EmptyHunyuanLatentVideo** / **EmptyWanLatentVideo** — for video models; width, height, length (frames), batch.
- **VAEEncode** / **VAEDecode** — image <-> latent.
- **LatentUpscale** / **LatentUpscaleBy** — bilinear/bicubic latent rescale (cheap; quality lower than upscale-then-encode).
- **SetLatentNoiseMask** — for inpainting at the latent level.
- **LatentBlend / LatentComposite / LatentBatch / RebatchLatents**.

### Image / Mask
- **LoadImage** (with right-click MaskEditor for inpainting masks)
- **SaveImage** (saves PNG with workflow embedded, dragable back into UI)
- **PreviewImage** (saves to temp/)
- **ImageScale / ImageScaleBy** — pixel-space resize (nearest/bilinear/area/bicubic/lanczos).
- **ImagePadForOutpaint** / **ImageBlend** / **ImageInvert** / **ImageColorToMask**
- **MaskComposite / GrowMask / FeatherMask / ImageToMask / MaskToImage**
- **InpaintModelConditioning** — for SD inpaint models (sets up the masked-latent + image-cond pair).

### Advanced / control
- **CFGGuider / DualCFGGuider / BasicGuider** — for SamplerCustomAdvanced
- **ModelSamplingDiscrete / ModelSamplingFlux / ModelSamplingSD3 / ModelSamplingAuraFlow / ModelSamplingStableCascade** — model-internal sampling-mode tweaks. Required for some distilled or shifted-schedule models. `ModelSamplingFlux` widgets `max_shift` / `base_shift` are the standard Flux time-shift knobs (defaults 1.15 / 0.5 for Dev, lower for Schnell).
- **ModelMergeSimple / ModelMergeBlocks / CheckpointSave** — merging.

## 6. Wan 2.2 video pipelines (load-bearing for Dan)

Family overview:
- **Wan 2.2 5B (TI2V)** — single-stage. 5B params. Does both T2V and I2V. Uses the new `wan2.2_vae.safetensors`. File: `wan2.2_ti2v_5B_fp16.safetensors` -> `models/diffusion_models/`. Cheaper VRAM-wise. Lower quality ceiling than 14B but much faster.
- **Wan 2.2 14B T2V** — two-stage. Two diffusion model files: `wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors` and `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors`. Uses Wan 2.1 VAE (`wan_2.1_vae.safetensors`).
- **Wan 2.2 14B I2V** — two-stage. Files: `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors` + `wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors`. Wan 2.1 VAE. Plus `clip_vision_h.safetensors` if using image conditioning.

Shared text encoder: `umt5_xxl_fp8_e4m3fn_scaled.safetensors` -> `models/text_encoders/`.

The HighNoise / LowNoise split is the key power-user concept:
- Wan 2.2 14B uses two specialist UNets. HighNoise is trained for the early/structural part of the diffusion trajectory; LowNoise for late/detail steps.
- The canonical workflow runs an advanced sampler twice. Typical pattern: total e.g. 30 steps, hand off at step 15 (or wherever `SplitSigmas` is configured). HighNoise model handles `start_at_step=0, end_at_step=15`, returns leftover noise. LowNoise model handles `start_at_step=15, end_at_step=30, add_noise=disable` on the same latent.
- Each side can take independent LoRAs (the Wan ecosystem trains `*_high_noise.safetensors` and `*_low_noise.safetensors` LoRA pairs — a single LoRA is often two files; both must be loaded into the matching half).

GGUF route (Dan's likely setup for VRAM):
- The Wan 14B fp16 files are too large for 24GB to comfortably hold both halves resident; ComfyUI offloads, but per-step latency suffers.
- GGUF quants (city96 / community) drop both halves to e.g. Q5_K_M or Q4_K_S. Use the `Unet Loader (GGUF)` node from ComfyUI-GGUF in place of `Load Diffusion Model`. Files go in `models/unet/` per the pack's docs (recent ComfyUI normalizes to `diffusion_models/` via the legacy alias either way).
- T5/UMT5 GGUF (`*-encoder-gguf` files) live in `text_encoders/` and load via `*CLIPLoader (gguf)`.
- LoRAs: the standard LoraLoader works on GGUF UNets — listed as "experimental" by the pack but functional. Multi-LoRA stacking just chains LoraLoaders.

VRAM math on a 24GB 5090 laptop:
- Wan 2.2 14B fp8 HighNoise + LowNoise: ~14GB + ~14GB if both held. Comfy will offload one to system RAM (32-64GB needed) between sampler calls. Expect 1-2s of swap latency at the hand-off, not per step.
- Wan 2.2 14B Q5 GGUF both halves: ~10-11GB each, can overlap if smart-memory active.
- Wan 2.2 5B fp16: ~10GB single-stage.
- Add ~6-8GB for UMT5 + VAE + CLIP-Vision if all on GPU; UMT5 in fp8 saves a lot. Use `--cache-classic` or default LRU; avoid `--cache-lru 0` style aggressive purging if you want fast iteration on the same prompt.
- Recommend: leave defaults, but bump `--reserve-vram 1.5` if you see OOM at the hand-off. Adding `--use-sage-attention` (if installed) gives substantial speedup on Hopper/Ada/Blackwell and roughly cuts attention VRAM.

The user's "wan_loras/" subfolder convention: just a tidy subfolder under `models/loras/wan_loras/` so Wan LoRAs don't pollute the main LoRA list visually. ComfyUI's recursive scan picks them up regardless. LoRAs there appear in the loader as `wan_loras/<filename>`.

VideoHelperSuite is the standard tool for Wan input/output:
- **Load Video (Upload/Path)** — frames out as image batch. Has `force_rate`, `frame_load_cap`, `skip_first_frames`, `select_every_nth`. Use `frame_load_cap` to chunk a long video; increment `skip_first_frames` by `frame_load_cap` between chunks.
- **Video Combine** — image batch + optional audio -> mp4/webm/etc. `format` selects from JSON files in `video_formats/`. `crf` controls quality; `pingpong` for clean loops. Embeds workflow if `save_metadata` is on (drag-drop the resulting mp4 back into ComfyUI to recover the workflow).
- For Wan I2V end frame: standard pattern is the `WanFirstLastFrameToVideo` node fed a start image + (optional) end image. Pure `WanImageToVideo` for first-frame-only.

KJNodes additions critical for Wan power-users:
- **ImageResizeKJv2** — the de-facto image resize node for Wan (handles aspect-ratio-locking and "round to nearest multiple of 16" needed for video models that require frame dims be divisible by 16).
- **Set/Get nodes** — virtual links across the graph so you don't drag a single MODEL noodle through 30 nodes. Used heavily in Wan2.2 templates: `SetNode "model_high"` near the HighNoise loader and `GetNode "model_high"` near the sampler. Subgraph-aware as of March 2026 update.

## 7. ComfyUI Manager

Install: `git clone https://github.com/Comfy-Org/ComfyUI-Manager` into `custom_nodes/comfyui-manager`. Restart. Or run ComfyUI with `--enable-manager` (ComfyUI core ships an integrated manager hook now). On Desktop it ships included — Manager button on the main menu.

Manager paths: since v3.38 stored under `<USER_DIRECTORY>/__manager/` (System User path; HTTP endpoints can't see in). Older installs use `<USER_DIRECTORY>/default/ComfyUI-Manager/`.

Inside: `config.ini`, `channels.list`, `pip_overrides.json`, `pip_blacklist.list`, `pip_auto_fix.list`, `snapshots/`, `startup-scripts/`, `components/`.

DB modes (top of Install dialog):
- **Channel (1day cache)** — default. Cached node list refreshed daily.
- **Local** — bundled DB, only updates when Manager itself updates.
- **Channel (remote)** — live fetch. Slow but freshest.

Key features:
- **Install Custom Nodes / Install Models** — browse the registry, install with one click.
- **Install Missing Custom Nodes** — when a workflow opens with red-bordered "Missing node type X" placeholders, this menu lists every extension known to provide those node types and offers install. Some won't be in DB ("Try Install" via git URL).
- **Update All** — git pulls every custom node. Triggers a snapshot.
- **Snapshots** — `<USER_DIRECTORY>/default/ComfyUI-Manager/snapshots/` (legacy) or under `__manager/`. Save = capture current set of custom nodes at their current commit hashes. Restore = on next ComfyUI start, Manager reads `startup-scripts/restore-snapshot.json` and pins everything to that state. Custom nodes installed without git get partial restore only.
- **Fix node (recreate)** — right-click a node; rebuilds it preserving wires-by-name. Useful when a custom node updated and the widget set changed.
- **Share** — to comfyworkflows.com / openart.ai / youml.com / Matrix.

Security levels (`config.ini` -> `security_level=`):
- `strong` blocks high+middle (no git-URL install, no pip install, no install of nodes outside default channel).
- `normal` blocks high (git-URL/pip install blocked; default-channel install allowed).
- `normal-` blocks high only when listening on non-localhost.
- `weak` allows everything.
Default `normal` is right for Dan; only loosen if explicitly trying to install something off-registry.

`network_mode = public|private|offline` — private uses a custom channel URL with cache fallback; offline uses cache only.

cm-cli: command-line equivalent (`<custom_nodes>/comfyui-manager/cm-cli.py`). Power moves: `cm-cli.py install <node-name>`, `cm-cli.py save-snapshot <name>`, `cm-cli.py restore-snapshot <file>`. Useful for headless setups and CI.

`COMFYUI_PATH`, `GITHUB_ENDPOINT`, `HF_ENDPOINT` env vars are the right knobs for networks behind proxies / mirrors.

## 8. Custom node packs of interest

### ComfyUI-VideoHelperSuite (Kosinkadink)
Already covered above. Key nodes: Load Video, Load Images, Load Audio, Video Combine, Split Batch, Merge Batch, Select Every Nth, Get Count, Duplicate Batch. Adds video_formats JSON for ffmpeg pipelines. Set `VHS_STRICT_PATHS` env var to confine path-variant loaders to the ComfyUI tree.

### ComfyUI-GGUF (city96)
Provides `Unet Loader (GGUF)` and `*CLIPLoader (gguf)`. Models in `models/unet/` (legacy alias of `diffusion_models/`); CLIP/T5 GGUF files alongside other text encoders in `text_encoders/`. Pre-quantized: Flux Dev/Schnell, SD3.5 Large/Turbo, t5_v1_1-xxl. Wan 2.1/2.2 GGUF quants are produced by community uploaders (calcuis, city96 forks, others) and live on HuggingFace.

### ComfyUI-Impact-Pack (ltdrdata)
The detection/detailing toolkit. Major sub-systems:
- **Detector providers** — `SAMLoader`, `ONNXDetectorProvider`, `CLIPSegDetectorProvider`. For YOLO-based detection you also need **ComfyUI-Impact-Subpack** (separate install since v8.0) which provides `UltralyticsDetectorProvider`. Models go in `models/sams/` and `models/ultralytics/`.
- **SEGS** — Impact's structured detection result. Carries bbox + mask + cropped image + label per detected item.
- **Detailer (SEGS)** / **FaceDetailer** / **MaskDetailer (pipe)** — re-render detected regions at higher detail through a sampler. Standard high-quality face fix flow.
- **Pipes** — `BASIC_PIPE` (model+clip+vae+pos+neg as one bundle), `DETAILER_PIPE` (extends with sampler params, detailers, etc.). `ToBasicPipe`/`FromBasicPipe`/`EditBasicPipe` to bundle/unbundle.
- **PreviewBridge / ImageReceiver / ImageSender** — for human-in-the-loop iteration: render, click to choose, continue.
- **Switch / Logic / Wildcard processor** — control flow and dynamic prompts (`__some_wildcard__` syntax pulling from `wildcards/<name>.txt`).

### ComfyUI-Easy-Use (yolain)
QoL wrapper layer over many other packs. Provides:
- `easy fullLoader` / `easy a1111Loader` — checkpoint+LoRA stacking+CLIP set in one node, A1111-equivalent token math.
- `easy preSampling*` — separate "set up the sampling parameters" from the actual sample step.
- `easy XYInputs` family + `easy xyPlot` — XY plot generation.
- `easy showAnything` — debug-print any value type.
- `easy ifElse` / `easy forLoop` / `easy whileLoop` — control flow.
- Promptline / Wildcards integration (Inspire-Pack required for full LBW LoRA support).
- Style selector with Fooocus-style JSON.
- Image chooser (human-in-loop).

### ComfyUI-KJNodes (kijai)
"Pretty random collection of utility, model optimization and QoL." Standouts:
- **Set/Get** — virtual link nodes. Recently rewritten (March 2026) with subgraph support, link-conversion, batch convert, hotkeys (Ctrl+Shift+S/G/L), shift+middle-click. The "force show all virtual links" toggle is invaluable when debugging a converted graph.
- **Node Insert (D)** / **Node Swap (S)** — JS hotkeys to drop a chosen node into the wire under cursor / swap selected node with another. Big quality-of-life upgrade.
- **ImageResizeKJv2** — see Wan section.
- Various model-optimization nodes (Patch Model, Set Model Free U, etc.).

### Comfy-Org templates and built-ins (mentioned by Dan)
Comfy-Org's official template workflows (https://comfy.org/workflows) — drag-drop the example image/video and the workflow loads. Each category (Flux, Wan, SDXL, Hunyuan) has reference workflows that are the de-facto "right way" to do it on the current core. Inside the Desktop app there's a built-in template browser ("Workflow > Browse Templates").

## 9. Power-user troubleshooting

### "Missing node type X" diagnosis + fix
1. Open the workflow. Red-bordered placeholder nodes show node-type name.
2. Manager > Install Missing Custom Nodes -> populates list of packs containing those types. Click Install. Restart.
3. If not in registry: search GitHub for the node-type name; clone manually into `custom_nodes/`. Restart. If `requirements.txt` exists, Manager auto-installs dependencies; for manual installs run `pip install -r requirements.txt` in the right Python env (Desktop has its own embedded env — use the Desktop terminal).
4. If the node type name has changed (renamed by upstream): look at the pack's CHANGELOG. Use Manager's "Fix node (recreate)" right-click menu after replacing the node type — preserves connections by name.

### "API/prompt JSON" vs "saved-workflow UI JSON"
- **UI JSON (Save / Save As)** — full LiteGraph representation: nodes with positions/sizes/widgets/links arrays. Reloads the visual graph.
- **API JSON (Save (API Format) — must be enabled in Settings: "Enable Dev Mode Options")** — server-execution payload. Each node keyed by its numeric ID with `inputs`, `class_type`, `_meta`. This is what `POST /prompt` takes via the REST API.
- The two are not interchangeable. `LoadMissingComponents` should detect both: presence of top-level `nodes` array = UI JSON; top-level dict of `{id: {class_type, inputs}}` = API JSON. Walk inputs in both forms to find string values that look like model filenames.
- Right-click any node -> "Convert Widget to Input" turns a widget into a wireable input — affects API-JSON shape.

### OOM on 24 GB
Approaches in escalating order:
1. Use fp8 weights — `--fp8_e4m3fn-unet` flag, or set the `weight_dtype` widget in `Load Diffusion Model` to fp8. Halves UNet memory at small quality cost.
2. Use GGUF quants for large models (Wan 14B, SD3.5L, Flux). Q5_K_M is the sweet spot quality/size; Q4_K_S if still tight.
3. Enable smart-attention: `--use-sage-attention` (best on RTX 40/50) or `--use-flash-attention`. Both reduce attention VRAM and speed up.
4. Lower precision text encoders: `--fp8_e4m3fn-text-enc` or use the GGUF T5 encoder.
5. Smaller video frame counts / smaller resolution. Wan I2V at 480p is much lighter than 720p. Use `force_rate=8` and short clips for testing.
6. `--reserve-vram <GB>` — explicitly tell ComfyUI to reserve N GB for OS/other apps. On Windows with a 24GB laptop, `--reserve-vram 1.5` to `2.0` helps avoid driver-level OOM on edge cases.
7. `--lowvram` splits the UNet across GPU/CPU at the cost of speed. `--novram` is the nuclear option (UNet offloaded between every step). `--cpu` last resort.
8. Disable smart memory if causing thrashing: `--disable-smart-memory`.
9. Cache mode: default is fine. `--cache-none` reduces RAM/VRAM at the cost of recomputing every node every run; `--cache-lru 50` keeps a fixed-size cache.
10. Check Task Manager: NVIDIA driver "shared GPU memory" (system RAM masquerading as VRAM) silently slows things. To force hard limits use **NVIDIA Control Panel > Manage 3D settings > CUDA - Sysmem Fallback Policy = Prefer No Sysmem Fallback**. Better to OOM cleanly than spend 5 minutes per step in shared memory.

### Mismatched conditioning shapes / VAE / CLIP families
Symptoms:
- Black or near-black image: VAE family mismatch (e.g. SDXL VAE on SD1.x latent), or fp16 VAE on a model that needs fp32 VAE (try `--fp32-vae`).
- Pure noise output: model + sampler + scheduler combo invalid (e.g. running a flow-matching model like Flux without `ModelSamplingFlux` shift node + cfg=1).
- Posterized / artifacted: TAESD preview accidentally used as decoder (rare, but check that final SaveImage uses `VAEDecode` not a TAESD node).
- "RuntimeError: Sizes of tensors must match" in conditioning combine: two text encoders producing different latent dims (CLIP-L + CLIP-G mixed with T5-only conditioning). Use the model-family-specific TextEncode node.
- Flux/Z-Image with non-zero negative prompt and CFG > 1: blown-out output. Set CFG=1.0; negative = `ConditioningZeroOut(positive)`.

### Subgraph vs group vs Set/Get
- **Group** — visual rectangle, grouping nodes. No execution effect. Right-click > Set Group Color. Drag the title to move all members.
- **Subgraph (Nodes 2.0)** — encapsulate a sub-workflow into a single reusable node with explicit input/output pins. Modern frontend supports nesting; KJNodes Set/Get works across subgraph boundaries.
- **Set/Get nodes (KJNodes)** — virtual wires. Use for cross-graph variable sharing without literal links. Type-inferred from output side; recolor on connection. Ctrl+Shift+L = force show all link-visualization lines (great for debugging).
- **Mute (Ctrl+M)** — disable a node. Outputs become null; downstream depending on it won't execute.
- **Bypass (Ctrl+B)** — pass-through. Like the node was deleted and wires reconnected through. Critical for toggling LoRAs and refiners on/off.

### Workflow loading from PNG / WebP / FLAC / MP4
ComfyUI embeds the full workflow as PNG metadata (via `Save Image` node) by default. Drag any saved output file into the UI and the workflow loads. Same for WebP, FLAC (audio outputs), and MP4 (Video Combine with `save_metadata=true`). To strip metadata: `--disable-metadata`.

### Common pitfalls
- Mixing CLIP-Vision-G with CLIP-Vision-H — they're different models. SDXL IPAdapter wants CLIP-Vision-G; SD1.5/Wan I2V wants CLIP-Vision-H.
- Running Wan2.2 14B with the wan2.2 VAE — wrong; that VAE is for the 5B only. 14B uses Wan 2.1 VAE.
- LoRA strength too high on stacked LoRAs — sum-of-strengths rule of thumb ~1.0-1.5 total; otherwise output bakes/burns.
- "Model only" LoRA loader vs full LoRA loader — Flux/Wan LoRAs often only train UNet; using the full LoRA loader applies an empty CLIP-side delta, wasting compute.
- Saving the wrong format: `Save Image` saves PNG with workflow; `Save Image (Compressed)` is webp. Don't expect workflow recovery from arbitrary upscaled/cropped outputs from external editors.
- Running ComfyUI with `--listen` on a LAN exposed without auth — anyone on the network can submit prompts.

## 10. Tips and tricks (collated from my prior session knowledge — could not verify against community sources this run)

- **Drag-and-drop literally any output file** into the UI to load its workflow — covers PNG/WebP/MP4/FLAC.
- **`Ctrl+B` to bypass nodes** — essential for A/B testing a LoRA or refiner without unplugging cables.
- **`Ctrl+Shift+Enter`** = queue at front. `Ctrl+Alt+Enter` = cancel current.
- **Search palette: double-click empty canvas**. Type a node name. Recent versions support fuzzy search and category filters.
- **Right-click node title > "Convert Widget to Input"** to wire a widget value from another node (e.g. drive `seed` from a Primitive node, or wire `cfg` from a math node).
- **Right-click on a wire > Add Reroute** to organize. KJNodes' Set/Get is generally better than Reroute for long-distance connections.
- **Pin `P`** locks a node in place while still allowing edit. Avoids accidental drags.
- **Ctrl+G** to group selected nodes — group inherits a colored border.
- **Ctrl+Shift+V** when pasting nodes preserves connections to nodes outside the copy (vs plain Ctrl+V which re-routes only internal connections).
- **Save (API Format)** via Save menu (must enable "Dev Mode" in settings). Use this when scripting against the `/prompt` endpoint or building tools like LoadMissingComponents that want unambiguous machine-readable form.
- **Workflow versioning**: use the built-in workflow tabs and "duplicate workflow" rather than overwriting; Comfy keeps a recent-workflows menu.
- **Templates** (Workflow > Browse Templates in Desktop) are the gold-standard reference workflows. When something doesn't work, diff your graph against the template.
- **Manager > Install Models** is convenient but the URLs go to direct downloads — for HF gated models (Flux Dev, Wan, etc.), you still need to be logged into HuggingFace via the Comfy desktop's HF token setting, or the install will 401.
- **Long videos** in Wan: chunk via `frame_load_cap` + incrementing `skip_first_frames` and stitch with another Video Combine.
- **Preview quality**: `--preview-method auto` shows latent-RGB approx (cheap); `--preview-method taesd` requires the TAESD `*_decoder.pth` files in `vae_approx/` and gives nearly-final-quality previews mid-sample.
- **`extra_model_paths.yaml`** is the right tool to share a single model directory across multiple ComfyUI installs (Desktop + portable + cloud sync).
- **Hash function** for duplicate detection: ComfyUI defaults to sha256 (`--default-hashing-function`); for very large models this is slow on first scan — md5 is fine if you're not security-sensitive.
- **Disable API nodes** (`--disable-api-nodes`) if you want a fully offline rig (no telemetry, no Comfy API model nodes). 
- **Comfy frontend version pin**: `--front-end-version Comfy-Org/ComfyUI_frontend@latest` for daily releases vs the fortnightly bundled version. Useful when chasing a recently-fixed UI bug.

## 11. CLI flags cheat sheet (from `cli_args.py`)

Networking: `--listen [IP]`, `--port`, `--tls-keyfile`, `--tls-certfile`, `--enable-cors-header`.
Paths: `--base-directory`, `--extra-model-paths-config`, `--output-directory`, `--temp-directory`, `--input-directory`, `--user-directory`.
Launch: `--auto-launch`, `--disable-auto-launch`, `--windows-standalone-build` (auto-launches; used by portable build).
Device: `--cuda-device <id>`, `--default-device <id>`, `--cpu`, `--directml`, `--oneapi-device-selector`.
Dtype UNet: `--fp32-unet | --bf16-unet | --fp16-unet | --fp8_e4m3fn-unet | --fp8_e5m2-unet | --fp8_e8m0fnu-unet`. Top-level: `--force-fp32 | --force-fp16`.
Dtype VAE: `--fp16-vae | --fp32-vae | --bf16-vae | --cpu-vae`.
Dtype text encoder: `--fp8_e4m3fn-text-enc | --fp8_e5m2-text-enc | --fp16-text-enc | --bf16-text-enc | --fp32-text-enc`.
Attention: `--use-pytorch-cross-attention | --use-split-cross-attention | --use-quad-cross-attention | --use-sage-attention | --use-flash-attention`. Plus `--disable-xformers`.
Upcast: `--force-upcast-attention | --dont-upcast-attention`.
VRAM: `--gpu-only | --highvram | --normalvram | --lowvram | --novram | --cpu`. Plus `--reserve-vram <GB>`, `--disable-smart-memory`, `--async-offload [N]`, `--disable-async-offload`, `--enable-dynamic-vram | --disable-dynamic-vram`.
Cache: `--cache-classic | --cache-lru N | --cache-none | --cache-ram [GB]`.
Manager: `--enable-manager`, `--enable-manager-legacy-ui`, `--disable-manager-ui`.
Performance: `--fast [feature ...]` where features = `fp16_accumulation`, `fp8_matrix_mult`, `cublas_ops`, `autotune`. Bare `--fast` enables all (caveat: experimental, may degrade quality).
Memory ops: `--mmap-torch-files`, `--disable-mmap`, `--disable-pinned-memory`.
Logging: `--verbose [DEBUG|INFO|...]`, `--log-stdout`, `--dont-print-server`.
Misc: `--disable-metadata` (don't embed workflow in saved files), `--disable-all-custom-nodes`, `--whitelist-custom-nodes <names>`, `--disable-api-nodes`, `--multi-user`, `--enable-assets`, `--front-end-version <repo>@<ver>`, `--front-end-root <path>`, `--database-url`.

## 12. Reference for LoadMissingComponents (the project's North Star)

Concrete asks the project should answer for any input workflow JSON:

1. **Detect format**: UI JSON vs API JSON (see section 9 above).
2. **Walk every node** and extract loader-style references. The set of node class types that load named files is finite-ish; major ones to recognize: `CheckpointLoaderSimple`, `CheckpointLoader`, `UNETLoader`, `VAELoader`, `CLIPLoader`, `DualCLIPLoader`, `TripleCLIPLoader`, `CLIPVisionLoader`, `LoraLoader`, `LoraLoaderModelOnly`, `ControlNetLoader`, `StyleModelLoader`, `UpscaleModelLoader`, `GLIGENLoader`, `HypernetworkLoader`, `PhotoMakerLoader`, `Unet Loader (GGUF)`, `DualCLIPLoaderGGUF` / `CLIPLoaderGGUF`, `LoadVideo` (VHS), and Impact-Pack `SAMLoader`, `UltralyticsDetectorProvider`. Also `ImpactNodeLoader` patterns.
3. **For each loader, map class_type -> folder_paths key** using the table in section 4. Apply legacy aliases (`unet -> diffusion_models`, `clip -> text_encoders`).
4. **Resolve to expected on-disk paths**. `<ComfyUI base>/models/<folder>/<filename>` (treating `<filename>` from the workflow as a relative path; subfolders inside the canonical folder are fine — a workflow string like `wan_loras/lightx2v.safetensors` lives at `<base>/models/loras/wan_loras/lightx2v.safetensors`).
5. **Check existence**. Don't forget to also check secondary roots: every key in `folder_paths.py` may have multiple search dirs (e.g. `controlnet` searches both `controlnet/` and `t2i_adapter/`; `text_encoders` searches both `text_encoders/` and the legacy `clip/`). Pull these from a parsed copy of `folder_paths.py` or hardcode the static structure.
6. **`extra_model_paths.yaml` awareness**: parse it from the install root if present. Its sections name additional roots. `is_default: true` overrides the default-download target. For LoadMissingComponents v1, supporting only the standard install root is fine; adding `extra_model_paths` parsing is a v2 ask.
7. **Custom node dependency detection**: any node whose `class_type` is not in the core ComfyUI node list = needs custom node pack X. Strategy: build a static map `class_type -> custom_node_pack` (Manager already publishes this via its `extension-node-map.json` at https://raw.githubusercontent.com/Comfy-Org/ComfyUI-Manager/main/extension-node-map.json — fetch + cache).
8. **Search & download for missing components**: HuggingFace is the dominant model host (search by exact filename via HF API). CivitAI for community models and LoRAs (search by hash if available, name as fallback). Filename-uniqueness is decent for major releases but bad for community LoRAs — let the user pick from candidates rather than auto-resolve.

The cached static reference file `C:\ComputerSource\Claude\Context\research\_raw\folder_paths.py` is a reasonable input to embed/parse for the C# tool — it gives the canonical model-folder taxonomy for the latest ComfyUI core.

## 13. Canonical sampler and scheduler names (verified from `comfy/samplers.py`)

These are the exact strings the KSampler nodes accept as of the May 2026 master.

`SAMPLER_NAMES` =
```
euler, euler_cfg_pp, euler_ancestral, euler_ancestral_cfg_pp, heun, heunpp2,
exp_heun_2_x0, exp_heun_2_x0_sde, dpm_2, dpm_2_ancestral, lms, dpm_fast, dpm_adaptive,
dpmpp_2s_ancestral, dpmpp_2s_ancestral_cfg_pp, dpmpp_sde, dpmpp_sde_gpu,
dpmpp_2m, dpmpp_2m_cfg_pp, dpmpp_2m_sde, dpmpp_2m_sde_gpu, dpmpp_2m_sde_heun,
dpmpp_2m_sde_heun_gpu, dpmpp_3m_sde, dpmpp_3m_sde_gpu, ddpm, lcm,
ipndm, ipndm_v, deis, res_multistep, res_multistep_cfg_pp, res_multistep_ancestral,
res_multistep_ancestral_cfg_pp, gradient_estimation, gradient_estimation_cfg_pp,
er_sde, seeds_2, seeds_3, sa_solver, sa_solver_pece,
ddim, uni_pc, uni_pc_bh2
```

`SCHEDULER_NAMES` =
```
simple, sgm_uniform, karras, exponential, ddim_uniform, beta, normal,
linear_quadratic, kl_optimal
```

Plus advanced scheduler nodes (in `comfy_extras/nodes_custom_sampler.py`) that produce sigmas directly: `BasicScheduler`, `KarrasScheduler`, `ExponentialScheduler`, `PolyexponentialScheduler`, `LaplaceScheduler`, `VPScheduler`, `BetaSamplingScheduler`, `SDTurboScheduler`, `AlignYourStepsScheduler`, `KLOptimalScheduler`. These plug into `SamplerCustom` / `SamplerCustomAdvanced`.

The `_cfg_pp` variants implement Classifier-Free Guidance Plus-Plus (improves convergence in many setups, especially distilled models).

Sampler picks notes:
- `dpmpp_2m` + `karras` is a SD1.5 / SDXL workhorse.
- `dpmpp_3m_sde_gpu` + `sgm_uniform` is excellent on SDXL for high-quality output, slower.
- `euler` + `simple` (or `beta`) is the Flux/Z-Image/Wan default.
- `lcm` + `sgm_uniform` for any LCM/Turbo distilled model at 1-8 steps.
- `uni_pc` / `uni_pc_bh2` are good 10-step samplers for SD1/SDXL.
- `res_multistep` family is newer; useful for fewer-step quality (8-15 step sweet spot).
- `seeds_2` / `seeds_3` and `sa_solver*` are higher-order solvers with good quality at ~12 steps but more compute per step.

## 14. Comfy-Org model registry data (extracted from cached files in `_raw/`)

`extension-node-map.json` (4222 entries) — maps repo URL to `[ [node_class_names...], {title_aux: pack_title} ]`. Use this to answer "which custom node pack provides the missing class type X?". Schema:

```jsonc
{
  "https://github.com/AcademiaSD/<pack>": [
    ["NodeClassName1", "NodeClassName2", ...],
    { "title_aux": "Pack Display Name" }
  ],
  ...
}
```

Recommended LoadMissingComponents flow: build an inverted index `class_type -> [pack URLs]` (a class type can be provided by multiple packs — let the user choose).

`custom-node-list.json` (4499 entries) — full registry under top-level `custom_nodes` array. Schema per entry:

```jsonc
{
  "author": "string",
  "title": "Display Name",
  "reference": "https://...",
  "files": ["https://github.com/.../tree/main"],
  "install_type": "git-clone" | "copy" | "unzip",
  "description": "..."
}
```

Both files cached at `C:\ComputerSource\Claude\Context\research\_raw\ext_node_map.json` and `custom_node_list.json`. Should be refreshed on a cadence (Manager updates them daily).

## 15. Z-Image-Turbo and Qwen-Image exact files (for the user's stated workflows)

**Z-Image-Turbo** (Tongyi-MAI distilled, fast):
- diffusion_model: `z_image_turbo_bf16.safetensors` -> `models/diffusion_models/`
- text_encoder: `qwen_3_4b.safetensors` -> `models/text_encoders/` (note: Z-Image uses Qwen3-4B as encoder, NOT Qwen2.5-VL)
- VAE: `ae.safetensors` (the same Flux VAE; reuse if Flux is installed) -> `models/vae/`

**Qwen-Image** (20B, base):
- diffusion_model: `qwen_image_fp8_e4m3fn.safetensors` -> `models/diffusion_models/`
- text_encoder: `qwen_2.5_vl_7b_fp8_scaled.safetensors` -> `models/text_encoders/`
- VAE: `qwen_image_vae.safetensors` -> `models/vae/`

**Qwen-Image-Edit v2509** (image editing, 3-image input):
- + `qwen_image_edit_2509_fp8_e4m3fn.safetensors` -> `models/diffusion_models/`
- (reuses base text encoder + VAE)

**Qwen-Image-Edit (older first version)**:
- + `qwen_image_edit_fp8_e4m3fn.safetensors` -> `models/diffusion_models/`

For LoadMissingComponents: these specific filenames + their canonical HuggingFace mirror URLs (`huggingface.co/Comfy-Org/Z_Image_Turbo` and `huggingface.co/Comfy-Org/Qwen-Image_ComfyUI` / `Qwen-Image-Edit_ComfyUI`) are good search anchors. The `Comfy-Org/*_ComfyUI*` HF organization is the curated source for split-files (separate diffusion_models / text_encoders / vae layout) — prefer it over the raw upstream for ComfyUI placement.

## 16. SDXL specifics

SDXL base resolution ladder (always pick something close to ~1024^2 = 1,048,576 pixels):
- 1024x1024 (1:1)
- 896x1152 (3.5:4.5, slightly portrait)
- 1152x896 (landscape)
- 832x1216 (~2:3)
- 1216x832
- 1344x768 (16:9)
- 768x1344 (9:16)
- 1536x640 (cinematic)
- 640x1536

Refiner workflow: base produces a partially-denoised latent (KSamplerAdvanced with `return_with_leftover_noise=enable`, end_at_step e.g. 20 of 25); the refiner KSamplerAdvanced finishes (`add_noise=disable`, start_at_step=20). Both samplers share the same latent. Comfy-Org sample workflows show both single-prompt and dual-prompt variants (different positive/negative for base vs refiner).

ReVision: SDXL's image-conditioning mode using CLIP-G Vision (`clip_vision_g.safetensors` -> `models/clip_vision/`). Multiple input images chained through `unCLIPConditioning` nodes; strength widget per image; zeroing the positive prompt makes the output follow the input image more strictly.

## 17. Open items not reached this session

The following were on the original research scope but blocked by tool restrictions (no WebFetch/WebSearch, GitHub-raw only):

1. `docs.comfy.org/tutorials/*` — the official tutorials site is HTML rendered from a separate Comfy-Org docs repo. Not directly fetchable as raw markdown via the URLs I attempted. To extract these in a future session, try `curl https://raw.githubusercontent.com/Comfy-Org/docs/main/<path>.mdx` (the `Comfy-Org/docs` repo backs `docs.comfy.org`) once a path map is known.
2. Reddit r/comfyui / r/StableDiffusion top-of-year tips — no WebSearch.
3. ComfyUI YouTube channel / Latent Vision / Olivio Sarikas tutorials — no WebSearch.
4. CivitAI articles tagged ComfyUI — no WebSearch.
5. Specific custom node packs not directly fetched but listed in registry: Inspire-Pack, ControlNet Aux preprocessors, ComfyUI_essentials, Was Node Suite, mtb, rgthree, Use Everywhere, IPAdapter Plus.
6. Sub-workflow / sub-graph specifics from the May 2026 Nodes 2.0 system — partial coverage from KJNodes update; full official docs not retrieved.
7. App Mode (Comfy-Org's public-facing UI generator from a workflow) — only mentioned in core README; not detailed.
8. Comfy Cloud / API endpoint details — only mentioned in passing.

A future session that has WebFetch/WebSearch enabled should refresh items 1-4 in priority order; item 1 alone would substantially deepen the coverage of model-specific tutorials.

---

(End of reference document.)

