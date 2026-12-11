# Technical details

How version 0.6.0 runs MiniMax H3 inside Forge Neo. For everyday use, see [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started).

## Overview

Forge Neo itself loads the H3 checkpoint, text encoder and both VAEs with its own loader, samples with its own samplers and schedules, and manages memory as it does for any model. The extension teaches Forge what H3 is, at runtime, and writes the MP4 with sound at the end. It installs no Python packages - except `imageio-ffmpeg`, and only on a machine with no FFmpeg - and **changes no Forge Neo file**: everything is added by hooks when the extension starts, and anything that is not H3 goes through Forge's original code untouched.

The H3 implementation is a port of ComfyUI's (revision `e9027f2`), following the pattern of the [Qwen-Image 2.1 extension](https://github.com/eduardoabreu81/qwen2.1-forge-neo) for how Forge Neo's internals are used.

Version 0.1.2 ran H3 through a separate DiffSynth pipeline installed into Forge's environment. The native backend replaced it in 0.2.0: the same short clip went from 312 s to 53.5 s, and Forge's samplers, LoRAs, memory features and presets became available.

## The model

H3 generates **video and audio together** in one diffusion transformer.

- **DiT.** Video latents, audio latents and the prompt are packed into one sequence and processed jointly, so picture and sound are generated in sync rather than one after the other. The extension reads both the pruned (compact shared modulation) and the full checkpoint layouts, and the bank of per-step heads that H3 uses.
- **Text encoder.** Qwen3-VL 32B, built on Forge Neo's own Qwen3-VL implementation with H3's differences (50 layers, no final norm). The prompt goes in without a chat template, as H3 was trained. The vision part reads the first and last frame pictures and the reference pictures.
- **Video VAE.** 24 latent channels, 16× smaller than the picture on each side. The Comfy-Org files load directly; the original MiniMax files are converted on load (their weight-normalized layers are folded), with identical output.
- **Audio VAE.** Stereo audio, decoded together with the video frames.
- **Tokenizer.** Shipped with the extension; no processor download is needed.

Files are recognized from their safetensors header (tensor names, shapes and quantization), before Forge loads anything, so a wrong file is refused with a message rather than failing halfway.

## Inside a generation

The extension works through Forge's script callbacks rather than replacing its processing:

1. **Before processing:** the request is checked (size, frames, unsupported options) and the components are resolved.
2. **Loading:** Forge loads the four files through its loader, with H3 registered as a model it can detect.
3. **Conditioning:** the prompt (and the keyframe pictures, if any) go through the text encoder; keyframes are also encoded by the video VAE.
4. **Before sampling:** the noise is replaced by H3's packed video+audio latent, with the keyframes as fixed condition rows.
5. **Sampling:** Forge's sampler and schedule run as for any model. The **Shift** slider sets the video flow shift; the audio shift is fixed at 3.
6. **After sampling:** the video and audio are decoded and written to MP4 with FFmpeg, the frames going straight to it with no image files in between (H.264 and AAC, settings in the comment field), with a JSON file next to it.

Forge swallows exceptions raised inside script callbacks, so a rejected request is stored and raised again from inside the model, where Forge shows it in the result area.

### First and last frame

Ported from ComfyUI's MiniMax H3 image-to-video node. Each picture goes to the text encoder as `<Picture 1>: ` or `<Picture 2>: ` followed by the image, before the prompt, each text segment tokenized on its own and the vision blocks tagged as video. The video VAE also encodes each picture into a condition at frame 0 or at the last frame. Pictures go into both the prompt and the negative prompt. In img2img, Forge's own resize gives the first frame; the last frame is read from the ImageStitch Integrated arguments and goes through Forge's resize with the same Resize mode (cover-cropped to the output size in txt2img, which has none). Preserve Aspect Ratio settles the output size on the grid of 32 before the request, then uses Resize and fill.

### Reference pictures (Ref2VA)

