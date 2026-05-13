# ComfyUI Cookbook — recipes by use case

**Built:** 2026-05-11. First-draft. Recipes for common ComfyUI workflows organized by what you want to produce, not by topic. Each recipe is self-contained — read the recipe top-to-bottom and execute. Companion to `comfyui_reference.md` (canonical knowledge) and `ComfyUI_Pitfalls.md` (diagnostic-by-symptom).

**Audience:** Practitioners on 12-24 GB VRAM hardware who know basic ComfyUI graph editing.

**Convention:** each recipe specifies:

```
GOAL          What you'll produce
ASSUMES       Prerequisites (models, custom nodes, hardware)
WORKFLOW      Node-by-node setup
SETTINGS      Parameter values
EXPECTED      Wall time + quality output
COMMON FAILS  What goes wrong and the fix
```

---

# Recipe index

```
T2I — Text to Image
  R-1   Photoreal portrait (Flux Dev)
  R-2   Stylized character (Pony XL)
  R-3   SDXL with character LoRA
  R-4   Multi-LoRA stacked aesthetic

I2V — Image to Video
  R-5   Wan 2.2 14B I2V — base workflow
  R-6   Wan 2.2 + NSFW LoRA pair
  R-7   Wan 2.2 with lightx2v speed-up (4-step)
  R-8   Multi-segment narrative video (stitched)

Character LoRA training
  R-9   SDXL/Pony LoRA from 50-image dataset (kohya_ss)
  R-10  100-frame "checklist" shoot → LoRA workflow

Refinement / upscale
  R-11  Ultimate SD Upscale tile pass
  R-12  Face detailer chain (ADetailer-style)
  R-13  Frame interpolation (RIFE) for smoother video

Advanced
  R-14  ReActor face-swap pipeline
  R-15  Dual-model HighNoise/LowNoise sampler split
  R-16  Cross-stage composition (T2I → I2V → upscale → interpolate)

Workflow generation / patching
  R-17  Generate N-clip chained workflow from a single-segment template
  R-18  Batch-patch steps and CFG across all KSamplers in a chained workflow
```

---

# T2I — Text to Image

## R-1: Photoreal portrait (Flux Dev)

```
GOAL          1024×1024 photoreal portrait, single subject.

ASSUMES       Models:
                flux1-dev-fp8.safetensors → models/unet/
                clip_l.safetensors + t5xxl_fp8_e4m3fn.safetensors → models/clip/
                ae.safetensors (Flux VAE) → models/vae/
              Hardware: 16+ GB VRAM. fp8 quant fits 12 GB tightly.

WORKFLOW      UNETLoader (flux1-dev-fp8)
                ↓ MODEL
              ModelSamplingFlux  (max_shift 1.15, base_shift 0.5)
                ↓ MODEL
              KSampler (steps 20, cfg 1.0, sampler euler, scheduler simple, denoise 1.0)
              
              DualCLIPLoader (clip_l + t5xxl, type "flux")
                ↓ CLIP
              CLIPTextEncode (Positive Prompt)
                ↓ CONDITIONING → KSampler.positive
              CLIPTextEncode (empty for Flux)
                ↓ CONDITIONING → KSampler.negative
              
              EmptyLatentImage (1024×1024)
                ↓ LATENT → KSampler.latent_image
              
              KSampler → VAE Decode (ae.safetensors) → SaveImage

SETTINGS      Positive: "professional portrait photograph of a woman, 
                        natural lighting, shallow depth of field, 
                        photorealistic, detailed skin texture, sharp focus"
              Negative: empty (Flux is not CFG-tuned for negative prompts)
              steps: 20 (production) or 4 (with Hyper-Flux LoRA)
              cfg: 1.0 (Flux is CFG-distilled)

EXPECTED      Wall time on RTX 4090: ~15-25 sec
              Quality: best-in-class photoreal in the open-source space (2026).
              Failure mode: occasional anatomical issues at extreme poses.

COMMON FAILS  - OOM on 12 GB → drop to 768×768 or use Flux fp8 from city96
              - Slow (>1 min) → check Sage Attention is enabled
              - Cartoonish output → check you're on Flux Dev, not Flux Schnell
                (Schnell is 4-step but lower fidelity)
```

## R-2: Stylized character (Pony XL)

