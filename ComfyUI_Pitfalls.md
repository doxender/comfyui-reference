# ComfyUI Pitfalls — symptom-organized diagnostics

**Built:** 2026-05-11. First-draft. Source: real-world debugging accumulated in production work. Companion to `comfyui_reference.md` (canonical reference) and `ComfyUI_Cookbook.md` (recipes).

**How to use this document:** find your *symptom* in the index, follow the diagnosis to the fix. Diagnosis-by-symptom is the inverse of most reference docs (organized by topic) — the right tool when you've already hit a wall and need to escape it, not when you're learning the field.

## Symptom index

```
Hardware / VRAM symptoms
   • TDR cascade → hard reboot
   • First-queue hang that looks frozen
   • OOM at workflow start
   • Workflow slow even on a capable GPU
   • Display freezes during generation (laptop / hybrid GPU)
   • Silent OOM hang (looks frozen, no error, no recovery)

LoRA wiring symptoms
   • LoRA loaded but produces no visible effect
   • SDXL / Pony LoRA "won't load" on Wan workflow
   • Wan video has motion artifacts after adding a LoRA
   • Character LoRA produces wrong face / body
   • Cross-contamination between multiple character LoRAs

Generation quality symptoms
   • Workflow ignores explicit prompt instructions
   • 4-step generation produces garbage
   • Model hedges / censors on explicit anatomy
   • Character LoRA fights base model rendering
   • Multi-character scenes have averaged faces
   • Compliance good but quality bad at 8-step lightx2v (the lightx2v ceiling)

Video-specific symptoms (Wan 2.2 / Hunyuan / CogVideoX class)
   • Character drifts across a single 5-sec clip
   • Temporal stutter / flicker / occasional black frames
   • Can't generate beyond 7.5 seconds (cliff at ~121 frames)
   • Multi-clip stitching has visible seam

Workflow / runtime symptoms
   • Generation works on first run, fails on the second
   • Same workflow JSON works on one machine, hangs on another
   • Output quality varies between runs at the same settings

Tooling / generator-script symptoms
   • Prompts visible in source file but missing/fragmented in generated JSON
   • NPI CLI -ExportProfiles produces no file (silent no-op)
   • PowerShell .ps1 script throws parse error on em-dash or other non-ASCII
   • MCG / generator banner shows wrong version after edits
```

---

# Hardware / VRAM symptoms

## TDR cascade → hard reboot

**Symptom:** Display freezes for ~2 seconds, then recovers; you see a flash of taskbar; repeats; eventually system hard-reboots without writing a minidump. Windows event log post-reboot shows `Microsoft-Windows-Kernel-Power 41` (Critical) + `EventLog 6008` ("unexpected shutdown"), and `Windows Error Reporting 1001` flushed *dozens* of `LiveKernelEvent` reports with bugcheck codes `0x117` (VIDEO_TDR_TIMEOUT_DETECTED), `0x141` (VIDEO_TDR_FAILURE), and display-subsystem hang codes (`0x1a8`, `0x1b8`).

**Root cause:** The display driver's command queue stalls for longer than the OS watchdog tolerance (default 2 seconds, controlled by `TdrDelay` registry value). dxgkrnl.sys forces a GPU reset. Your workload re-applies, the same stall recurs, the driver eventually gives up entirely (`0x141`), the desktop deadlocks, and the kernel can't write a minidump — hence no BSOD, just a hard reboot.

**Real-world causes (in priority order):**

```
1. Memory-pressure thrashing      VRAM full → driver spills to "shared GPU
                                   memory" (system RAM) → system RAM also
                                   under pressure → page-faults on
                                   GPU-mapped memory exceed the 2-sec window.
                                   THIS is what causes most TDR cascades on
                                   prosumer hardware in 2026. Not thermal.

2. Cross-adapter copy stalls       Laptop / hybrid GPU (Optimus): dGPU
                                   renders frames; copies to iGPU framebuffer
                                   via system RAM. Heavy preview + heavy
                                   compute + RAM pressure = display engine
                                   stall → TDR.

3. NVIDIA driver bug              Less common but real. Rolling forward or
                                   back a driver release sometimes fixes.

4. Thermal saturation             Sustained load throttles GPU → command
                                   latency spikes. Less common in 2026 than
                                   in 2022; modern thermal solutions hold up.

5. PSU sag / wrong wattage         Possible on desktop builds with under-
                                   sized PSU + 4090/5090-class GPU + spikes.
                                   Usually causes one-shot crashes, not
                                   cascades.
```