Ported from ComfyUI's MiniMaxH3ReferenceToVideo node. Ref2VA checkpoints have the same tensors as FL2VA ones, so the mode comes from the checkpoint's file name. The pictures come from Forge's own inputs (the img2img input image as `<Picture 1>`, then the ImageStitch Integrated gallery), up to 9. Each keeps its aspect ratio and is scaled down, never up, to the clip's pixel area with its sides rounded to 32 (ComfyUI's "match" size). Each goes to the text encoder as `<Picture i>: ` with the image, like keyframes, and the video VAE encodes it as one latent frame on its own grid. In the packed sequence the reference blocks sit between the text and the generated video and audio, so the target timeline starts after them; Sparse Attention keeps them as exact key blocks.

### Reference videos, audio clips and the guide

Ported from ComfyUI's MiniMaxH3ReferenceToVideo and MiniMaxH3AddGuide nodes. A reference video is read at 24 FPS on its own canvas (a 768 short edge with a 768×1344 area cap, never enlarged), cut to the clip's frames on the 17n + 5 grid, and encoded by the video VAE on its own grid; the text encoder sees one frame every half second as two-frame vision blocks after a `<Video k>: ` label and a time stamp. A kept soundtrack, and each audio clip, is encoded by the audio VAE and labelled `<Audio j>: `. Videos may last 15 seconds in all; longer ones are cut, frames and sound together. The guide is anchored at a pixel frame of the clip: its frames as one clip, its sound cut to the audio left after the anchor.

### Fun ControlNet and inpainting

Ported from ComfyUI's MiniMaxH3FunControlNetApply. The Union 2.0 model patch runs next to the DiT and adds its control states at the blocks it was trained for (0, 5, 10 ... 45). The control video goes through one of Forge's own preprocessors frame by frame and then the video VAE; a second control runs another condition through the same model. For inpainting, a visibility map (1 where the source stays) and the masked source join the hint. The ControlNet is guidance-distilled: CFG 1.

### Acc 8-Step LoRAs (PDD)

alibaba-pai's Parallel Decoding Distillation adds a bank of 32 output heads to the video and audio projections; Kijai's ComfyUI conversion stores it as a LoRA whose head patch reshapes the output layer (block 0 is the full head, the others are offsets from it). The extension reads the bank size from the patches in every LoRA mode (merged, on the fly, low VRAM) and, at each step, blends the block of four heads for that part of the schedule with alibaba-pai's dt weights; with Euler at 8 steps each step lands on a block boundary.

### Live preview

H3's latent is packed, so Forge's preview cannot read it directly. The extension gives Forge the middle video frame:

- **RGB** preview: a linear projection of the 24 latent channels to color.
- **TAESD** preview: madebyollin's taeh3 (from [taehv](https://github.com/madebyollin/taehv), MIT), a temporal decoder whose blocks also see the previous latent frame, ported into the extension and checked to give exactly the reference output. To keep the cost fixed whatever the clip length, it decodes only the five-token chunk that holds the middle frame and the two chunks before it, which is enough to fill its memory: the frame is the same as a full decode. Kijai's earlier per-frame taeh3 is still read if it is the file in `models/VAE-taesd`. Without either, the RGB preview is used.

### Sparse attention and VSA

When Forge's **Sparse Attention Integrated** is on, the extension reads its settings and runs a port of ComfyUI's H3 sparse attention instead, on the `sol_attn` kernels of the comfy-kitchen package Forge Neo already ships. The text, keyframe and reference rows of the packed sequence stay exact key blocks for every query, and the generated-audio rows run dense, so prompt following and the soundtrack are not affected; Forge's own override is set aside for H3. Outside the timestep range and under the tokens threshold the attention is dense.

FastH3 checkpoints carry the gate of the Video Sparse Attention they were trained with. With the same switch they get its 3D tiling: the video tokens are regrouped into 4×4×4 cubes padded to 64-row tiles, the learned gate feeds the coarse branch, and 10% of the cubes are kept, as in training. CPU tests replace the kernel with a dense reference and check that the whole path (tiling, rope, chunks, inverse order) gives the dense result exactly.

### Audio shift

H3 samples the sound on its own flow schedule, derived from the video one with its own shift (3 in the model definition). The **Audio shift** slider sets it, as ComfyUI's ModelSamplingMiniMaxH3 node does; the audio part of the packed latent is scaled by video shift / audio shift accordingly.

## Memory handling

- Forge loads all four files together, about 50 GiB with the INT8 set and about 31 GiB with the W4A8 checkpoint and the INT4 text encoder.
- **Model discovery** reads only file headers: the safetensors JSON header, or the GGUF tensor table. Quantized safetensors files name their per-layer format in `_quantization_metadata` or in small `comfy_quant` JSON tensors; those few bytes are the only tensor data read before Forge loads a file, and give the format shown in the Components list.
- **GGUF checkpoints** go through Forge Neo's own GGUF loader (the tensor names match the safetensors ones). The layers H3 keeps in fp32 are unwrapped from Forge's GGUF parameter type before they are restored.
- **Switching models:** Forge moves the outgoing model from VRAM to system RAM before dropping it. With H3 that copy alone could exhaust RAM, so the extension releases a replaced H3 model before Forge loads the next one. Measured: a 12.4 GiB peak instead of 46.3 GiB, 7.9 s, and an identical result when switching back.
- **File-backed weights.** Forge loads safetensors and GGUF weights as views of the mapped file. When an H3 part returns from VRAM (the text encoder after the prompt, the DiT with Never OOM), Forge would copy it into anonymous system RAM; the extension points every weight that is still the loader's view back to it instead (`native/filebacked.py`), so the pages stay reclaimable. Quantized weights are matched by their packed data. This is what fits H3 in 32 GB of RAM.
- **Memory per stage.** Forge sizes each stage from the generated latent, as for an image model; H3 adds to it, and the extension reserves the difference through Forge's own hooks: the video VAE's working memory for control and guide clips and for reference pictures (`load_models_gpu(memory_required=...)`), the text encoder's activations for the vision tokens of reference pictures and videos (about 2,000 tokens per two frames of a 1080×1920 video), and the reference latents that join the DiT sequence, with Forge's own estimate, through `add_extra_preserved_memory_during_sampling` on the generation's copy of the UNet patcher.
- **Settings that force a reload** while H3 is loaded make Forge reload H3 from disk instead of moving it to RAM.
- **LoRAs:** in Forge's default mode a LoRA is merged into the INT8 weights, which costs nothing per step. In **Automatic (fp16 LoRA)** mode it is applied on the fly, with no second copy of the weights; Forge would then rebuild each patched weight in full precision at every step. For one DiT forward the extension sets plain LoRA patches aside, lets the layer run its INT8 kernel and adds strength × alpha × up(down(x)); Forge's own state is restored afterwards. This halves the cost of the on-the-fly mode. DoRA and other variants keep Forge's path.

## Compatibility check

At startup, before hooking anything, the extension checks that the running Forge Neo has every module, class and loader branch it builds on, INT8 support in Forge's quantized layers, and a recent enough comfy-kitchen. If anything is missing, it stays disabled and lists what is missing in the console; Forge Neo keeps working as usual.

## Tested environment

| | |
| --- | --- |
| GPU tests | NVIDIA A40 48 GB with about 50 GB RAM; RTX 4090 24 GB with 86 GB RAM; RTX 2000 Ada 16 GB with 31 GB RAM; RunPod |
| Forge Neo | `d70373e` (the minimum since 0.6.0); earlier tests on `97b26fb` |
| Python / Torch | 3.13 / 2.13 with CUDA 13.0 |
| comfy-kitchen | 0.2.37, CUDA backend |
| Attention | PyTorch SDPA |
| Port source | ComfyUI `e9027f2` for H3: `comfy/ldm/minimax/`, `comfy/text_encoders/minimax.py`, `comfy/model_base.py` (`MiniMaxH3`), `comfy_extras/nodes_minimax_h3.py` |
| Port source, P-H3-Image | ComfyUI `0decb39`: `PH3ImageQwen3VL` and `TextConnector` (`comfy/text_encoders/minimax.py`), `PH3ImageVAE` (`comfy/ldm/minimax/vae.py`), `comfy/sd.py`, `PH3ImageConditioning` (`comfy_extras/nodes_minimax_h3.py`) |
| Port source, MiniMax-H3-Image | ComfyUI `ede4e5f`: `MiniMaxH3ImageModel` and the output-head grid (`comfy/ldm/minimax/model.py`), `comfy/ldm/minimax/sampling.py`, `MiniMaxH3ImageVAE` (`comfy/ldm/minimax/vae.py`), `picture_label` (`comfy/text_encoders/minimax.py`), `MiniMaxH3ImageConditioning` (`comfy_extras/nodes_minimax_h3.py`) |
| Model files | Comfy-Org/MiniMax-H3 `e5eb578`, MiniMaxAI/MiniMax-H3 `42ed227`; PrunaAI/P-H3-Image and P-H3-Image-Comfy (configs, workflows and file headers, read on 8 November 2026); MiniMaxAI/MiniMax-H3-Image and Comfy-Org/MiniMax-H3-Image (configs, README and file headers, read on 10 November 2026) |

## Tests

101 CPU tests run without a GPU or model weights:

- the DiT, text encoder and VAE layouts against the real tensor names and shapes of nine published files (headers only); later versions add the headers of eight P-H3-Image and five MiniMax-H3-Image files (`tests/fixtures/*_headers.json.gz`, no weights);
- toy-sized forward passes of both modulation forms, the packed sequence against the per-stream forward, masked rows, and the VAE frame grid and audio rate;
- keyframe tokens and condition rows, reference sizes, order and limits;
- Forge's generation order replayed with stand-ins and the real engine at toy size: txt2img, img2img, last frame, both, and the refusals;
- request rules, header inspection, the UI panel and the MP4 export with stereo sound.

They do not replace a GPU run; every feature listed as working on the other pages was also generated on the A40.

```bash
python -m unittest discover -s tests -v
python -m ruff check .
```

## Source map

| Path | Responsibility |
| --- | --- |
| `scripts/forge_h3.py` | Entry point: compatibility check, hooks, script callbacks, settings |
| `forge_h3/integration.py` | The H3 request through Forge's callbacks: checks, Frames, keyframes, packed noise, MP4 |
| `forge_h3/models.py` | Header inspection and component resolution |
| `forge_h3/contracts.py` | Request, frame and size rules; pending errors |
| `forge_h3/keyframes.py` | Last frame from ImageStitch Integrated |
| `forge_h3/references.py` | Ref2VA reference pictures from img2img and ImageStitch Integrated |
| `forge_h3/media.py` | MP4 export with sound |
| `forge_h3/ui.py`, `ui_state.py` | H3 panel and the adaptation of Forge's controls |
| `forge_h3/native/filebacked.py` | Weights back to their file views when they leave VRAM |
| `forge_h3/native/` | The model itself: DiT, text encoder and engine, VAEs, packed streams, Forge hooks, preset, preview decoder |
| `tests/` | CPU tests and Forge stand-ins |
