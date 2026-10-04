# Speed options

A regular H3 generation uses 20 steps. These options cut the time, each with its own trade-off. All times are from one NVIDIA A40 (48 GB).

| Option | Steps | Typical saving | Trade-off |
| --- | ---: | --- | --- |
| [Turbo LoRA](#turbo-loras) | 8 (12 with speech) | About half the time | Needs 544p or more; slightly weaker sound at 8 steps |
| [FastH3 checkpoint](#fasth3) | 8 | About half the time, no LoRA; a quarter more with its VSA | A separate 22 GB checkpoint; distilled for text-to-video |
| [Community turbo checkpoints](#community-turbo-checkpoints) | 8 | About half the time, no LoRA | Separate checkpoints with their own look |
| [Sparse Attention Integrated](#sparse-attention-integrated) | any | 15-25% on clips of 5 seconds and more | Set its range for turns and spins |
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
- **A merged LoRA costs nothing per step.** With Forge's default **Diffusion in Low Bits** the steps take as long as without a LoRA (76 s for 8 steps of the laundromat either way). Applied on the fly, see the next section.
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

On the fly, Forge would rebuild each LoRA-patched INT8 weight in full precision at every step. Since 0.4.0 the extension keeps H3's INT8 layers quantized and adds the LoRA as a small separate term, which halves that cost:

| Drummer clip, 960×544, 124 frames, 8 steps | Sampling |
| --- | ---: |
| LoRA merged (Automatic) | 111 s |
| LoRA on the fly, 0.4.0 | 122 s (+10%) |
| LoRA on the fly, Forge's own path | 134 s (+21%) |

The console says `on-the-fly LoRA: ... INT8 layers stay quantized` when it applies. DoRA and other LoRA variants keep Forge's own path.

## FastH3

[FastH3 8-step V2](https://huggingface.co/FastVideo/FastVideo-FastH3-8-Step-V2) is a distilled H3 by FastVideo. It replaces the checkpoint and uses the same text encoder and VAEs.

| | |
| --- | --- |
| File | [fastvideo_fasth3_8step_v2_pruned_int8_convrot](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) (22.1 GB), in `models/Stable-diffusion` |
| Settings | Res Multistep, Simple, **8 steps**, CFG 1, **Shift 10** |
| Speed | 3.9 s per step at 960×544 with 73 frames: about 31 s of sampling |
| Its sparse attention | Turn on **Sparse Attention Integrated**: FastH3 then uses the Video Sparse Attention (VSA) it was trained with |

The extension recognizes FastH3 from its tensors and prints its settings in the console when you generate. Without Sparse Attention Integrated it runs with full attention, which is correct but slower:

| FastH3, 8 steps | Full attention | VSA |
| --- | ---: | ---: |
| Motorcycle, 1024×576, 192 frames | 294.7 s | 218.4 s (-26%) |

Both are clean; the pictures differ, as with any change of attention. Compared with the regular model at 20 steps on a talking close-up, FastH3 came out louder and the regular model a little more natural in its surroundings - both good. It was distilled for text-to-video; from a picture the regular model is the tested choice.

[See the FastH3 clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#fasth3-a-radio-host)

## Community turbo checkpoints

Some community fine-tunes come with the turbo distillation merged in and run at 8 steps without a LoRA. **H3 Eros Max beta5** (Civitai) was tested this way: about 140 s for a 3-second clip at 1152×768, and 777 s for 15 seconds at 576×1024, with Shift 12. It is an adult-oriented model. See [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#community-checkpoints) and its [example clips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#community-checkpoint-h3-eros-max).

## Sparse Attention Integrated

Forge Neo's **Sparse Attention Integrated** skips the least useful parts of the attention for part of the steps. Since 0.4.0, when it is on, H3 runs its own version of it: every frame still sees the whole prompt, the pictures and the generated soundtrack exactly, so the text is followed and the sound stays intact. Turn it on and set it in its own accordion, as for any model.

| Clip (regular model, 20 steps unless noted) | Full attention | Default range | Range 0.50 - 1.00 |
| --- | ---: | ---: | ---: |
| Skateboarder spinning 180°, 1024×576, 124 frames | 273 s | 200 s | 231 s |
| Dog running and turning on a beach, same size | 270 s | 202 s (from 0.30) | |
| Motorcycle, 1024×576, 192 frames, Euler 12 | 380.6 s | 276.7 s | |
| Laundromat, 448×672, 158 frames | 176.6 s | 151.0 s | |

(Sampling time for the first two, full request time for the others.)

**Choosing the Timestep Range:**

- **Simple motion** - walking, running, talking, a camera moving through a scene: the default **0.15 - 0.85** saves about 25% with an equivalent result.
- **Turns, spins and flips** - a skater's 180°, a vehicle taking a corner, a dancer spinning: with the default range the subject may "morph" from its back to its front instead of rotating. Set **Timestep Range 0.50 - 1.00** and **Extra Tokens 256**: the first half of the steps, where the motion is decided, stays full, and the clip still saves about 15%. Lowering **Tau** instead did not keep the rotation.
- **Short or small clips** gain little; under the **Tokens Threshold** (4096 by default) attention stays full anyway.

The result is a different take, not a degraded copy: with the same seed the picture changes as with any change of attention. With **Verbose** on, the console shows which steps ran sparse.

With a FastH3 checkpoint the same switch turns on its [VSA attention](#fasth3).

## Never OOM Integrated

Not a speed option, but often used with the others: **Never OOM Integrated** with the UNet always offloaded ran the 6-second laundromat clip in about **22 GB of VRAM**, 12% slower (220.2 s against 196.9 s). It also worked with first and last frame. It is the starting point for cards smaller than 48 GB, which have not been tested yet.

## Fewer frames, smaller size

Time grows faster than the clip: every frame attends to every other frame and to the sound. For trying out prompts:

- Use **73 frames** (3 seconds) until the prompt works, then go longer.
- Use a smaller size for drafts, but not below 544p with a turbo LoRA.
- Keep the seed, and change one thing at a time.

A two-stage workflow (a quick low-resolution draft, then a latent upscale and a short refinement) is the next big feature on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).