**Fix:**

```
Convert silent TDR → catchable OOM         NVIDIA Control Panel → Manage 3D
                                           Settings → Program Settings → add
                                           python.exe → CUDA - Sysmem Fallback
                                           Policy → "Prefer No Sysmem Fallback"

Raise TDR watchdog timeout                  Run as admin:
                                            New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers' \
                                              -Name TdrDelay -PropertyType DWord -Value 60 -Force
                                            New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers' \
                                              -Name TdrDdiDelay -PropertyType DWord -Value 60 -Force
                                            Reboot to apply. Remove for gaming.

Kill cross-adapter pressure                 Laptops: switch GPU mode to
                                            "Ultimate" / dGPU-only in vendor
                                            utility (Armoury Crate, etc.) —
                                            removes iGPU display path.

Disable live preview                         ComfyUI: --preview-method none
                                            Stops the cross-adapter copy
                                            pipeline for preview frames.

PyTorch allocator tuning                    Env var:
                                            PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True,max_split_size_mb:512,garbage_collection_threshold:0.8

ComfyUI conservative VRAM mode               Launch flag: --lowvram
                                            Streams weights per layer; slower
                                            per step but no swap thrashing.
```

The first three fixes alone resolve most TDR cascades on prosumer hardware.

## First-queue hang that looks frozen

**Symptom:** After adding new LoRAs or changing models, the first queue submission appears to hang on "Loading model" or "CLIP Encoder" for many minutes. No error message. GPU utilization may or may not show activity.

**Diagnosis:**

```
nvidia-smi -l 2     # poll every 2 seconds during the "hang"
```

```
GPU util > 0%, sustained          NOT HUNG — working through model weight
                                  fusion, CLIP encoder load (umt5_xxl is
                                  ~10 GB), or LoRA re-fusing. First-time
                                  load after model/LoRA changes is real
                                  work and can take 2-10 minutes.

GPU util ~0%, sustained          TRULY HUNG — usually VRAM exhaustion with
                                  Sysmem Fallback off, or PCIe bottleneck
                                  thrashing memory.
```

**Fix if truly hung:**

```
1. Launch ComfyUI with --lowvram     Forces conservative memory layout
2. Re-enable Sysmem Fallback         Temporarily, for first run to complete
3. Drop resolution one notch          Halves latent size; relieves pressure
4. Restart ComfyUI                    Cleans cached state that may be wedged
```

**Fix if working but slow:** patience. First run with new LoRAs takes longer. Second run of the same workflow is much faster (model weights cached, LoRAs pre-fused).

## OOM at workflow start

**Symptom:** ComfyUI displays a Python `torch.cuda.OutOfMemoryError` red node and stops the queue.

**Diagnosis:** This is actually the GOOD outcome (compared to a silent TDR). Means Sysmem Fallback is set to "Prefer No Sysmem Fallback" — when the driver can't fit the request, it errors cleanly instead of trying to swap to system RAM.

**Fix:** reduce one of:

```
Resolution                768×1536 → 512×1024
Length (video)            81 → 49 frames
LoRA stack depth          3 LoRAs → 1 LoRA
Step count                20 → 4 (if using lightx2v)
Batch size                 1 (already minimum)
```

Each reduction roughly halves the relevant VRAM cost.

## Workflow slow even on a capable GPU

**Symptom:** RTX 4090-class hardware taking 30-60 minutes for a 5-second video that should take 10-15 minutes.

**Common causes:**

```
1. Missing speed-up LoRA      Wan 2.2 / Flux have distilled step-reduction
                              LoRAs (lightx2v, Hyper). Steps=20 + CFG=5.5 +
                              dual-model = brutal compute. With lightx2v at
                              steps=4 + CFG=2.0, runtime drops 3-5×.

2. Default attention           PyTorch SDPA attention vs Sage Attention. Sage
                              is 1.3-1.6× faster on consumer cards.
                              pip install sageattention
                              Launch ComfyUI: --use-sage-attention

3. Preview overhead            Default TAESD preview decodes every step.
                              --preview-method none removes this.

4. Smart-memory thrashing       ComfyUI's default smart memory management
                              sometimes makes worse decisions than --lowvram
                              under specific stack configurations.
                              Try: --disable-smart-memory

5. CPU bottleneck              Rare on modern systems. Check Task Manager
                              CPU % during generation; should be <30%.
```