```
GOAL          1024×1536 stylized character render. Anime-leaning or Western
              cartoon depending on prompt.

ASSUMES       Models:
                Pony Realism v22 or Pony Diffusion V6 XL → models/checkpoints/
                Pony LoRAs (optional) → models/loras/
              Hardware: 12+ GB VRAM.

WORKFLOW      CheckpointLoaderSimple (Pony Realism v22)
                ↓ MODEL, CLIP, VAE
              [Optional LoraLoader chain for character/style]
                ↓ MODEL, CLIP
              CLIPTextEncode (Positive: see SETTINGS)
              CLIPTextEncode (Negative: see SETTINGS)
                ↓ CONDITIONING → KSampler
              EmptyLatentImage (1024×1536)
                ↓ LATENT → KSampler
              KSampler → VAE Decode → SaveImage

SETTINGS      Positive: "score_9, score_8_up, score_7_up, 
                        [character description], [scene], 
                        masterpiece, detailed"
              Negative: "score_4, score_5, score_6,
                        bad anatomy, bad hands, watermark, signature,
                        text, lowres, worst quality"
              steps: 30
              cfg: 7.0
              sampler: dpmpp_2m
              scheduler: karras

EXPECTED      Wall time on RTX 4090: ~10-15 sec
              Failure mode: without score_9 + score_8_up tags at front of
              prompt, Pony output is visibly degraded across the board.

COMMON FAILS  - Output looks like SDXL, not Pony → check you loaded a Pony
                checkpoint, not vanilla SDXL. The model file name matters;
                "Pony" should be in it.
              - Generic faces → strength on character LoRA too low; bump to 0.8
              - Anatomy errors → bump steps to 40, add more negative anatomy terms
```

## R-3: SDXL with character LoRA

```
GOAL          1024×1024 (or 1024×1536) with a specific character.

ASSUMES       Models:
                SDXL base or merge → models/checkpoints/
                Character LoRA → models/loras/

WORKFLOW      CheckpointLoaderSimple → LoraLoader(character_lora @ 0.7-0.8)
                ↓ MODEL, CLIP → CLIPTextEncode (positive + negative)
              EmptyLatentImage → KSampler → VAE Decode → SaveImage

SETTINGS      Include the LoRA's TRIGGER WORDS in the prompt — without them,
              the LoRA loads but produces no signal.
              
              steps: 25-30
              cfg: 5.0-7.0
              sampler: dpmpp_2m
              scheduler: karras
              LoRA strength: 0.7-0.8 (lower for more prompt flexibility)

COMMON FAILS  - LoRA has no effect → missing trigger word in prompt
              - Character looks wrong → also include any SECONDARY trigger
                words listed on the LoRA's Civitai page (often: hair color,
                distinguishing features as keywords)
              - Heavy "plastic skin" → drop LoRA strength to 0.5
```

## R-4: Multi-LoRA stacked aesthetic

```
GOAL          Combine a character LoRA + style LoRA + concept LoRA cleanly.

ASSUMES       3 LoRAs, all matching the same base model (SDXL or Pony).

WORKFLOW      CheckpointLoaderSimple
                → LoraLoader(character @ 0.7)
                → LoraLoader(style @ 0.5)
                → LoraLoader(concept @ 0.4)
                → CLIP / MODEL → standard sampler chain

STRENGTH      Diminishing returns past 3 LoRAs. Total combined effective
              strength shouldn't exceed ~1.8-2.0. Start with reduced
              strengths and bump individual LoRAs up if you don't see them.

ORDER         Character LoRA first (defines who is in the image).
              Style LoRA second (defines aesthetic).
              Concept LoRA last (defines what's happening / pose).

COMMON FAILS  - Output looks averaged / muddy → reduce style + concept LoRA
                strengths; raise character LoRA
              - Style overpowers character → reverse the strength values
```

---

# I2V — Image to Video

## R-5: Wan 2.2 14B I2V — base workflow

