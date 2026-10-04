# Getting started

This guide describes version **0.2.0**. Text-to-video with audio, Still image and video without audio are verified on a GPU; first and last frame is implemented and waits for its first GPU check.

## Install once

1. Update Forge Neo (the `neo` branch; tested with revision `97b26fb` of 2 October 2026).
2. In Forge Neo, open **Extensions → Install from URL**.
3. Install `https://github.com/eduardoabreu81/minimax-h3-forge-neo` and restart the WebUI. Nothing is installed into Forge's Python environment.
4. Check the console: `[MiniMax H3] native backend enabled` means it is ready. If it says Forge Neo is too old, update Forge Neo and restart.
5. Download the four tested files listed in the [README](https://github.com/eduardoabreu81/minimax-h3-forge-neo#installation) into Forge's model folders, make sure **FFmpeg** is available, then refresh the model list.

The four files total about **50 GiB**: the H3 checkpoint, the Qwen3-VL text encoder, the video VAE and the audio VAE, all from Comfy-Org. The original MiniMax VAEs work too. The measured setup used an NVIDIA A40 (48 GB) with 50 GB of system RAM; smaller machines are untested.

A model labelled H3 on Civitai is not automatically compatible. The [installation guide](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/INSTALLATION.md) lists what was checked and what is refused.

## Make your first video

1. Pick the **h3** UI preset: Res Multistep, Simple, 20 steps, CFG 1, Shift 12.
2. Select the **H3 checkpoint** in Forge's normal checkpoint selector.
3. Under **VAE / Text Encoder**, select all three components: **text encoder, video VAE and audio VAE**.
4. Open the **MiniMax H3** panel. Keep **Output** on **Video** and **Include generated audio** on.
5. Enter a prompt describing the scene and its sounds. Use a small size and few frames for the first check.
6. Click Forge's usual **Generate** button.

The MP4 appears in Forge's usual result area. Keep it with its JSON sidecar, which records the settings.

A tested starting point is **640×384, 22 Frames, seed 123**:

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

That clip lasts about **0.92 seconds** and took **53.5 seconds** on the A40, model loading included. [The original 0.1.2 bird test](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bird-Smoke-Test) has the same prompt.

## Set length and size

**Frames is the video length control.** It replaces Batch Size while an H3 checkpoint is selected and shows the duration. Steps stays the denoising control. Batch Count stays at one.

H3 uses **24 FPS** and a **17n + 5 frame grid**, up to 362 frames:

| Frames | Native duration |
| ---: | ---: |
| 22 | About 0.92 s |
| 124 | About 5.17 s |
| 158 | About 6.58 s |
| 362 | About 15.08 s |

Width and Height must be **multiples of 32**, with a minimum of 64. The model's native canvas is 1344×768; tested sizes include 640×384, 448×672 and 576×1024.

## Start from a picture (preview)

- **First frame:** use **img2img**. The input image becomes the first frame; Forge's **Resize mode** fits it to the output size. Denoising strength is not used.
- **Last frame:** turn on **ImageStitch Integrated**, which Forge Neo already has, and add one image to its gallery. In img2img you get both ends; in txt2img, the last frame only.

This works the way Forge Neo handles Wan 2.2. It is covered by tests but has not run on a GPU yet, so expect rough edges.

## Faster drafts

- A **turbo LoRA** (for example `minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16` in `models/Lora`) with `<lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>` in the prompt and **8 steps** roughly halves the time. Sound is weaker at 8 steps; use 12 or more when there is speech.
- Each step is about 50% slower with a LoRA loaded, so the gain comes from the step count.

## Sound and memory

- Describe sounds explicitly, such as birdsong, rushing water, footsteps or wind. Mention whether you want music or dialogue.
- **Include generated audio** controls sound in the MP4. Turning it off does not skip H3's joint audio computation.
- Forge manages memory as for any model. **Never OOM Integrated** ran a six-second clip in about 22 GB of VRAM; **Sparse Attention Integrated** speeds up long clips.
- Forge loads all four files together, about 50 GiB; with less system RAM, loading or switching models can fail.

[Examples and measured times](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples-and-Benchmarks) · [Current limits and roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap)