## Display freezes during generation (laptop / hybrid GPU)

**Symptom:** During a long ComfyUI run, the desktop becomes unresponsive periodically — cursor stutters, windows can't be dragged smoothly, browser scroll lags. The generation completes successfully but the system is brutal to use during.

**Cause:** Cross-adapter (Optimus) display path. The dGPU is fully committed to compute; the iGPU drives the panel; every frame the desktop tries to redraw competes with the dGPU→iGPU framebuffer copies.

**Fix:**

```
Best:    Switch laptop GPU mode to dGPU-only in vendor utility
         (ASUS Armoury Crate "Ultimate", Lenovo Vantage "Discrete",
         MSI Center "Discrete"). Reboot required. iGPU goes idle;
         dGPU drives display directly. No cross-adapter copies.

Partial: Disable ComfyUI live preview (--preview-method none).
         Reduces but doesn't eliminate the cross-adapter pressure.
```

---

# LoRA wiring symptoms

## LoRA loaded but produces no visible effect

**Symptom:** You added a LoRA via Load LoRA node, the workflow runs without errors, but the output looks identical to the no-LoRA version.

**Causes, in order of likelihood:**

```
1. Missing trigger word                Most LoRAs require specific token(s) in
                                       the prompt to activate. Check the LoRA's
                                       Civitai page for trigger words. Without
                                       them, the LoRA loads but has no signal
                                       to apply.

2. Strength too low                    Strength below ~0.3 is barely visible.
                                       Test at 0.7-0.8 first.

3. Base model mismatch                  LoRA trained for SDXL won't apply to
                                       Pony (different architecture variant
                                       even though both are SDXL-class).
                                       Check the LoRA's "Base Model" tag.

4. Wan dual-branch with single LoRA   Wan 2.2 has HIGH-noise + LOW-noise
                                       branches. A LoRA on only one branch
                                       gets stripped by the other branch's
                                       refinement. Need paired LoRAs (look
                                       for `-HIGH` / `-LOW` filename suffix)
                                       on BOTH branches.

5. CLIP path not wired                 Using regular LoraLoader (not Model-
                                       Only): both MODEL and CLIP must route
                                       through. Unconnected = node skips.
```

## SDXL / Pony LoRA "won't load" on a Wan workflow

**Symptom:** Loading a known-good SDXL or Pony LoRA into a Wan workflow either errors or has no effect on output.

**Cause:** **Different transformer architectures entirely.** SDXL / Pony are UNet-based; Wan 2.2 is DiT-based. The LoRA's weight tensors target named layers that don't exist in Wan's model. ComfyUI's LoraLoader either silently skips (no error, no effect) or errors out depending on version.

**Fix:** Use the LoRA in a separate SDXL/Pony image-generation workflow to produce a starting image, then feed that image into the Wan I2V workflow. Two-stage:

```
Stage 1 (SDXL or Pony workflow):
  Base model + Character/Style LoRA → still image at target aesthetic

Stage 2 (Wan workflow):
  Load Image: that still
  Prompt: motion description
  → video continues the aesthetic of the still
```

For Wan-native LoRAs, filter Civitai by `Base Model = Wan 2.2`. Small ecosystem, but exists.

## Wan video has motion artifacts after adding a LoRA

**Symptom:** Adding a LoRA to your Wan workflow produces visible motion artifacts — flicker, character morphing between frames, jelly-physics on body parts that should be solid.

**Most likely cause:** Only added LoRA on one branch of the dual-model pipeline.

**Fix:** Wan 2.2's dual-branch architecture requires the LoRA on BOTH `Load Diffusion Model` outputs (high-noise and low-noise). If the LoRA file is paired (`-HIGH` / `-LOW` suffix), apply matching half to matching branch. If it's a single file, apply it to both branches.

```
Load Diffusion Model (HIGH) → LoraLoaderModelOnly(LoRA-HIGH) → ModelSamplingSD3 → KSampler
Load Diffusion Model (LOW)  → LoraLoaderModelOnly(LoRA-LOW)  → ModelSamplingSD3 → KSampler
```

NEVER cross HIGH-half onto the LOW-noise branch (or vice versa) — produces severe motion artifacts.

## Character LoRA produces wrong face / body

**Symptom:** You loaded a character LoRA, the prompt includes its trigger word, but the output looks generic or wrong.

**Causes:**