```
GOAL          5-second video from a starting image, 768×1536 portrait, 16fps.

ASSUMES       Models:
                wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors → models/unet/
                wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors → models/unet/
                umt5_xxl_fp8_e4m3fn_scaled.safetensors → models/text_encoders/
                wan_2.1_vae.safetensors → models/vae/
                clip_vision_h.safetensors → models/clip_vision/
              Hardware: 24 GB VRAM tight; --lowvram recommended on 16 GB.

WORKFLOW      ┌─ HIGH branch ─────────────────────────────────────┐
              UNETLoader (wan2.2_i2v_HIGH_noise_14B_fp8)
                ↓ MODEL
              ModelSamplingSD3 (shift 8.0)
                ↓ MODEL
              KSampler (Advanced) #1
              
              ┌─ LOW branch ──────────────────────────────────────┐
              UNETLoader (wan2.2_i2v_LOW_noise_14B_fp8)
                ↓ MODEL
              ModelSamplingSD3 (shift 8.0)
                ↓ MODEL
              KSampler (Advanced) #2
              
              ┌─ CLIP / VAE / Conditioning ───────────────────────┐
              CLIPLoader (umt5_xxl_fp8, type "wan")
                ↓ CLIP
              CLIPTextEncode (Positive Prompt)
              CLIPTextEncode (Negative Prompt — Chinese standard set)
              
              CLIPVisionLoader (clip_vision_h)
                ↓ CLIP_VISION
              CLIPVisionEncode (with Load Image)
                ↓ CLIP_VISION_OUTPUT
              
              VAELoader (wan_2.1_vae)
                ↓ VAE
              
              LoadImage (your starting image)
                ↓ IMAGE
              
              ┌─ WanImageToVideo ─────────────────────────────────┐
              WanImageToVideo
                positive ← Positive ConditionedText
                negative ← Negative ConditionedText
                vae ← VAE
                clip_vision_output ← CLIPVisionEncode output
                start_image ← LoadImage
                width 768, height 1536, length 81, batch_size 1
                ↓ LATENT → KSampler #1
                ↓ positive, negative → both KSamplers
              
              KSampler #1 (HIGH model) → KSampler #2 (LOW model)
              KSampler #2 → VAE Decode → SaveAnimatedWEBP / SaveWEBM

SETTINGS      Positive: comma-separated visual phrases describing motion
              Negative: Chinese standard Wan negative set (preserves quality)
              KSampler both:
                steps: 20
                cfg: 5.5 (without lightx2v) or 1.0 (with lightx2v)
                sampler: euler
                scheduler: simple
                noise_seed: any (use 0 on second sampler for variety)
              WanImageToVideo:
                width: 768, height: 1536
                length: 81 (5 sec @ 16fps; trained sweet spot)
                batch_size: 1
              SaveAnimatedWEBP / SaveWEBM:
                fps: 16

EXPECTED      Wall time on RTX 5090 Laptop (24 GB): ~50-60 min at 20 steps
                                                    ~10-12 min with lightx2v
              Quality: very good with proper LoRAs; degrades without

COMMON FAILS  - Hangs at "CLIP Encoder" → first-time umt5 load (10 GB);
                wait or use --lowvram
              - OOM → drop length to 49, or resolution to 512×1024
              - Motion artifacts → check HIGH/LOW LoRA pairing (R-6, R-7)
```

## R-6: Wan 2.2 + NSFW LoRA pair

```
GOAL          Same as R-5 but with anatomy unlocked for explicit content.

ASSUMES       NSFW LoRA paired (HIGH + LOW), e.g.:
                Wan2.2 - Instagirlv2.5-HIGH.safetensors
                Wan2.2 - Instagirlv2.5-LOW.safetensors
              Find on Civitai: filter Base Model = Wan 2.2, NSFW tag.

WORKFLOW      Start with R-5. Add to each branch BETWEEN UNETLoader and
              ModelSamplingSD3:
              
              HIGH branch:
                UNETLoader → LoraLoaderModelOnly(NSFW-HIGH @ 0.7-0.8)
                          → ModelSamplingSD3 → KSampler #1
              LOW branch:
                UNETLoader → LoraLoaderModelOnly(NSFW-LOW @ 0.7-0.8)
                          → ModelSamplingSD3 → KSampler #2
              
              CRITICAL: matching half on matching branch.
              NEVER cross HIGH onto LOW or vice versa.

SETTINGS      LoRA strength: 0.7-0.8 (test 0.6 first to see effect)
              CFG: bump to 5.0-7.0 for stronger anatomy adherence (no
                lightx2v); or keep at 1.5-2.0 with lightx2v.

EXPECTED      Quality: anatomy now renders coherently across motion.
              Wall time: same as R-5 (LoRAs are small).

COMMON FAILS  - Anatomy still hedged → strength too low; raise to 0.9
              - Plastic skin / generic face → strength too high; drop to 0.6
              - Only ONE LoRA pair worked but ADDING a second produced
                garbage → stack interactions are real; reduce both to 0.5
              - Motion artifacts after adding LoRA → cross-mixed HIGH/LOW;
                verify each branch has its matching half
```

