# Performance and memory

Unless a section says otherwise, everything here was measured on **one NVIDIA A40 (48 GB VRAM)** with **about 50 GB of system RAM** (a 46.6 GiB container limit) on RunPod, between 3 and 4 October 2026. The [RTX 4090](#rtx-4090-24-gb), [4-bit format](#4-bit-formats-on-the-a40) and [attention and Ref2VA](#attention-turbo-samplers-and-ref2va) sections are from 5 October 2026. Forge Neo `97b26fb` (`neo-2.29.2`), Python 3.13, Torch 2.13 with CUDA 13.0, comfy-kitchen 0.2.36, PyTorch SDPA attention. These are individual measurements, not guarantees: other GPUs, drives and settings will differ.

## Generation times

Full request time through Forge's API, which runs the same processing as the Generate button. CFG 1 unless noted.

### Standard checkpoint, 20 steps

| Clip | Size | Frames | Sampler | Time |
| --- | --- | ---: | --- | ---: |
| Bird (model loading included) | 640×384 | 22 | Euler | 53.5 s |
| Bird, run again right after a cold start | 640×384 | 22 | Euler | 27.8 s |
| Laundromat | 448×672 | 158 | Res Multistep | 179.1-196.9 s |
| Laundromat | 448×672 | 158 | Euler, 32 steps | 244.8 s |
| Night train, first frame | 1152×768 | 73 | Res Multistep | 292.4 s |
| Bicycle, first frame | 768×1152 | 73 | Res Multistep | 349.8 s |
| Motorcycle | 1024×576 | 192 | Euler, 12 steps | 380.6 s |
| Neon door | 576×1024 | 362 | Res Multistep | 1628.1 s (27 min) |

### Faster settings

| Clip | Size | Frames | Setup | Time |
| --- | --- | ---: | --- | ---: |
| Laundromat | 448×672 | 158 | Comfy-Org turbo LoRA, 8 steps | 108.0 s |
| Night train, first frame | 1152×768 | 73 | Turbo LoRA, 8 steps, Shift 6 | 155.7 s |
| Bicycle, first frame | 768×1152 | 73 | Turbo LoRA, 8 steps, Shift 6 | 170.7 s |
| Everyday scenes | 1152×768 | 73 | Eros Max INT8, 8 steps | about 140 s |
| Bus stop | 576×1024 | 362 | Eros Max INT8, 8 steps | 777 s (13 min) |
| Bus stop | 576×1024 | 362 | Turbo LoRA on the fly, 8 steps, Shift 6 | 840.8 s (14 min) |
| Neon door | 576×1024 | 362 | Turbo LoRA, 12 steps | 1073.2 s (18 min) |
| Motorcycle | 1024×576 | 192 | Sparse Attention Integrated | 293.7 s |

### Per step

| Setup | Time per step |
| --- | ---: |
| Laundromat, 448×672, 158 frames, standard | 6.2 s |
| Same, with a turbo LoRA merged (8 steps: 76 s of sampling either way) | no extra cost |
| Motorcycle, 1024×576, 192 frames, standard | 28.1 s |
| Same, Sparse Attention Integrated (Forge's own, 0.3.0) | 18.8 s |
| FastH3, 960×544, 73 frames | 3.9 s |

The time per step grows with the number of tokens: width × height × frames, plus the audio. Going from 3 to 15 seconds multiplies the work by much more than five.

### Saving the clip (0.7.1)

Since 0.7.1 the finished frames go straight into the MP4 instead of being saved as pictures first. Measured on 9 October 2026 on an A40 (Forge Neo `831d242`, INT8 model set):

| Clip | Saving in 0.7.0 | Saving in 0.7.1 |
| --- | ---: | ---: |
| 124 frames (5 s), 1344×768 | 31.4 s | 4.7 s |
| 362 frames (15 s), 576×1024 | 55.3 s | 11.6 s |

The MP4 is byte for byte the same. Whole requests on 0.7.1, with the models already loaded:

| Clip | Setup | Time |
| --- | --- | ---: |
| Fisherman, 1152×768, 73 frames | 20 steps, Shift 12 | 216.8 s (earlier: 257.1 s) |
| Bus stop, 576×1024, 362 frames | Turbo LoRA, 8 steps, Shift 6 | 654.8 s (earlier: 840.8 s on another A40, LoRA on the fly) |

The saving accounts for about 13 s of the fisherman and 44 s of the bus stop; sampling is unchanged. The rest of the difference comes from a different Pod and settings.

### Version 0.4.0 features

| Clip | Setup | Time |
| --- | --- | ---: |
| Motorcycle, 1024×576, 192 frames, Euler 12 | H3 sparse attention, default range | 276.7 s (dense 380.6 s) |
| Skateboarder, 1024×576, 124 frames, 20 steps | dense / default range / range 0.50-1.00 (sampling) | 273 / 200 / 231 s |
| Dog on a beach, same | dense / range 0.30-1.00 (sampling) | 270 / 202 s |
| FastH3 motorcycle, 1024×576, 192 frames, 8 steps | full attention / VSA | 294.7 / 218.4 s |
| Drummer, 960×544, 124 frames, turbo LoRA, 8 steps | merged / on the fly / Forge's on the fly (sampling) | 111 / 122 / 134 s |
| Talking close-up, 960×544, 73 frames, 20 steps | Audio shift 3 / 6 | 137.1 / 120.6 s |

Measured on 2026-10-04 on a different A40 host from the tables above; a bird and a laundromat run first gave the same times as before (96.0 s cold, 176.6 s).

### Modes

| Mode | Time |
| --- | ---: |
| Still image (5 frames, model loaded) | 4.8 s |
| Short clip, 384×576, 73 frames, no pictures | 59.9 s |
| Same, first frame | 68.9 s |
| Same, last frame | 68.3 s |
| Same, first and last frame | 72.4 s |
| Same, first and last frame, CFG 3 with a negative prompt | 111.9 s |
| Same, first and last frame, Never OOM Integrated | 103.9 s |

### Checkpoint formats (bird test)

| Checkpoint | Time |
| --- | ---: |
| Pruned INT8 | 53.5 s |
| Pruned w6a8 | 64.4 s |
| Pruned fp8 scaled | 99.6 s (the A40 has no FP8 tensor cores) |

The first load reads about 50 GiB from disk. On a fresh machine the bird took 91.6 s the first time and 27.8 s right after, so most of a short clip's first run is loading.

## RTX 4090 (24 GB)

One RTX 4090 with 86 GB of system RAM on RunPod, 5 October 2026, Forge Neo `97b26fb`, extension 0.5.0. h3 preset (Res Multistep, Simple, 20 steps, CFG 1, Shift 12), prompts written in [MiniMax's format](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md). Three scenes: a puppy chasing bubbles (640×384, 124 frames, 5 s), two friends talking in a bar in Portuguese (576×768, 243 frames, 10 s) and a drone shot over a village festival with fireworks (960×544, 243 frames, 10 s).

| Checkpoint + text encoder | Files | Puppy | Bar | Festival | Peak RAM | Peak VRAM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| W4A8 (Kijai) + INT4 | ~33 GB | 84 s (2.7 s/step) | 334 s (14.5) | 427 s (19.0) | 35 GB | 21 GB |
| INT8 + INT4 | ~42 GB | 120 s (3.1) | 419 s (18.0) | 525 s (23.0) | 67 GB | 21 GB |
| INT8 + INT8 | ~54 GB | 116 s (3.0) | 408 s (17.7) | 524 s (23.1) | 80 GB | 21 GB |
| GGUF Q4_K (unsloth) + INT4 | ~32 GB | 121 s (4.5) | 443 s (20.1) | 558 s (25.3) | 36 GB | 22 GB |

- **No clip ran out of VRAM** and Never OOM was not needed: Forge keeps about 21 GB on the card and moves the rest of the checkpoint in and out of system RAM.
- **W4A8 is the fastest on 24 GB**: about 20% faster than INT8, which does not fit on the card with everything else. On the A40, where everything fits, the two run at the same speed.
- **GGUF is the slowest**: Forge dequantizes the Q4_K weights at every step.
- **The text encoder's precision does not change the speed** (it only runs for the prompt) but changes the system RAM by about 13 GB.
- Peak RAM is the Forge process's resident memory, which also counts model pages the system could give back; it is an upper bound. The INT8 set peaked at 46 GiB on the A40 with a 46.6 GiB limit, so a machine with less RAM than these peaks may still work - but plan for them.
- The first GGUF clip after loading the model ran out of VRAM once (by 119 MiB); the same clip ran normally right after.

## 4-bit formats on the A40

Same A40 as above, 5 October 2026, h3 preset, six prompts (speech, a close-up portrait, a skateboard trick, Holi colors, a neon alley at night, a 2D cartoon), 124 frames, same seed per prompt.

| Checkpoint + text encoder | Time per step, 640×384 | Time per step, 576×768 | Quality |
| --- | ---: | ---: | --- |
| INT8 + INT8 (reference) | 4.30 s | 9.0 s | reference |
| W4A8 (Kijai) + INT8 | 4.25 s | 9.1 s | as good as INT8 |
| INT4 mixed INT4BQ (tsolful) + INT8 | 4.30 s | 9.1 s | acceptable, follows the actions less precisely |
| INT8 + INT4 (Merserk) | 4.2 s | 9.0 s | almost the same clips as INT8 |
| W4A8 + INT4 | 4.2 s | 9.0 s | as good as INT8 |
| INT4 (Merserk), bird test | 1.73 s (INT8: 2.34 s) | | broken: the bird vanished |

On the A40 the 4-bit formats save disk and RAM, not time.

## Attention, turbo samplers and Ref2VA

A40 with about 50 GB of RAM, 5 October 2026, Forge Neo `d70373e` with comfy-kitchen 0.2.37, W4A8 checkpoints and the INT4 text encoder. Sampling time only.

| Clip | Setup | Sampling |
| --- | --- | ---: |
| Anime, 576×768, 141 frames | SDPA 20 / ck attention 20 / turbo 8 / turbo ER SDE + Beta 9 | 169 / 155 / 60 / 70 s |
| Claymation, 640×384, 124 frames | same | 65 / 63 / 23 / 27 s |
| Fox, 960×544, 124 frames | same | 178 / 160 / 63 / 72 s |
| Fox | ck attention + Sparse Attention from 0.50 | 147 s |
| Ref2VA, 960×544, 124 frames | 0 / 1 / 3 reference pictures | 185 / 199 / 238 s |
| Ref2VA, same | 3 pictures, INT8 checkpoint | 238 s |
| Ref2VA, same | 3 pictures, ref2v turbo LoRA, 4 steps | 36 s |
| Ref2VA, 960×544, 141 frames | 9 reference pictures | 416 s |

ck attention: see [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#ck-attention). The clips are in [Speed Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons) and [Reference Pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures).

## 16 GB cards

An RTX 2000 Ada (16 GB) with 32 GB of RAM ran the smaller set: 5.7 s per step at 640×384 with Forge's `--cuda-malloc`, 73.2 s per step for 8 seconds at 960×544 with Never OOM. All times and what made it fit are on [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards).

## System RAM

Forge loads the checkpoint, the text encoder and both VAEs together:

| Part | Size |
| --- | ---: |
| Checkpoint, pruned INT8 | 19.5 GiB |
| Text encoder, INT8 | 25.3 GiB |
| VAEs | 5.4 GiB |
| **Total** | **about 50 GiB** |

On the test machine (46.6 GiB limit):

- **Peak:** 46.3 GiB during the 15-second clips, both with Eros Max and with the turbo LoRA on the fly. That is the edge.
- **Out of memory:** a 15-second clip with the turbo LoRA in Forge's default **Diffusion in Low Bits** mode, which keeps a patched copy of the weights. **Automatic (fp16 LoRA)** avoids it ([details](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#turbo-loras-and-system-ram)).
- **Out of memory:** changing the text encoder while an H3 model was loaded, and swapping the text encoder together with a LoRA. Restart Forge before changing the text encoder.
- **Switching from H3 to another model:** Forge normally copies the old model from VRAM to RAM before dropping it, which with H3 killed the process. The extension now releases the H3 model first: the switch peaks at 12.4 GiB instead of 46.3 GiB and takes 7.9 s, and coming back to H3 gives identical results.

**With less RAM** than this, use the smaller set: since 0.6.0 the weights stay file-backed in system RAM when they leave VRAM, and an RTX 2000 Ada with 32 GB of RAM ran it ([16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)). The INT8 set has not been tried with less RAM.

## VRAM

- On the A40 the whole checkpoint stays in VRAM between generations.
- **Never OOM Integrated** with the UNet always offloaded ran the 6-second laundromat clip in **about 22 GB** of VRAM, 12% slower (220.2 s against 196.9 s), and also worked with first and last frame.
- On a **24 GB RTX 4090** Forge's own offloading was enough for 10-second clips up to 960×544 with every tested format, without Never OOM ([measurements](#rtx-4090-24-gb)).
- **16 GB cards** work with the smaller set ([16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)). Cards under 16 GB have not been tested; Never OOM and GGUF checkpoints are the first things to try there.

## How the times were measured

- Requests went through Forge's API (`/sdapi/v1/txt2img` and `img2img`), which runs the same processing as the Generate button, on a RunPod A40 without other load.
- Times are wall time for the whole request. Model loading is included when the model was not loaded yet; the tables say so where it matters.
- RAM was sampled once per second from the Forge process (resident memory) or from the container's memory counter. Sampled peaks can miss short spikes.
- A successful decode with sound does not measure quality. The clips were watched and listened to, but there is no formal test of prompt fidelity or audio-video synchronization.