```
1. Missing Pony quality tags         Pony-based LoRAs need `score_9, score_8_up,
                                     score_7_up` (or similar) at prompt start
                                     to function. Without them, Pony LoRA output
                                     is degraded across the board.

2. Wrong base model                  Pony LoRA needs Pony checkpoint, not
                                     vanilla SDXL. Pony Realism variants
                                     for photo-real aesthetic.

3. Strength too high                 Above 1.0, LoRA overpowers prompt features.
                                     Drop to 0.6-0.8 for character preservation
                                     with prompt flexibility.

4. Style LoRA conflict               If you also have a style LoRA loaded, it
                                     can override character features. Test
                                     character LoRA alone first.

5. Missing secondary trigger words   Some character LoRAs need multi-word triggers
                                     (e.g., "char_xyz, brown hair, freckles,
                                     tanned-skin"). Check the LoRA page; include
                                     ALL listed triggers.
```

## Cross-contamination between multiple character LoRAs

**Symptom:** Loaded two character LoRAs hoping for two characters in one scene. Output shows one averaged person — features mixed, neither character's face fully rendered.

**Cause:** Character LoRAs bias the ENTIRE model's face/body distribution. Stacking two means every face in the scene drifts toward the average of both.

**Fix (best to worst):**

```
A. Regional prompting + ControlNet masks    Define spatial regions where each
                                            LoRA applies. Hard to set up,
                                            fragile, but only true solution.

B. Two separate generations + composite     Generate each character separately,
                                            composite in DaVinci Resolve / Photo-
                                            shop. Loses interaction realism.

C. One character only                       Accept the limit; one character per
                                            generation, multi-character scenes
                                            done via composite work.
```

Wan video makes B and C cleaner because the I2V approach uses a START IMAGE — you can composite two characters in the still, then animate.

---

# Generation quality symptoms

## Workflow ignores explicit prompt instructions

**Symptom:** You wrote a specific prompt ("woman places hand on belly, slides hand down to thighs"). The output executes generic motion but doesn't follow the specific instruction.

**Causes in priority order:**

```
1. CFG too low                Default lightx2v config CFG=1.0 has minimal
                              prompt amplification. For specific multi-step
                              instructions, CFG=1.5-2.5 is needed.

2. Length too short            Multi-step instructions need temporal room.
                              "Place, slide, end position" = 3 actions; at
                              16fps, 49 frames (3 sec) leaves ~1 sec per
                              action. Bump to 81 frames (5 sec).

3. Soft anatomy filtering      For NSFW work, base Wan 2.2 has under-
                              representation of explicit content. Even with
                              CFG=5.5, model hedges. Need NSFW LoRA on both
                              branches.

4. Prompt structure             Wan responds better to comma-separated visual
                              phrases than narrative sentences:
                              BAD:  "She places her hand on her belly and slides it down"
                              GOOD: "woman, hand on belly, hand slides down, hand reaches thighs"
```

## 4-step generation produces garbage

**Symptom:** You dropped sampler steps from 20 to 4 expecting a speedup; output is unrecognizable noise or extreme artifacts.

**Cause:** You're running a standard model at 4 steps. That's not enough denoising iterations. Standard Wan 2.2 needs 20-30 steps.

**Fix:** 4-step inference requires a specifically-distilled LoRA pair:

```
wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
```

These are step-distillation LoRAs that convert Wan 2.2 into an effective 4-step model. Loaded on both branches (chain after your other LoRAs in series), with CFG=1.0 (or 1.5-2.0 for stronger prompt adherence), 4 steps produces near-20-step quality.

WITHOUT the distillation LoRA, 4 steps is undersampling. WITH it, 4 steps is the designed mode.

## Model hedges / censors on explicit anatomy

**Symptom:** Prompt describes explicit content. Model executes general motion but specifically AVOIDS rendering anatomy clearly — clothing materializes, body parts blur, the camera "happens" to cut away.

**Cause:** Base Wan 2.2 (and most general-purpose video models) under-represents explicit content in training. The model knows what the words mean but generates safe alternatives.

**Fix:** Add an NSFW LoRA on BOTH branches of Wan 2.2:

```
Load Diffusion Model (HIGH) → LoraLoader(NSFW LoRA HIGH @ 0.7-0.8) → ModelSamplingSD3
Load Diffusion Model (LOW)  → LoraLoader(NSFW LoRA LOW  @ 0.7-0.8) → ModelSamplingSD3
```

If you only LoRA the high-noise branch, the low-noise refinement strips the anatomy back out — clothing reappears in the final frames. Both branches MUST have the LoRA applied with the matching half (HIGH on HIGH, LOW on LOW).

