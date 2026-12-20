# Speed options

A regular H3 generation uses 20 steps. These options cut the time, each with its own trade-off. All times are from one NVIDIA A40 (48 GB). The clips side by side, with their sound, are in [Speed Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons); a quick rating of each option is in the [Overview](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Overview).

| Option | Steps | Typical saving | Trade-off |
| --- | ---: | --- | --- |
| [pi-H3](#pi-h3) | 4 (2 for drafts) | The fewest steps | Pruned checkpoints only; the adapters without DWD |
| [Turbo LoRA](#turbo-loras) | 8 | About half the time | Needs 544p or more; slightly weaker sound at 8 steps |
| [Acc 8-Step LoRAs](#acc-8-step-loras) | 8 | About 40% less time | Euler only; one LoRA for FL2VA, one for Ref2VA |
| [FastH3 checkpoint](#fasth3) | 8 | About half the time, no LoRA; a quarter more with its VSA | A separate 22 GB checkpoint; distilled for text-to-video |
| [Community turbo checkpoints](#community-turbo-checkpoints) | 8 | About half the time, no LoRA | Separate checkpoints with their own look |
| [Sparse Attention Integrated](#sparse-attention-integrated) | any | 15-25% on clips of 5 seconds and more | Set its range for turns and spins |
| [Spectrum Integrated](#spectrum-integrated) | any | 21-25% | Keep its defaults; CFG 1 |
| [ck attention](#ck-attention) | any | 3-10% | A Forge Neo launch flag |
| [Fewer frames, smaller size](#fewer-frames-smaller-size) | any | Large | Shorter or softer clip |

For still images, the **pDMD** LoRA finishes MiniMax-H3-Image and P-H3-Image in 2 or 4 steps, and Wan2GP's **Sol VAE** is a faster video decoder (experimental): see [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills).

## pi-H3

[pi-H3](https://huggingface.co/Lakonik/pi-H3) by Lakonik is a distillation of H3 FL2VA in 2 or 4 steps, with sound. Download an adapter **without DWD** into `models/Lora`, under a name of its own (the files on Hugging Face are all called `diffusion_pytorch_model.safetensors`):

| Adapter | Save it as |
| --- | --- |
| [4 steps](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors) | `pi_h3_1_5_4step_adapter.safetensors` |
| [2 steps](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_adapter/diffusion_pytorch_model.safetensors) | `pi_h3_1_5_2step_adapter.safetensors` |

Add it to the prompt like a LoRA:

```text
<lora:pi_h3_1_5_4step_adapter:1>
```

**Settings:** Euler, **4 steps** (2 with the 2-step adapter), CFG 1. The extension recognizes the adapter and samples on its own schedule, with flow shift 12 for the video and 3 for the sound, whatever the Schedule type, Shift and Audio shift say. The console says `pi-H3 adapter: 4 steps on its own schedule`.

| Clip, 1344×768, 124 frames, INT8 checkpoint, model already loaded | Time |
| --- | ---: |
| pi-H3, 4 steps | 172 s |
| pi-H3, 2 steps | 125 s |
| pi-H3, 4 steps, Sparse Attention 0.00-1.00, Extra Tokens 256 | 132 s |
| Turbo LoRA, 12 steps | 386 s |

All with **Diffusion in Low Bits** on **Automatic (fp16 LoRA)**, on one A40.

**What to know:**

- **It works from text, from a first frame and with Ref2VA reference pictures,** with the INT8 and W4A8 checkpoints, and together with other LoRAs (a style LoRA kept its look). The adapter is made for FL2VA; on a Ref2VA checkpoint it turns its adaLN columns to that checkpoint's signs, and the console says how many.
- **Only the pruned checkpoints.** The adapter replaces their adaLN, which the full checkpoints lay out differently. On a full checkpoint, or one whose adaLN is quantized, nothing of it loads and the console says why.
- **The DWD adapters are not supported** (the ones with `dwd` in the name, which decode the picture without the VAE): nothing of them loads, with a message.
- **Detailed prompts** in MiniMax's format work best, as Lakonik notes.
- It also runs on [reForge](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/reForge).

## Better sound

The **Better sound with speed LoRAs** box in the MiniMax H3 panel, off by default. After a clip is decoded, H3 redoes its sound **without the LoRAs**, in 12 small steps, while it watches the clip shrunk to about 320×192. The picture stays exactly the same. The idea comes from the_frizzy1's H3 Ultimate Max workflow.

- It takes 22-35 s more on a 5-second clip, 60 s with **Never OOM Integrated**.
- In my tests the sound was good either way, and the original voice often matched the person better. Turn it on when a fast clip sounds metallic, and compare.
- It does nothing for still images, without a LoRA, with FastH3, or when the **Soundtrack** keeps a source's own sound; the console says why.
- Forge Neo only.

## Turbo LoRAs

A turbo LoRA is a distillation: it teaches H3 to finish in 8 steps instead of 20. Put the file in `models/Lora` and add it to the prompt with Forge's usual syntax:

```text
<lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

**Settings:** Euler, Simple, **8 steps**, CFG 1, **Shift 12**, at **544p or more** (960×544, 768×1152, 1152×768, 576×1024).

| Clip | Regular (20 steps) | Turbo LoRA (8 steps) |
| --- | ---: | ---: |
| Bicycle from a picture, 768×1152, 73 frames | 349.8 s | 170.7 s |
| Night train from a picture, 1152×768, 73 frames | 292.4 s | 155.7 s |
| Laundromat, 448×672, 158 frames (Shift 12) | 196.9 s | 108.0 s |

[See the turbo clips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons) next to their regular versions.

**What to know:**

- **Resolution matters.** At 384×576 the turbo clips came out distorted; at 544p and above they were clean. The distortion came from the size, not from the LoRA.
- **Speech needs more steps.** At 8 steps the voice is weaker and the model may invent text on signs. Use **12 steps** when someone speaks.
- **A merged LoRA costs nothing per step.** With Forge's default **Diffusion in Low Bits** the steps take as long as without a LoRA (76 s for 8 steps of the laundromat either way). Applied on the fly, see the next section.
- **Shift:** use 12. At 1344×768 and 124 frames, Shift 6 left the picture blocky (Res Multistep, 12 steps); with Shift 12 it was clean with Euler at 8 steps and with Res Multistep at 12. Shift 6 is what lightx2v recommends for its own 768p turbo LoRA; the times in the table above were measured with it.
- **Long clips:** see [the memory note](#turbo-loras-and-system-ram) below.
- **What changes besides time:** in the comparisons the turbo clips brought the music in from the first second and made bolder camera moves (a zoom the 20-step clips left out), with a softer picture.

**Tested turbo LoRAs** (bf16 files):

| LoRA | Source |
| --- | --- |
| `minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16` (1.8 GiB) | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) |
| `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16` (1.8 GiB), for Ref2VA checkpoints | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) |

The Comfy-Org FL2VA LoRA loads with all its keys. The Ref2VA LoRA runs at 4 steps and Shift 12 (36 s instead of 238 s for a 5-second clip with three [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures)), but the sound came out poor: 4 steps are too few for it.

**Not supported yet:** the [larryvrh turbo LoRAs](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora). Their keys have no `diffusion_model.` prefix, so Forge maps none of them, and they train each block's `adaln_proj`, which pruned checkpoints do not have (larryvrh's own ComfyUI node adds it back at run time). INT8 repacks of turbo LoRAs are not supported either.

### Samplers with the turbo LoRA

Euler at 8 steps with Shift 12 is the recommendation (see the Shift note above). The comparison below was made at Shift 6: **ER SDE** with the **Beta** schedule at **9 steps** (Shift 6) takes the same time per step, so 12-17% longer, and gave the best facial expressions in an anime test, with a slightly weaker picture in a claymation one. Both are worth trying; see the [comparison](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons).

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

The console says `on-the-fly LoRA: ... quantized layers keep their quantized matmul` when it applies. DoRA and other LoRA variants keep Forge's own path.

The same applies to layers Forge keeps in system RAM: with **Never OOM Integrated** (UNet always offloaded), or when the checkpoint loads only partly, Forge merges the LoRA into every offloaded layer at every step, in either Diffusion in Low Bits mode. The extension now keeps their INT8 or W4A8 matmul too, with the LoRA moved to the card at each call as Forge does, so it takes no VRAM between calls (update the extension to get it).

## Acc 8-Step LoRAs

New in 0.7.0. alibaba-pai's [MiniMax-H3 Acc LoRAs](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs) cut a generation to **8 steps** with the look of the 20-step model. They are not ordinary turbo LoRAs: each step of the model blends a block of 32 output heads trained for its part of the schedule (Parallel Decoding Distillation). The extension recognizes them by themselves, so they are used like any LoRA, and they combine with other LoRAs (a People LoRA, the Character Swap LoRA).

| | |
| --- | --- |
| Files | Kijai's ComfyUI conversions, for the **pruned** checkpoints: [MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy.safetensors) for FL2VA, [MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy.safetensors) for Ref2VA (1.7 GB each), in `models/Lora` |
| Prompt | `<lora:MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy:1>` (or the Ref2VA one) |
| Settings | **Euler**, Simple, **8 steps**, CFG 1, Shift 12 (the MiniMax H3 preset's) |
| LoRA modes | Merged (Automatic), on the fly (Automatic (fp16 LoRA)) and low VRAM all work; the infotext shows `H3 PDD heads: 32` |

With another sampler the console warns: the heads are made for Euler's steps. The same FL2VA clip, 1344×768 with 124 frames on an A40:

| Setup | Steps | Time |
| --- | ---: | ---: |
| Standard, Res Multistep | 20 | 526.4 s |
| FL2VA Acc 8-Step, Euler | 8 | 318.6 s (-40%) |
| The same in Automatic (fp16 LoRA) mode | 8 | 331.0 s |

Both clips were rated excellent; see [the florist](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound#example-a-voice-from-another-clip) and [the potter](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#turbo-lora-or-acc-lora).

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

[See the FastH3 clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#a-radio-host)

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

### With the 8-step turbo LoRA

With 8 steps and Shift 12, a range that starts at 0.50 covers only the last 3 steps. One scene, a tuk-tuk chase with a sharp turn, 1344×768, 10 seconds, the same seed, sampling time on an A40 with Sage Attention as the full attention:

| Timestep Range (Extra Tokens 256, Dense Blocks `0, 1, 49`) | Sampling | Against the full-attention clip |
| --- | ---: | --- |
| Off | 641 s | |
| 0.50 - 1.00 | 503 s (-22%) | The same shot and the same turn; the driver grins about 3 seconds too early |
| 0.00 - 1.00 | 262 s (-59%) | Another take: the turn is there, the grin is early too, and the neon sign comes late and twice, the second one misspelled |

Use **0.00 - 1.00** for fast drafts, and full attention for the final clip when an expression or a sign has to come at the right moment. This is one scene and one seed.

## Spectrum Integrated

Forge Neo's own **Spectrum Integrated** (an accordion under the generation settings) skips some of the steps and predicts their result from the steps the model did run. It works with H3 as it is, nothing to install: turn it on and leave its settings at their defaults.

[![Without Spectrum and with its defaults](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/spectrum-fisher.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/spectrum-fisher.mp4)

| Clip, regular model (INT8), 20 steps, A40 | Without Spectrum | Spectrum, defaults |
| --- | ---: | ---: |
| Tea seller on a ferry, 1344×768, 124 frames | 668.5 s (28.6 s per step) | 500.6 s (19.9 s per step), -25% |
| Fisherman, 1152×768, 73 frames | 216.8 s | 171.3 s, -21% |

With the defaults (Cache Window 2, Warmup Steps 6, Stop Caching Step 0.9) it skips 6 of 20 steps. The scene, the person and the sharpness stay the same; small details change, as with any other speed option. A bigger **Cache Window** skips more and breaks the clip: with Cache Window 3 and Warmup Steps 4 the fisherman turned into another scene ([Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers#spectrum-with-a-bigger-cache-window)).

Use it with **CFG 1**, as the MiniMax H3 preset sets. With CFG above 1, H3 runs the prompt and the negative prompt as separate calls, and Spectrum would predict them as one; this was not tested.

## ck attention

Forge Neo's `--use-ck-attention` launch flag replaces PyTorch's attention with Comfy Kitchen's INT8 attention. Since 0.6.0 H3 uses it when it is on (it needs comfy-kitchen 0.2.37, which the extension requires). It ran the W4A8 and the INT8 ConvRot checkpoints without errors and with the same picture:

| Clip, 20 steps | SDPA | ck attention | ck attention + Sparse Attention from 0.50 |
| --- | ---: | ---: | ---: |
| Anime, 576×768, 141 frames, W4A8 | 169 s | 155 s (-8%) | |
| Claymation, 640×384, 124 frames, W4A8 | 65 s | 63 s (-3%) | |
| Fox, 960×544, 124 frames, W4A8 | 178 s | 160 s (-10%) | 147 s (-17%) |
| Spice market, 960×544, 124 frames, INT8 | 11.7 s per step | 10.9 s per step (-7%) | |

Comfy Kitchen's INT8 kernel rotates channels before quantizing, which ComfyUI's guide credits with avoiding the late-clip morphing other INT8 attentions show with H3. It combines with Sparse Attention Integrated.

## Never OOM Integrated

Not a speed option, but often used with the others: **Never OOM Integrated** with the UNet always offloaded ran the 6-second laundromat clip in about **22 GB of VRAM**, 12% slower (220.2 s against 196.9 s). It also worked with first and last frame. It is the starting point for cards smaller than 48 GB, which have not been tested yet.

## Fewer frames, smaller size

Time grows faster than the clip: every frame attends to every other frame and to the sound. For trying out prompts:

- Use **73 frames** (3 seconds) until the prompt works, then go longer.
- Use a smaller size for drafts, but not below 544p with a turbo LoRA.
- Keep the seed, and change one thing at a time.