## R-7: Wan 2.2 with lightx2v speed-up (4-step)

```
GOAL          Same I2V as R-5/R-6 but ~5× faster.

ASSUMES       lightx2v 4-step LoRA pair:
                wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
                wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors

WORKFLOW      Start with R-6 (which has NSFW LoRA pair already).
              CHAIN the lightx2v LoRA AFTER the NSFW LoRA on each branch:
              
              HIGH branch:
                UNETLoader
                  → LoraLoaderModelOnly(NSFW-HIGH @ 0.8)
                  → LoraLoaderModelOnly(lightx2v_high @ 1.0)
                  → ModelSamplingSD3 → KSampler #1
              LOW branch: same pattern with LOW / low_noise files.

SETTINGS      Both KSamplers:
                steps: 4    ← was 20
                cfg: 1.0    ← was 5.5  (lightx2v is CFG-distilled)
                sampler: euler
                scheduler: simple
              
              If prompt adherence is weak, raise CFG to 1.5-2.0 (still
              within lightx2v's design tolerance) before raising steps.

EXPECTED      Wall time: ~10-12 min for 5-sec clip on RTX 5090 Laptop
              Quality: ~80-90% of the 20-step version; minor detail
                loss; identical character identity.

COMMON FAILS  - 4-step output looks like noise → you didn't load the
                lightx2v LoRA. Without it, 4 steps is undersampling.
              - Output looks like 4-step lightx2v but with no prompt
                adherence → CFG too low. Bump to 1.5-2.0.
              - Wall time same as before → probably didn't actually
                reduce steps in BOTH KSamplers.
```

## R-8: Multi-segment narrative video (stitched)

```
GOAL          30+ second narrative video built from chained 5-sec segments.

ASSUMES       ComfyUI-VideoHelperSuite (VHS) installed.
              Working R-5/R-6/R-7 single-segment workflow.

WORKFLOW      Conceptually: chain N copies of the I2V subgraph, each
              taking the previous segment's LAST FRAME as its start_image.

              For each segment N (1 to 6):
                LoadImage (segment 1) OR ImageBatchGetItem from previous
                  segment's VAE Decode output (index = -1)
                  ↓ IMAGE → WanImageToVideo (this segment)
                
                Per-segment Positive CLIP Text Encode (UNIQUE prompt)
                Shared Negative CLIP Text Encode (one for all)
                
                WanImageToVideo → KSampler #1 (HIGH) → KSampler #2 (LOW)
                  → VAE Decode → [output as image batch for combine]
              
              Final stage:
                Image batch concat (concatenate all VAE Decode outputs)
                  → VHS Video Combine (fps 16, format webm/vp9 or mp4)

SHARED        Across all segments: same LoRA chains (build once, route to
RESOURCES     all KSamplers via Reroute nodes), same CLIP/VAE/Negative.
              Per-segment unique: Positive prompt for that segment.

SETTINGS      Per-segment Positive prompts describe BEAT-BY-BEAT motion:
                Seg 1: "woman walks into room, looks around"
                Seg 2: "woman approaches the bed, sits down"
                Seg 3: "woman leans back, runs hand through hair"
                ... etc

EXPECTED      Wall time on RTX 5090 Laptop with lightx2v:
                ~10-12 min per segment × 6 segments = 60-72 min total.
              Quality: each segment is at single-clip quality. Visible
                seam at segment boundaries (motion direction reset,
                possible lighting drift).

REFINEMENTS   - Seam smoothing: render segment N+1 starting from 4 frames
                BEFORE segment N's end; trim overlap on concat. Smoother
                motion join.
              - Character drift: insert ReActor face-swap after every
                2-3 segments, anchored to canonical face image.
              - Lighting drift: color match in post (DaVinci Resolve).

COMMON FAILS  - Workflow becomes unmanageable → use Reroute nodes liberally,
                color-code segment blocks, rename nodes with segment numbers
              - Out-of-memory mid-run → ComfyUI usually clears between
                segments but not always; restart and re-queue if you see
                growing VRAM use across segments
```

---

# Character LoRA training

## R-9: SDXL/Pony LoRA from 50-image dataset (kohya_ss)

