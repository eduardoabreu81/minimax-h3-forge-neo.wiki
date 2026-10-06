# Roadmap and current limits

**Work in progress.** This is a working extension, not complete support for every H3 file or ComfyUI workflow. The plans below are not promises or dates.

## Works now (0.6.0)

Everything here was generated on an NVIDIA A40 (48 GB) with about 50 GB of system RAM; 0.5.0 was also tested on an RTX 4090 (24 GB).

- **Text to video with sound**, up to 15 seconds, on Forge Neo's own loader, samplers and memory management
- **First and last frame**: img2img picture as the first frame, ImageStitch Integrated picture as the last, or both
- **Reference pictures (Ref2VA)**: up to 9 pictures that define people, places and objects
- **16 GB cards with 32 GB of RAM** with the smaller set: weights stay file-backed in system RAM when they leave VRAM
- **ck attention** (`--use-ck-attention`), 3-10% faster
- **Still image** and **video without sound**
- The **h3** UI preset, **Frames** in place of Batch Size, Shift on the preset slider
- **Turbo LoRAs** (Comfy-Org FL2VA 8-step and Ref2VA 4-step), on the fly or merged
- **FastH3 8-step V2**, with full attention or its own sparse attention (VSA)
- **Community checkpoints** in supported formats (tested: H3 Eros Max beta5 INT8 and W4A8)
- The Comfy-Org, original MiniMax and Kijai INT8 video VAEs
- **Live preview**, sharp with **TAESD** (madebyollin's taeh3), **Never OOM Integrated**
- **Sparse Attention Integrated** with H3's prompt, pictures and soundtrack kept exact, and **FastH3's VSA**
- The **Audio shift** slider
- On-the-fly LoRAs that keep the INT8 layers quantized
- **Safe model switching**: H3 is released before Forge loads another model, so switching does not run out of RAM
- **24 GB cards** with Forge's own offloading (RTX 4090, 10-second clips up to 960×544)
- **Smaller files**: Kijai's W4A8 checkpoint, Merserk's INT4 text encoder, tsolful's mixed INT4/INT8 checkpoint, and **GGUF checkpoints** from Q2_K to Q8_0

## Next: control and references

With text, first frame and first/last frame done, the next phase is about steering the video:

- **Pose, depth and edge control** with [MiniMax-H3-Fun-Controlnet-Union](https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union) (Canny, Depth, HED, MLSD, Pose and video inpainting in one control branch)
- **Reference videos and audio** for Ref2VA: up to 3 video clips (`<Video N>`) and 3 audio clips (`<Audio N>`) next to the pictures

## Later: two-stage video ("hires fix" for video)

A quick draft at low resolution, then a 3D latent upscale and a short refinement (about 6 steps at denoise 0.4), as some ComfyUI workflows do. It gives a fast preview of the motion before spending time on the full size. It needs its own version of Forge's hires pass for H3's packed video+audio latent.

## Speed

- 960×544 and longer clips on 16 GB cards without Never OOM
- Merged LoRAs already cost nothing per step; on the fly they still cost about 10%

## Memory and smaller machines

Forge loads the checkpoint, text encoder and VAEs together: about 50 GiB with the INT8 set, about 31 GiB with the smaller set that runs on 24 GB cards. Loading the text encoder only while the prompt is encoded would cut the RAM needed during generation further, which is the way to 32 GB machines. Cards under 24 GB (16 and 12 GB, with GGUF checkpoints and Never OOM) come next. Each step needs measurements first.

A separate extension that releases replaced models early for **any** large model (Wan 2.2, Flux, Qwen-Image), not just H3, is also planned.

## More files

Each needs its own check before it is listed as working:

- The **NVFP4 AWQ text encoder** (refused today: prompts come out wrong in Forge)
- **GGUF text encoders**, which need Qwen3-VL's separate vision file for first and last frame
- The **full INT8 checkpoint** (needs more RAM)
- INT8 repacks of LoRAs
- The **larryvrh turbo LoRAs**, which need their own key mapping and the per-block `adaln_proj` layers

## More creative controls

- **Uploaded audio** that conditions the generation, rather than a soundtrack added afterwards
- First and last frame with Still image, and image editing from a first frame

## Principles

- UI and public documentation in English; features fit Forge's existing controls and the H3 panel, with a new tab only for a concrete reason.
- **Frames is the length, Steps is the quality.**
- Unsupported combinations get a clear message, never silent fallbacks.
- The model's own formats are kept as they are (for example `<Picture N>` for keyframes), without aliases.
- The extension never edits Forge Neo's files.

The [developer handover](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/HANDOVER.md) has the technical order of work.
