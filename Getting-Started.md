# Getting started

This guide describes preview **0.1.2** and its verified **text-to-video with audio** path. Image-to-video and Still image controls are present, but real generation checks for those modes remain pending.

## Install once

1. In Forge Neo, open **Extensions → Install from URL**.
2. Install `https://github.com/eduardoabreu81/minimax-h3-forge-neo` and restart the WebUI.
3. Allow the first startup to install the H3 runtime automatically. It uses Forge's own Python environment, needs internet access and preserves core package versions. Later startups skip installation when the required packages are present. If setup reports a problem, consult the [setup and troubleshooting guide](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/INSTALLATION.md#install-on-forge-neo).
4. Download the four tested model components and the original processor/tokenizer assets listed in that guide. Make sure **FFmpeg** is available, then restart Forge and refresh the model list.

The four model files total about **55 GiB**. The measured setup used an NVIDIA A40 advertised with 48 GB VRAM and 50 GB allocated system RAM. Requirements on smaller GPUs have not been established.

Use the tested INT8 components first. The video and audio VAEs must be the **original FL2VA versions**; their filenames need to be distinct. Converted VAEs from some Comfy workflows do not match the current backend. A Civitai model labelled H3 is not automatically compatible.

If your environment differs, check the [detailed setup guide](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/INSTALLATION.md) before changing packages or downloading weights.

## Make your first video

1. Select the **H3 checkpoint** in Forge's normal checkpoint selector.
2. Under **VAE / Text Encoder**, select all three additional components: **text encoder, video VAE and audio VAE**.
3. Open the **MiniMax H3** panel. Set **Output** to **Video**, enable **Include generated audio**, and choose **Economical** memory usage.
4. Enter a prompt describing the scene and its sounds. Use a small resolution and short frame count for the first check.
5. Set **Euler**, **Simple**, **CFG 1** and **20 Steps**. Click Forge's usual **Generate** button.

The output MP4 appears in Forge's usual result area. Keep the MP4 and its JSON sidecar, which records the generation settings.

A tested starting point is **640×384, 22 Frames, seed 123** with:

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

That clip lasts about **0.92 seconds**. On the measured A40, the full request took **5 min 12 s**, including loading, generation and export. [Watch or download the original test](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bird-Smoke-Test).

## Set length and size

**Frames is the video length control.** It replaces Batch Size while H3 video output is selected. Steps remains the denoising control; increasing Steps does not set the duration. Batch Count stays at one.

H3 uses **24 FPS** and a **17n + 5 frame grid**, up to 362 frames in this preview:

| Frames | Native duration |
| ---: | ---: |
| 22 | About 0.92 s |
| 124 | About 5.17 s |
| 141 | About 5.88 s |
| 158 | About 6.58 s |
| 362 | About 15.08 s |

Width and Height must be **multiples of 32**, with a minimum of 64. Tested sizes include 640×384, 448×672 and 576×1024.

For an exact six-second delivery, the showcased test generated 158 frames and was trimmed to 144 frames afterward. Its requested 440×652 size was obtained by cropping a native 448×672 render. These finishing edits are **manual postprocessing**, rather than automatic extension controls.

## Sound and memory

- Describe sounds explicitly, such as birdsong, rushing water, footsteps or wind. Mention whether you want music or dialogue.
- **Include generated audio** controls sound in the exported MP4. Turning it off does not skip H3's joint audio computation.
- The measured clips used **Economical** memory usage. The **Automatic** option is also present, but the published benchmarks do not compare the two modes.
- Long clips and larger sizes cost time and memory. Fixed seeds and short previews make comparisons easier.

[Examples and measured times](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples-and-Benchmarks) · [Current limits and roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap)