```
GOAL          Trained character LoRA for SDXL/Pony.

ASSUMES       kohya_ss installed and working.
              50-80 images of subject (varied angles, lighting, expression).
              ~16 GB VRAM for training.

DATASET PREP  - Crop to consistent aspect ratio (1024×1024 typical for SDXL)
              - Auto-caption with BLIP or WD14 tagger
              - Hand-review and edit each caption:
                  * Include a unique trigger word at the start of every caption
                    (e.g., "lena_char_v1")
                  * Edit caption to describe the SCENE, not the character —
                    you want the model to learn that "lena_char_v1" = character
                    while everything else in the caption varies
              - Final: 50-80 .png/.jpg files each with a matching .txt caption

TRAINING      kohya_ss settings (LoRA, not LyCORIS, not DyLoRA):
                Network rank: 32 (sweet spot)
                Network alpha: 16
                Learning rate: 1e-4 (slow but stable)
                Train steps: 1500-3000
                Batch size: 1 (24 GB) or 2 (32 GB+)
                Optimizer: AdamW8bit
                Mixed precision: bf16
                Save every N steps: 500 (so you have intermediates)

EXPECTED      Wall time on RTX 5090 Laptop: 30-60 min
              Output: .safetensors file → drop in models/loras/

COMMON FAILS  - LoRA produces wrong face → caption strategy wrong; recheck
                that EVERY caption has the trigger word and only the trigger
                describes the character
              - LoRA produces plastic / artificial look → overfit; use an
                EARLIER checkpoint (step 1000 instead of 3000)
              - LoRA "doesn't activate" → trigger word missing from prompt
                at inference time
```

## R-10: 100-frame "checklist" shoot → LoRA workflow

```
GOAL          End-to-end production-grade Track A character: fresh shoot,
              clean rights, trained LoRA.

ASSUMES       Performer hired with explicit AI-training consent contract.
              ~half-day studio + photographer.

SHOT LIST     (100 frames structured for variance > count)
                Headshots / portraits (varied lighting + expression)  ~20
                3/4 angles (L and R)                                   ~10
                Profile shots (L and R)                                ~10
                Body shots, full frame, varied distance + pose         ~15
                Mid-body, varied lighting                              ~10
                Hands close-up, multiple poses                         ~10
                Anatomical detail (per consent)                        ~15
                Expressions (laugh, neutral, intense)                  ~10
                ───────────────────────────────────────────────────────────
                Total                                                  ~100

CAPTURE       Lighting: balanced (soft + key), avoid harsh shadows
              Background: neutral (gray, white, or removable)
              Camera: full-frame mirrorless minimum (Sony A7-class)
              Format: RAW for max post-processing latitude

POST-PROCESS  - Background removal (rembg or manual) → transparent or
                clean studio gray
              - Crop to consistent aspect ratio (1024×1024 or 1024×1536)
              - Color-correct for consistency across the set
              - Auto-caption + hand-edit (see R-9 captions)
              - QA: drop any blurry, badly-lit, or duplicate frames

TRAINING      Use R-9 settings. With 100 well-prepped frames, expect
              good results with rank 32, 2000-3000 steps.

POST-TRAIN    Test LoRA in standard SDXL/Pony workflow with trigger word.
              Generate 20 test images across:
                Different poses (sitting, standing, leaning)
                Different scenes (indoor, outdoor, studio)
                Different lighting (warm, cold, dim, bright)
              Score consistency. If 80%+ are recognizable as the character,
              LoRA is shippable. Lower → reshoot or expand dataset.

ITERATION     Plan 2-3 train cycles before keeper. Add motion-derived
              frames in cycle 2 if first LoRA fails in I2V pipeline.

CONTRACT      Performer rights structure:
                Founding contributor credit
                Royalty on outputs (negotiated %)
                Veto on use cases outside agreed scope
                Body modification consent (specifically itemized)
                2257 records on file
```

---

# Refinement / upscale

## R-11: Ultimate SD Upscale tile pass

```
GOAL          Upscale a 1024×1024 image to 4K with detail enhancement.

ASSUMES       Ultimate SD Upscale custom node installed.
              Upscale model (4x_NMKD-Siax_200k or 4x-UltraSharp).

WORKFLOW      Image → UltimateSDUpscale
                upscale_model: 4x_NMKD-Siax (or similar)
                target_width: 4096
                tile_width: 1024
                tile_height: 1024
                tile_padding: 32
                mask_blur: 8
                tiled_decode: enabled
                seam_fix_mode: "Band Pass" (or "Half Tile")

SETTINGS      denoise: 0.2-0.35 (low = preserve detail, high = redraw)
              steps: 20-25
              cfg: 7.0
              sampler: dpmpp_2m / karras

EXPECTED      Wall time: 1-3 min per image at 4K target
              Quality: significant detail enhancement; works best on
                photo-real or detailed art; can over-process flat
                aesthetics

COMMON FAILS  - Visible seams between tiles → bump padding to 64, switch
                to "Half Tile" seam fix
              - Detail lost / over-smoothed → denoise too low; try 0.25
              - Image looks "AI-overdone" → denoise too high; drop to 0.2
```

