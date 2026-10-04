# Roadmap and current limits

**Work in progress.** This is a working extension, not complete support for every H3 file or ComfyUI workflow. The plans below are not promises or dates.

## Works now (0.3.0)

Everything here was generated on an NVIDIA A40 (48 GB) with about 50 GB of system RAM.

- **Text to video with sound**, up to 15 seconds, on Forge Neo's own loader, samplers and memory management
- **First and last frame**: img2img picture as the first frame, ImageStitch Integrated picture as the last, or both
- **Still image** and **video without sound**
- The **h3** UI preset, **Frames** in place of Batch Size, Shift on the preset slider
- **Turbo LoRAs** (Comfy-Org, larryvrh), on the fly or merged
- **FastH3 8-step V2** with full attention
- **Community checkpoints** in supported formats (tested: H3 Eros Max beta5 INT8 and W4A8)
- The Comfy-Org, original MiniMax and Kijai INT8 video VAEs
- **Live preview** (RGB), **Never OOM Integrated**, **Sparse Attention Integrated**
- **Safe model switching**: H3 is released before Forge loads another model, so switching does not run out of RAM

## Being checked

- The **taeh3 TAESD preview**: implemented; on the GPU test no preview image was captured yet. The RGB preview works meanwhile.

## Next: two-stage video ("hires fix" for video)

A quick draft at low resolution, then a 3D latent upscale and a short refinement (about 6 steps at denoise 0.4), as some ComfyUI workflows do. It gives a fast preview of the motion before spending time on the full size. It needs its own version of Forge's hires pass for H3's packed video+audio latent.

## Speed

- **Turbo and FastH3 presets** (8 steps, Shift 6 or 10), with a warning below 544p
- **Faster LoRA steps:** today Forge computes LoRA-patched INT8 layers in full precision, about 42-50% slower per step
- **FastH3's sparse attention (VSA)**, which it was trained with
- **SageAttention**, and sparse attention that keeps the text and audio parts exact, as ComfyUI does
- A configurable **audio shift** (fixed at 3 today)

## Memory and smaller machines

Forge loads the checkpoint, text encoder and VAEs together, about 50 GiB. Loading the text encoder only while the prompt is encoded would cut the RAM needed during generation by about half, which is the way to 32 GB machines. After that: 24 GB cards with Never OOM, then smaller ones. Each step needs measurements first.

A separate extension that releases replaced models early for **any** large model (Wan 2.2, Flux, Qwen-Image), not just H3, is also planned.

## More files

Each needs its own check before it is listed as working:

- The **NVFP4 AWQ text encoder** (refused today: prompts come out wrong in Forge) and community INT4 text encoders
- The **full INT8 checkpoint** (needs more RAM) and **GGUF** files
- INT8 repacks of LoRAs

## More creative controls

- **Multiple reference pictures** (Ref2VA), numbered as the model expects
- **Uploaded audio** that conditions the generation, rather than a soundtrack added afterwards
- First and last frame with Still image, and image editing from a first frame

## Principles

- UI and public documentation in English; features fit Forge's existing controls and the H3 panel, with a new tab only for a concrete reason.
- **Frames is the length, Steps is the quality.**
- Unsupported combinations get a clear message, never silent fallbacks.
- The model's own formats are kept as they are (for example `<Picture N>` for keyframes), without aliases.
- The extension never edits Forge Neo's files.

The [developer handover](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/HANDOVER.md) has the technical order of work.