Find Wan 2.2 NSFW LoRAs via Civitai filter `Base Model = Wan 2.2`. Quality varies; test at strength 0.5 first.

## Character LoRA fights base model rendering

**Symptom:** Character LoRA is loaded with correct triggers, but face renders look "off" — wrong proportions, blurry, or characteristics fighting each other.

**Causes:**

```
1. Strength conflict           Two LoRAs both modifying face → fight. Reduce
                              one to 0.5, keep other at 0.8.

2. Style entanglement          Character LoRA trained mostly on one style;
                              you're trying to render in another. Either
                              reduce strength (0.5-0.6) or accept the
                              training-style aesthetic.

3. Prompt overload             Detailed prompt features (specific clothing,
                              specific scene) compete with LoRA features.
                              Simplify prompt to test if LoRA renders cleanly
                              alone first.
```

## Multi-character scenes have averaged faces

(See "Cross-contamination between multiple character LoRAs" above.)

---

# Video-specific symptoms

## Character drifts across a single 5-sec clip

**Symptom:** Within one I2V clip, the character looks consistent at the start but morphs by the end — face shifts, body proportions change.

**Cause:** I2V starts from a single still and propagates motion. Without a character LoRA reinforcing identity each frame, the model's identity signal weakens over time.

**Fix:**

```
1. Add character LoRA on both branches      Reinforces identity per frame
2. Use ReActor face-swap node                Locks face to canonical reference
                                              image per frame
3. Shorter clip                              49 frames (3 sec) drifts less than
                                              81 (5 sec); 121 (7.5 sec) drifts
                                              most
4. Stronger LoRA strength                    Try 0.9 if 0.7-0.8 isn't holding
```

## Temporal stutter / flicker / occasional black frames

**Symptom:** Video has visible per-frame inconsistencies — flicker, sudden contrast shifts, or completely black frames mid-sequence.

**Cause:** Almost always a *frame count off the 4n+1 grid*. Wan 2.2's 3D-VAE has a temporal compression stride that wants frame counts of `4n+1` (49, 65, 81, 97, 113, 121). Off-grid lengths (50, 80, 100) produce stitching artifacts at the latent boundaries.

**Fix:** Set length to one of: `49, 65, 81, 97, 113, 121`. Don't be tempted by "round numbers" — the math dictates the supported lengths.

## Can't generate beyond 7.5 seconds (cliff at ~121 frames)

**Symptom:** Length=161 (10 sec) or higher produces visible quality degradation, motion stutters, or extended black frames at the end.

**Cause:** Wan 2.2 14B I2V was trained up to ~121 frames. Beyond that is off-distribution territory. Even on infinite-VRAM hardware, the model itself produces lower-quality output past its training horizon.

**Fix:** **Last-frame stitching.** Generate Clip A (5 sec). Extract its last frame. Use that as the start image for Clip B. Concatenate the two clips. Result: 10-sec continuous video, each clip within trained-quality envelope.

```
Tools needed:
  ImageBatchGetItem (VHS) — extract single frame from video
  VHS Video Combine — concatenate clips
  
Optional refinements:
  - Render Clip B starting 4 frames before Clip A's end, trim overlap
    when concatenating (smoother motion seam)
  - ReActor re-anchor at clip boundaries to prevent drift accumulation
  - Prompts can shift per clip for narrative motion
```

## Multi-clip stitching has visible seam

**Symptom:** You stitched two 5-sec clips into a 10-sec video. There's a visible moment where motion direction shifts, lighting changes slightly, or character identity wobbles.

**Causes:**

```
Motion-direction reset       Last frame of Clip A captures a pose; Clip B
                            picks up that pose but its motion vector starts
                            from neutral. The model doesn't inherit "she
                            was moving right" — only "she is in this
                            position right now."

Lighting drift               I2V slightly shifts color balance per clip.
                            Subtle but visible at the join.

Character drift              Each clip introduces small identity drift; the
                            boundary frame from Clip A may not match Clip B's
                            initial rendering of the same character.
```

**Fixes:**