## R-12: Face detailer chain (ADetailer-style)

```
GOAL          Fix small / distant / off-pose faces in generated images
              by re-rendering them at higher detail.

ASSUMES       Impact Pack (ComfyUI-Impact-Pack) installed.
              YOLOv8 face detection model.

WORKFLOW      Image → FaceDetailer (Impact)
                bbox_detector: YOLOv8 face model
                segm_detector: optional (for tighter masks)
                guide_size: 512 (face render resolution)
                feather: 5
                denoise: 0.4-0.6

SETTINGS      For full-body shots where face is small:
                guide_size: 768 → face re-renders at higher fidelity
                denoise: 0.5 typical
              For close-ups where face is already large:
                denoise: 0.3 (subtle enhancement, preserve identity)

EXPECTED      Adds 10-30 sec per detected face on RTX 4090.
              Significant quality boost for multi-person scenes.

COMMON FAILS  - Face identity changes → denoise too high; drop to 0.3
              - Visible boundary box → mask feather too low; raise to 8
              - Wrong face detected → use SAM (Segment Anything) with
                bbox prompt for more precise detection
```

## R-13: Frame interpolation (RIFE) for smoother video

```
GOAL          Increase video framerate (16fps → 32fps / 60fps) for
              smoother motion.

ASSUMES       VHS or RIFE-native nodes installed.

WORKFLOW      Video → RIFE Interpolation
                multiplier: 2× (32fps) or 4× (64fps)
                ckpt_name: RIFE v4.6 or v4.12

EXPECTED      Wall time: ~30-60 sec per 5-sec clip
              Quality: noticeable smoothness improvement
              Tradeoff: motion-blur artifacts on fast-moving subjects

ALTERNATIVES   FILM (Google) — slower, higher quality
               GIMM-VFI — newest, best quality, GPU-heavy

COMMON FAILS  - Ghosting on fast motion → use FILM instead of RIFE
              - Output file size huge → re-encode with ffmpeg at lower
                bitrate; 32fps video is 2× the bit cost of 16fps
```

---

# Advanced

## R-14: ReActor face-swap pipeline

```
GOAL          Lock a specific face onto a generated image / video frame.

ASSUMES       ComfyUI-ReActor-Node installed.
              Source face image (canonical reference).

WORKFLOW      Target Image (generated)
                → ReActor Face Swap
                   input_face: canonical reference image
                   source_faces_index: 0 (target's first detected face)
                   input_faces_index: 0 (use first face in reference)
                → Image OUT (face replaced)

USE CASES      - Multi-scene character consistency (same face every time)
              - Train-with-modified-face: generate body content with random
                faces, swap in canonical face post-generation
              - Composite character production (R-8 narrative video drift fix)

COMMON FAILS  - Face swap looks pasted → use GFPGAN or CodeFormer face
                restoration as post-process
              - Wrong face detected → multiple faces in target; specify
                source_faces_index correctly
              - Identity drift over video → apply ReActor to every Nth
                frame, not just first
```

## R-15: Dual-model HighNoise / LowNoise sampler split

```
GOAL          Use Wan 2.2's intended dual-model pipeline cleanly.

CONCEPT       Wan 2.2 14B trains TWO specialist UNets:
                HIGH-noise: structural / early diffusion steps
                LOW-noise: detail / late diffusion steps
              The full pipeline runs them sequentially, each on its
              portion of the noise schedule.

SIMPLE        Two KSampler (Advanced) nodes in series.
PATTERN       KSampler #1 uses HIGH model, samples from full noise to
              intermediate sigma. KSampler #2 uses LOW model, continues
              from there to clean latent.

CONFIGURATION KSampler #1 (HIGH model):
                start_at_step: 0
                end_at_step: 10 (of total 20)
                add_noise: enable
                return_with_leftover_noise: enable
              KSampler #2 (LOW model):
                start_at_step: 10
                end_at_step: 20
                add_noise: disable
                return_with_leftover_noise: disable

CFG MATCHING  Both samplers should use same CFG value. Same prompt
              conditioning. Different MODEL only.

ADVANCED      For finer control, use SplitSigmas + SamplerCustomAdvanced
PATTERN       to handoff at a specific sigma rather than step count.
              Required for advanced ResAdapter or scheduler experiments.

WHY THIS       Wan 2.2 14B is trained for this split. Running it as a
PATTERN        single-stage with only one of the two models is suboptimal
              (use the merged 5B model instead if you want single-stage).
```

