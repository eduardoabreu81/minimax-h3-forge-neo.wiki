# Roadmap and current limits

**Work in progress:** this is a working experimental extension, not complete support for every H3 model or ComfyUI workflow. The items below describe planned work; they are not promises or delivery dates.

## Verified now (0.2.0)

- Text-to-video **with generated audio** on Forge Neo's own loader, samplers and memory management, 3.7x to 5.8x faster than 0.1.2.
- **Still image** and **video without audio**.
- Native model selectors, prompt, size, seed, CFG, Steps, Shift and result area, with a compact H3 panel and the **h3** UI preset.
- Separate **Frames** and **Steps** controls.
- The Comfy-Org and original MiniMax VAEs; pruned INT8, w6a8 and fp8 checkpoints; turbo LoRAs.
- Never OOM Integrated and Sparse Attention Integrated; switching between H3 and ordinary checkpoints.

## Next: the first GPU check of first and last frame

**First and last frame** is implemented: the img2img input image is the first frame, and a last frame comes from Forge Neo's **ImageStitch Integrated** gallery, as Forge Neo does for Wan 2.2. Tests replay Forge's generation order on a CPU, but the conditioning quality, the time cost and pictures that were not made by H3 still need a real GPU run. The same session repeats the text-to-video checks, compares turbo at 8 and 12 steps and measures system RAM.

## Then: memory

Forge loads the checkpoint, text encoder and VAEs together, about 50 GiB with the tested files. Loading the text encoder only while the prompt is encoded would make 32 GB machines possible; it touches the most delicate part of the loader, so it comes after RAM measurements. After that, 24 GB cards with Never OOM, then smaller ones.

## Speed

- Faster steps with LoRAs: today Forge computes LoRA-patched INT8 layers in full precision, about 50% slower per step.
- Turbo presets for drafts (8 steps) and for speech (12 steps).
- Live preview while generating.
- Faster attention kernels, keeping the sound and text rows exact.

## Expand compatible models

The goal is a growing list of **tested file combinations**, community files included when their layout and format are supported. A Civitai title or filename alone cannot establish compatibility. Candidates: the NVFP4 AWQ text encoder (refused today: it encodes prompts wrongly in Forge), the INT8 video VAE, the full INT8 checkpoint, GGUF and W4A8. Each needs its own GPU check.

## More creative controls

- Multiple image references, numbered as the model expects.
- Uploaded speech or music **conditioning the generation**, rather than a soundtrack added afterwards.
- Image editing from a first frame, and Still image with keyframes.
- FastH3, with its own sparse-attention schedule.

## Keep the Forge experience

UI and public documentation stay in English. Features fit the existing Forge controls and the H3 panel; a new tab needs a concrete reason. Frames stays the length control, with Steps for denoising. Unsupported combinations are explained clearly. The extension never edits Forge Neo's files.

The [developer handover](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/HANDOVER.md) has the validation order and the technical details.