```
Motion continuity prompts        For Clip B, add motion-direction context:
                                "continuing to walk forward, motion blur
                                on legs, hair flowing behind." Cues the
                                model to inherit momentum from the still.

Overlap blending                  Render Clip B starting from 4-8 frames
                                BEFORE the visible end of Clip A. Trim
                                overlap on concat. Smooths the motion
                                join because Clip B has lead-in frames.

Color match in post              DaVinci Resolve (free) → color-match
                                Clip B to Clip A. 5-min job. Eliminates
                                lighting drift.

ReActor re-anchor at boundary    Apply face-swap to first 3-5 frames of
                                Clip B using canonical face reference.
                                Prevents identity drift accumulation.
```

---

# Workflow / runtime symptoms

## Generation works on first run, fails on the second

**Symptom:** First queue completes successfully. Second queue with identical settings either hangs or errors.

**Cause:** ComfyUI's memory management didn't fully release state from the first run. Common with `--lowvram` mode or after many small workflow tweaks.

**Fix:**

```
1. Restart ComfyUI                Clean state, no cached weirdness.
2. Press "Refresh" in ComfyUI UI   Forces node-state refresh; clears some
                                  in-memory state without full restart.
3. Set --gpu-only flag            Avoids partial sysmem caching that can
                                  wedge.
```

## Same workflow JSON works on one machine, hangs on another

**Symptom:** Workflow runs cleanly on Machine A. Same JSON, hangs or errors on Machine B with similar specs.

**Causes:**

```
1. Different ComfyUI version         Node behavior changes between versions.
                                     Run `git log` in ComfyUI dir on both.

2. Different custom-node versions    VHS, Impact Pack, etc. have version-
                                     sensitive APIs. Custom nodes referenced
                                     in workflow may be different versions.

3. Different model file versions     "wan2.2_i2v_high_noise_14B" has multiple
                                     re-uploads. SHA hash differs. Different
                                     model files produce different outputs.

4. Different driver versions          NVIDIA driver bugs are version-specific.
                                     Worth checking even when "same hardware."

5. Different env vars                Particularly PYTORCH_CUDA_ALLOC_CONF and
                                     attention backend (Sage vs default).
```

## Output quality varies between runs at the same settings

**Symptom:** Identical workflow, identical seed, output looks different between two runs minutes apart.

**Cause:** Almost always non-deterministic ops in the model graph. Some Wan / Hunyuan ops use atomic adds that aren't bitwise-deterministic across runs.

**Fix:** Mostly unfixable. Mitigations:

```
1. Set torch CUDA deterministic mode    Marginal improvement; some ops still
                                        diverge. Slower.
                                        
2. Use the same seed                    You're probably already doing this.

3. Accept the variance                  Quality variance from non-determinism
                                        is usually small. Generate 2-3 takes
                                        of important shots.
```

---

# Tooling / generator-script symptoms

(Added 2026-05-12 from V3b 12-clip narrative-stitcher debugging.)

## Prompts visible in source file but missing/fragmented in generated JSON

**Symptom:** You have a `prompts.txt` (or YAML / JSON / whatever) feeding a multi-segment workflow generator. The source file clearly contains your identity token, your style tokens, your motion descriptions across N segments. The generated workflow JSON contains either NONE of those strings, or contains them broken into the wrong segments.

**Real-world example:** V3b 12-clip generator fed by a `prompts.txt` with 12 multi-line beats. After `grep "instagirl_lynn"` returned zero hits in the output JSON despite the token appearing in every segment of the source, the parser was reading **one prompt per line** while the source had multi-line prompts. 64 non-blank lines → trimmed to first 12 fragments → segments 1-12 became fragments of clip 1.

**Diagnostic rule:** when the symptom is "substitution failure," **interrogate the OUTPUT, not the SOURCE.** The kitchen looking clean doesn't mean the plate is right. Grep the JSON first. Grep the source second.

**Root cause class:** input-format mismatch between what the human pastes (multi-line, copy-paste-from-chat-with-line-wraps) and what the parser expects (one-record-per-line, or strict YAML, or whatever).

**Fix pattern:**

```
1. Define an unambiguous record delimiter the parser can detect.
   For text prompt files: '# Segment N' header lines.
   For YAML: list-of-strings format with explicit dashes.
   For JSON: array of objects.

2. Detect format by scanning for the delimiter:
   has_headers = any(seg_re.match(ln) for ln in lines)
   If detected → use multi-line accumulator.
   If not → fall back to legacy one-per-line (preserves old callers).

3. Accumulate content between delimiters, join with a single space
   to normalize chat line-wrap noise into single-line prompts.

4. Smoke-test the parser logic standalone before re-running the
   full generator. Print one prompt per parsed segment, length and
   first 60 chars; verify expected tokens are present.
```