## R-16: Cross-stage composition (T2I → I2V → upscale → interpolate)

```
GOAL          Production-quality short video from a text prompt only.

PIPELINE      Stage 1: Text → Image
                R-1 or R-2 to generate a high-quality 1024×1536 still.
                Validate the still is the character/scene you want before
                proceeding.

              Stage 2: Image → Video
                R-7 (with lightx2v for iteration speed) to generate 5-sec clip.
                Test at low resolution / short length first (512×1024 × 49
                frames) to validate motion direction before scaling up.

              Stage 3: Multi-segment if needed
                R-8 if you need >7 seconds.

              Stage 4: Upscale per frame
                R-11 applied to each video frame (or use a video-specific
                upscaler like Topaz Video AI for better temporal coherence).

              Stage 5: Interpolate
                R-13 to bump from 16fps → 32fps for smoother playback.

              Stage 6: Encode
                ffmpeg final encode to h264 or h265 at target bitrate.

EXPECTED      End-to-end wall time on RTX 5090 Laptop:
                ~15 min for 5-sec output (without upscale + interpolate)
                ~25-30 min including upscale + interpolate

NOTE          Each stage has its own failure modes. Validate each output
              before moving to the next — re-running upstream is expensive
              if you find an issue in stage 5.
```

---

# Workflow generation / patching (added 2026-05-12)

## R-17: Generate N-clip chained workflow from a single-segment template

```
GOAL          Take a working single-clip I2V workflow (V2b-class, with timer
              stripped) and stamp out a chained N-segment version where each
              segment uses the previous segment's last frame as its
              start_image. One queue → N webm clips.

ASSUMES       Working V2b single-segment workflow saved as JSON, e.g.:
                image_to_video_wan22_14B_V2b_NoTimer.json
              NarrativeStitcher repo: C:\ComputerSource\NarrativeStitcher
              Python 3.10+ in PATH.

WORKFLOW      Two files:
                generate_n_clip_workflow.py — the generator (Python)
                prompts.txt                 — your per-segment prompts

              prompts.txt format (PREFERRED — multi-line aware):

                # Multi Clip Generator output — Untitled
                # Generated 12 segments
                # Edit this file and re-run the generator to update the workflow.

                # Segment 1
                instagirl_lynn, young blonde woman fully nude standing beside
                warm-lit bedroom bed, recognizing her lover at the door,
                ...prompt continues across as many lines as you want...

                # Segment 2
                instagirl_lynn, ...

              The '# Segment N' header is the record delimiter. Lines between
              headers are accumulated into one prompt per segment, joined
              with a single space. Legacy one-prompt-per-line format also
              still works if no headers are present.

              Generator call:

                python C:\ComputerSource\NarrativeStitcher\generate_n_clip_workflow.py \
                    --template "C:\Users\danox\Documents\ComfyUI\user\default\workflows\InTest\image_to_video_wan22_14B_V2b_NoTimer.json" \
                    --output   "C:\Users\danox\Documents\ComfyUI\user\default\workflows\InTest\image_to_video_wan22_14B_Untitled_12clips_NoTimer.json" \
                    --title    "Untitled" \
                    --segments 12 \
                    --prompts  "C:\Users\danox\Documents\ComfyUI\user\default\workflows\InTest\image_to_video_wan22_14B_Untitled_12clips_prompts.txt"

SETTINGS      --segments N controls the chain length. Wall time scales
              roughly linearly with N. For 12-segment lightx2v: 2-2.5 hr.
              For 12-segment no-lightx2v 24-step: 10-12 hr.

EXPECTED      Output JSON loads into ComfyUI as a single workflow with
              N parallel-looking branches, all sharing models / LoRAs /
              CLIP / VAE, each branching at WanImageToVideo with its own
              positive prompt. Outputs save as:
                <ComfyUI output dir>/<title>/clip_01.webm
                <ComfyUI output dir>/<title>/clip_02.webm
                ...

VERIFY        After generation, grep the output JSON for one of your prompt
              tokens to confirm substitution worked:

                grep -c "instagirl_lynn" image_to_video_wan22_14B_Untitled_12clips_NoTimer.json

              Expect a count equal to N (one per CLIPTextEncode positive
              node). Zero = parser failed; see Pitfalls "Prompts visible
              in source file but missing/fragmented in generated JSON."

COMMON FAILS  - prompts.txt parsed as one-per-line when you have multi-line
                prompts → grep returns 0 for tokens that should be in every
                segment. Check NarrativeStitcher v0.0.3+ — earlier versions
                had this bug.
              - Wrong template (V3-style chained instead of V2-style single)
                → generator outputs garbage. Template MUST be single-segment.
              - Timer nodes still in template → generated JSON has 12×
                timer overhead. Use the *_NoTimer variant of your template.
```

