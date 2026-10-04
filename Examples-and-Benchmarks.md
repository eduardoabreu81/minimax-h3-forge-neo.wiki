# Examples and benchmarks

These three videos were generated **inside Forge Neo with audio** with extension 0.1.2 and the standard INT8 H3 components, through Forge's actual Generate callback. Version 0.2.0 runs the same prompts on Forge Neo's own backend, much faster; its times are in the first table below.

## Native backend times (0.2.0)

Measured on **2026-10-03** on **one NVIDIA A40 (48 GB) with 50 GB of system RAM**, model loading included, with the Comfy-Org INT8 model and text encoder and the Comfy-Org VAEs. 24 FPS, stereo audio, CFG 1.

| Clip | Size and frames | Settings | 0.2.0 | 0.1.2 |
| --- | --- | --- | ---: | ---: |
| Bird | 640×384, 22 frames | Euler, 20 steps | 53.5 s | 312.3 s |
| Laundromat | 448×672, 158 frames | Euler, 32 steps | 244.8 s | 903.2 s |
| Laundromat | 448×672, 158 frames | Res Multistep, 20 steps | 196.9 s | |
| Laundromat | 448×672, 158 frames | Turbo LoRA, Res Multistep, 8 steps | 108.0 s | |
| Neon alley | 576×1024, 362 frames | Res Multistep, 20 steps | 1628.1 s (27 min) | 4772.2 s (Euler, 32 steps) |
| Neon alley | 576×1024, 362 frames | Turbo LoRA, Res Multistep, 12 steps | 1073.2 s (18 min) | |

Noise now comes from Forge's RNG, so the pictures differ from the 0.1.2 clips below with the same seeds. The 20-step neon clip kept the story; the 12-step turbo one came out grainy and lost part of it. More measurements, including Never OOM and Sparse Attention, are in the [validation records](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/VALIDATION.md).

## Bird: the first audio smoke test

[![A small bird on a branch](https://raw.githubusercontent.com/eduardoabreu81/minimax-h3-forge-neo/main/.github/images/bird-smoke-test.jpg)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/bird-smoke-test.mp4)

[Watch or download the bird video](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/bird-smoke-test.mp4) · [Prompt and exact settings](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bird-Smoke-Test)

A **640×384**, 22-frame clip lasting about **0.92 seconds**, generated with 20 Steps. This was the first installation and export check, rather than a long demonstration of motion or sound synchronization.

## Neon alley and painted door

[![A doorway opens onto giant flowers](https://raw.githubusercontent.com/eduardoabreu81/minimax-h3-forge-neo/main/.github/images/neon-door-15s.jpg)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/neon-door-15s.mp4)

[Watch or download the 15-second video](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/neon-door-15s.mp4)

A vertical dark urban fantasy scene: a woman escapes a neon alley by painting a doorway into a surreal flower world. Native output was **576×1024**, 362 frames; the last two frames were removed to deliver exactly **15 seconds**. This is native 1K on the long edge, with no upscaling.

[Original prompt](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/prompts/neon-door-original.txt) · [Submitted prompt](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/prompts/neon-door-submitted.txt) · [Exact settings](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/CINEMATIC_SETTINGS.json)

The submitted prompt adapts the camera instructions to continuous movement and adds timing and natural-sound cues. The owner liked the result while noting that it did not follow every detail of the prompt.

## The laundromat torrent

[![A dog emerges with water from a washing machine](https://raw.githubusercontent.com/eduardoabreu81/minimax-h3-forge-neo/main/.github/images/laundromat-6s.jpg)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/laundromat-6s.mp4)

[Watch or download the six-second video](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/laundromat-6s.mp4)

A washing machine bursts open, releasing a torrent of water, clothes, fish, a swimming dog and finally a seal. Requested delivery was **440×652, six seconds**. Native output was **448×672, 158 frames**; delivery cropped four pixels from each side and ten from the top and bottom, then trimmed to 144 frames. There was no upscaling or time stretching.

[Prompt, settings and full benchmark](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/LAUNDROMAT_6S_BENCHMARK.md)

## Measured generation times (0.1.2)

All runs used **one NVIDIA A40, 48 GB advertised VRAM**, with **50 GB allocated system RAM**, 24 FPS, Euler, Simple, CFG 1, Economical memory usage and generated stereo audio. Tests took place on **2026-10-02**.

| Test | Native render | Delivered clip | Seed | Steps | Full request time | Sampled system GPU memory peak |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Bird | 640×384, 22 frames | About 0.92 s | 123 | 20 | 312.3 s (5 min 12 s) | 24.3 GiB |
| Neon alley | 576×1024, 362 frames | 576×1024, 15 s | 20261002 | 32 | 4772.2 s (79 min 32 s) | 26.1 GiB |
| Laundromat | 448×672, 158 frames | 440×652, 6 s | 20261003 | 32 | 903.2 s (15 min 3 s) | 24.6 GiB |

The measured request time includes loading, generation and native export. Delivery trimming/cropping took an additional **13.8 seconds** for the neon scene and **3.3 seconds** for the laundromat. Those finishing operations are not automatic extension features.

These are individual observations, not speed guarantees. Cache conditions were not controlled, and the three requests differ in more than duration. Sampled memory is not an instantaneous peak and does not establish compatibility with a 24 GB GPU.

## What was checked

The native and delivered MP4 files fully decode and contain nonzero stereo audio. Resolutions, frame counts, durations and file hashes were recorded. Decoding does not establish perfect prompt fidelity, motion quality or audiovisual synchronization; formal full-playback assessment remains pending.

The 0.1.2 setup used **Torch 2.8.0 with CUDA 12.8**, the standard **FL2VA INT8 ConvRot diffusion model and text encoder**, and the **original MiniMax video/audio VAEs**. Other quantizations, model families and smaller GPUs need their own tests.

Detailed [environment, model hashes and measurement method](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/BENCHMARKS.md) and [validation records](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/VALIDATION.md) are in the repository.
