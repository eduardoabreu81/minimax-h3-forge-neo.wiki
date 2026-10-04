# Speed options

A regular H3 generation uses 20 steps. These options cut the time, each with its own trade-off. All times are from one NVIDIA A40 (48 GB).

| Option | Steps | Typical saving | Trade-off |
| --- | ---: | --- | --- |
| [Turbo LoRA](#turbo-loras) | 8 (12 with speech) | About half the time | Needs 544p or more; slightly weaker sound at 8 steps |
| [FastH3 checkpoint](#fasth3) | 8 | About half the time, no LoRA | A separate 22 GB checkpoint; distilled for text-to-video |
| [Community turbo checkpoints](#community-turbo-checkpoints) | 8 | About half the time, no LoRA | Separate checkpoints with their own look |
| [Sparse Attention Integrated](#sparse-attention-integrated) | any | About 25% on long clips | No gain on short clips |
| [Fewer frames, smaller size](#fewer-frames-smaller-size) | any | Large | Shorter or softer clip |

## Turbo LoRAs

A turbo LoRA is a distillation: it teaches H3 to finish in 8 steps instead of 20. Put the file in `models/Lora` and add it to the prompt with Forge's usual syntax:

```text
<lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

**Settings:** Res Multistep, Simple, **8 steps**, CFG 1, **Shift 6**, at **544p or more** (960×544, 768×1152, 1152×768, 576×1024).

| Clip | Regular (20 steps) | Turbo LoRA (8 steps) |
| --- | ---: | ---: |
| Bicycle from a picture, 768×1152, 73 frames | 349.8 s | 170.7 s |
| Night train from a picture, 1152×768, 73 frames | 292.4 s | 155.7 s |
| Laundromat, 448×672, 158 frames (Shift 12) | 196.9 s | 108.0 s |

[See the turbo clips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#turbo-lora-from-a-picture) next to their regular versions.

**What to know:**

- **Resolution matters.** At 384×576 the turbo clips came out distorted; at 544p and above they were clean. The distortion came from the size, not from the LoRA.
- **Speech needs more steps.** At 8 steps the voice is weaker and the model may invent text on signs. Use **12 steps** when someone speaks.
- **Each step is slower with a LoRA,** about 42-50% (6.2 s → 9.3 s per step on the laundromat), because Forge computes LoRA-patched INT8 layers in full precision. The saving comes from the lower step count. Making LoRA steps faster is on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).
- **Shift:** 6 is what lightx2v recommends for its 768p turbo LoRA, and it worked well with the Comfy-Org LoRA from 544p up. Shift 12 also works.
- **Long clips:** see [the memory note](#turbo-loras-and-system-ram) below.

**Tested turbo LoRAs** (bf16 files):

| LoRA | Source |
| --- | --- |
| `minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16` (1.8 GiB) | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) |
| larryvrh turbo LoRA, v4 step600 ema | [larryvrh/MiniMax-H3-Turbo-Lora](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) |

Both load with all their keys. INT8 repacks of turbo LoRAs are not supported yet.

### Turbo LoRAs and system RAM

Forge's **Diffusion in Low Bits** setting decides how a LoRA is applied to the INT8 checkpoint:

- **Automatic** (default): Forge merges the LoRA into a copy of the weights. Fast, but it needs extra RAM while patching.
- **Automatic (fp16 LoRA)**: the LoRA is applied on the fly at every step. It needs no copy of the weights.

With about 50 GB of RAM, a 15-second clip with the turbo LoRA ran out of memory in the default mode and finished with **Automatic (fp16 LoRA)** (840.8 s, RAM peak 46.3 GiB). For shorter clips the default mode is fine; at 960×544 its sound came out a little louder and clearer. The setting takes effect when the model is loaded again.

## FastH3

[FastH3 8-step V2](https://huggingface.co/FastVideo/FastVideo-FastH3-8-Step-V2) is a distilled H3 by FastVideo. It replaces the checkpoint and uses the same text encoder and VAEs.

| | |
| --- | --- |
| File | [fastvideo_fasth3_8step_v2_pruned_int8_convrot](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) (22.1 GB), in `models/Stable-diffusion` |
| Settings | Res Multistep, Simple, **8 steps**, CFG 1, **Shift 10** |
| Speed | 3.9 s per step at 960×544 with 73 frames: about 31 s of sampling |

The extension recognizes FastH3 from its tensors and prints its settings in the console when you generate. FastH3 was trained with a sparse attention (VSA) that is not ported yet; it runs with full attention, which is correct but not as fast as it could be. It was distilled for text-to-video; from a picture the regular model is the tested choice.

[See the FastH3 clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#fasth3-a-radio-host)

## Community turbo checkpoints

Some community fine-tunes come with the turbo distillation merged in and run at 8 steps without a LoRA. **H3 Eros Max beta5** (Civitai) was tested this way: about 140 s for a 3-second clip at 1152×768, and 777 s for 15 seconds at 576×1024, with Shift 12. It is an adult-oriented model. See [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#community-checkpoints) and its [example clips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#community-checkpoint-h3-eros-max).

## Sparse Attention Integrated

Forge Neo's **Sparse Attention Integrated** works with H3. It skips part of the attention in the middle of the schedule.

| Clip | Without | With |
| --- | ---: | ---: |
| Laundromat, 448×672, 158 frames (13.8k tokens) | 173.6 s | 173.7 s |
| Motorcycle, 1024×576, 192 frames (33k tokens) | 380.6 s | 293.7 s |

It only helps long, large clips, where it was 33% faster per step with a similar picture and sound ([compare](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#sparse-attention-integrated)). Unlike ComfyUI's H3 path it does not keep the text and audio parts of the attention exact; listen to the result before relying on it.

## Never OOM Integrated

Not a speed option, but often used with the others: **Never OOM Integrated** with the UNet always offloaded ran the 6-second laundromat clip in about **22 GB of VRAM**, 12% slower (220.2 s against 196.9 s). It also worked with first and last frame. It is the starting point for cards smaller than 48 GB, which have not been tested yet.

## Fewer frames, smaller size

Time grows faster than the clip: every frame attends to every other frame and to the sound. For trying out prompts:

- Use **73 frames** (3 seconds) until the prompt works, then go longer.
- Use a smaller size for drafts, but not below 544p with a turbo LoRA.
- Keep the seed, and change one thing at a time.

A two-stage workflow (a quick low-resolution draft, then a latent upscale and a short refinement) is the next big feature on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).