**General lesson:** any time a tool takes a human-edited multi-record file as input, the parser must be **format-detection-aware** rather than assume-one-record-per-line. Multi-line content from chat copy-paste is the most common breakage source.

## NPI CLI `-ExportProfiles` produces no file (silent no-op)

**Symptom:** Running `nvidiaProfileInspector.exe -ExportProfiles "C:\path\to\out.nip"` returns to the shell with no error, no file created, no log output. Trying `-export` flag: same result.

**Root cause:** `nvidiaProfileInspector` v2.4.0.16 (and likely other versions) does not implement the `-ExportProfiles` CLI flag the way the docs imply. The flag is parsed but the export action is not wired. Silent no-op.

**Fix:** Use the GUI export path. Open NPI as admin → File menu → Export user-defined profiles → save to a known location. The GUI export DOES work in the same version that silently fails on CLI.

**For automation:** there is no clean CLI workaround in this NPI version. Either (a) accept the manual GUI step, or (b) drive NPI's UI programmatically (UI Automation / PrintWindow / AutoHotkey) — fragile, version-dependent, and probably more work than the manual step is worth.

**Cross-ref:** for the underlying NVIDIA setting NPI exposes (CUDA Sysmem Fallback Policy), see "Silent OOM hang" below and the TDR-cascade section above.

## PowerShell .ps1 script throws parse error on em-dash or other non-ASCII

**Symptom:** A `.ps1` script that looks fine in a code editor (em dashes, smart quotes, unicode) fails to parse in PowerShell 5.1 with errors like "Unexpected token" pointing at lines containing the non-ASCII characters.

**Root cause:** PowerShell 5.1 reads `.ps1` files as Windows-1252 (cp1252) by default if the file has no BOM. UTF-8 multi-byte sequences for em-dash (`—` = `0xE2 0x80 0x94` in UTF-8) get re-interpreted as three cp1252 characters (`â€"`), which breaks string parsing.

**Fix (in order of preference):**

```
1. Save the .ps1 file as ASCII-only.
   Replace em-dash (—) with double-hyphen (--) or hyphen (-).
   Replace smart quotes ("" '' ‘’) with straight quotes (' ").
   This is portable across all PowerShell versions and file encodings.

2. Save the .ps1 as UTF-8-with-BOM if you must keep non-ASCII chars.
   PowerShell 5.1 detects the BOM and reads as UTF-8 correctly.
   PowerShell 7+ defaults to UTF-8 even without BOM, but BOM works everywhere.

3. Don't use Set-Content / Out-File defaults to write .ps1 files
   from another script. They default to UTF-16 LE w/ BOM on 5.1,
   which is also fine for parser BUT triples the file size and
   confuses many editors. Explicit -Encoding utf8 or ascii.
```

**General lesson:** Claude (and other AI tools) tend to emit em-dashes for prose readability. When that prose is going INTO a .ps1 file, strip them at write time. Add a sanity check: if your scripts ever contain non-ASCII characters, set encoding explicitly.

## MCG / generator banner shows wrong version after edits

**Symptom:** You bumped a project version in code, but the tool's title bar / `--help` banner still shows the old version.