## R-18: Batch-patch steps and CFG across all KSamplers in a chained workflow

```
GOAL          Bulk-update steps and CFG across every KSampler node in a
              chained N-clip workflow. Use case: generated a 12-clip JSON
              with whatever the template had (often 4-step lightx2v
              defaults) and want to switch the entire chain to 20-step
              non-lightx2v before queueing.

ASSUMES       The generated chained workflow JSON.
              C:\ComputerSource\Scripts\patch_v3b_steps_cfg.py present.

WORKFLOW      One-shot CLI:

                python C:\ComputerSource\Scripts\patch_v3b_steps_cfg.py \
                    "C:\Users\danox\Documents\ComfyUI\user\default\workflows\InTest\image_to_video_wan22_14B_Untitled_12clips_NoTimer.json" \
                    20 \
                    3.0

              Args: <workflow.json> <new_steps> <new_cfg>

              Behavior:
                - Backs up the original to <workflow.json>.bak.
                - Walks all nodes; for every node whose type contains
                  "KSampler", updates widgets_values[3] (steps) and
                  widgets_values[4] (cfg).
                - Re-writes the workflow JSON in place.
                - Prints a per-node diff (old → new).

              KSamplerAdvanced widgets_values layout (for reference):
                [0] add_noise           'enable' / 'disable'
                [1] noise_seed          int
                [2] control_after_gen   'randomize' / 'fixed'
                [3] steps               int       ← patched
                [4] cfg                 float     ← patched
                [5] sampler_name        'euler' / 'dpmpp_2m' / etc
                [6] scheduler           'simple' / 'karras' / etc
                [7] start_at_step       int
                [8] end_at_step         int
                [9] return_with_leftover_noise  'enable' / 'disable'

SETTINGS      For 12-clip narrative video, recommended combinations:

                Fast iteration draft:    steps=4,  cfg=2.0  + lightx2v LoRA
                                          (~2 hr for 12 segments)

                Quality production:      steps=20, cfg=4.5  no lightx2v
                                          (~8-10 hr for 12 segments)

                Max quality hero pass:   steps=24, cfg=5.5  no lightx2v
                                          (~10-12 hr for 12 segments)

EXPECTED      Output:
                Backup: image_to_video_..._12clips_NoTimer.json.bak
                Found 24 KSampler nodes
                  node id=14: steps 4 -> 20, cfg 2.0 -> 3.0
                  node id=15: steps 4 -> 20, cfg 2.0 -> 3.0
                  ...
                Patched 24 KSampler nodes

              (24 KSamplers = 12 segments × 2 branches each, HIGH + LOW.)

COMMON FAILS  - "widgets_values too short" warnings → some KSampler nodes
                are non-Advanced variants with shorter arrays. Script
                skips them; if you actually have base KSampler instead
                of KSamplerAdvanced, the indices differ.
              - Re-running on already-patched file: harmless, just updates
                again. The .bak is the FIRST run's backup; subsequent
                runs overwrite it.
              - Patched but ComfyUI still shows old values: workflow was
                already loaded in the browser. Re-open / reload the JSON
                in ComfyUI after patching.

LESSON        Hand-editing 24 KSampler widgets across a chained workflow is
              tedious + error-prone. A 20-line script that walks the JSON
              tree and patches by node-type-match pays off the first time
              you use it. Keep it next to your other workflow tools.
```

---

# Cross-references

- For diagnostics when a recipe fails: `ComfyUI_Pitfalls.md`
- For canonical reference on individual nodes/concepts: `comfyui_reference.md`
- For evaluation of external learning resources: `ComfyUI_Literature_Guide.md`