**Root cause:** Version string hardcoded in two places (e.g., the GUI module's title string AND a separate `__version__` constant). One got updated, the other didn't.

**Fix:** Single source of truth in a dedicated `_version.py` file:

```python
# _version.py
__version__ = "0.0.7"
```

Every other module imports it:

```python
from _version import __version__
TITLE = f"LoRADataPrep v{__version__}"
```

CHANGELOG should reference the same version. CI / pre-commit hook can enforce that `_version.py` and `CHANGELOG.md` top entry match.

---

# Hardware / VRAM symptoms (additions)

## Silent OOM hang (looks frozen, no error, no recovery)

**Symptom:** Workflow starts. Progress reaches a known node (KSampler #1, often). Nothing happens. No progress bar advance, no error, no Python traceback. GPU utilization may show some activity but throughput is near zero. Waiting 30+ minutes does not resolve.

**Root cause:** NVIDIA driver's **CUDA Sysmem Fallback Policy** is set to `0x00` (= "Prefer No Sysmem Fallback") — the default for most installs on prosumer hardware in 2026. When a CUDA allocation exceeds VRAM, instead of erroring cleanly OR spilling to system RAM, the driver attempts a third path that on many builds simply blocks indefinitely without surfacing the failure.

**This is different from the "OOM at workflow start" symptom above.** That one errors cleanly (good). This one hangs silently (bad).

**Diagnosis:** Check the setting via NVIDIA Profile Inspector:

```
1. Run nvidiaProfileInspector.exe AS ADMIN
2. Profile dropdown: select your python.exe profile (or _GLOBAL_DRIVER_PROFILE
   if you haven't created one for ComfyUI's python)
3. Find: "CUDA - Sysmem Fallback Policy" (under "5 - Common")
4. Current value: if it shows 0x00 = "Prefer No Sysmem Fallback" — this
   is the silent-hang condition.
```

**Fix:**

```
1. In NPI, set CUDA - Sysmem Fallback Policy to:
     0x02 = "Prefer Sysmem Fallback"   (recommended — slower but never hangs)
   OR
     0x01 = "Driver Default"            (varies by driver version; less predictable)

2. Click "Apply changes" (top-right green check).
3. Restart ComfyUI (no reboot needed).
4. Verify: re-run the workflow that hung. It should either complete or
   produce a clean torch.cuda.OutOfMemoryError instead of hanging.
```

**Trade-off:** Sysmem Fallback at 0x02 lets the driver spill CUDA allocations to system RAM when VRAM fills. This is **slower** (PCIe transfer is much slower than VRAM access) but **never silently hangs**. For a workstation doing long ML inference passes, predictable-slow is strictly better than silent-hang.

**If you want VRAM-only behavior** (catch OOM cleanly, no spillover): set to 0x00 and ALSO configure your workflow to fit comfortably within VRAM (lower resolution / fewer frames / `--lowvram` flag). The 0x00 setting is fine **if** you've pre-sized everything to fit. It's the unmanaged-overflow case that hangs.

---

# Generation quality symptoms (additions)

## Compliance good but quality bad at 8-step lightx2v (the lightx2v ceiling)

**Symptom:** You ran lightx2v 4-step LoRA pair, got mediocre quality, raised CFG from 1.0 → 3.0 to improve compliance, then raised steps from 4 → 8 to improve quality. Compliance is good now — the model is doing what the prompt asks. But quality looks **worse** than the 24-step no-lightx2v run from before: motion artifacts, slightly cartoonish detail, ghosting on body parts.

**Root cause:** lightx2v is a **step-distillation** LoRA — it compresses the denoising trajectory into 4 steps. Running it at 8 steps doesn't double the quality; it interpolates between the distilled checkpoints in a way the LoRA wasn't trained for. There's a **ceiling effect**: past ~6 steps, adding more steps under lightx2v adds wall-time without proportional quality gain, AND can introduce distillation-interaction artifacts (ghosting, motion stutter).

**Diagnostic:** if you find yourself thinking "I'll just add more steps to lightx2v to get better quality," you've already hit the ceiling. The LoRA is designed for 4-6 steps, not for "scale up gradually toward 20-step quality."

**Fix — three paths depending on what you actually need:**

```
PATH A — Speed > Quality (90% of clips, draft work):
  Keep lightx2v. Run 4-6 steps, CFG 1.0-2.0. Accept the quality envelope
  the distillation gives. ~10-12 min per 5-sec clip.

PATH B — Quality > Speed (hero shots, final output):
  Remove lightx2v entirely. Run 20-24 steps, CFG 4.5-6.0 (standard Wan CFG).
  ~50-60 min per 5-sec clip on a 24 GB RTX 5090 Laptop. Best quality.

PATH C — Middle ground:
  Remove lightx2v. Run 16-20 steps, CFG 4.0. ~40 min per clip. 95% of
  Path B quality at 75% of the wall time. Good for "important but not
  hero" shots.
```

**What does NOT work:** lightx2v + 8-12 steps + CFG 3.0 hoping to get "fast and good." You get the wall-time penalty of more steps AND the distillation-artifact penalty of running lightx2v out-of-design. Pick a lane.

**Verified 2026-05-12:** V2b workflow run at 8 steps + lightx2v + CFG 3.0 produced compliance-good but quality-bad output (visible ghosting, body-part stutter). Same workflow at 24 steps + no lightx2v + CFG 5.5 produced clean motion + clean anatomy. Difference: ~45 min vs ~12 min wall time.

---

# Cross-references

- For canonical reference on all topics: `comfyui_reference.md`
- For workflow recipes by use case: `ComfyUI_Cookbook.md`
- For evaluation of existing literature: `ComfyUI_Literature_Guide.md`
