# Technical details

How version 0.3.0 runs MiniMax H3 inside Forge Neo. For everyday use, see [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started).

## Overview

Forge Neo itself loads the H3 checkpoint, text encoder and both VAEs with its own loader, samples with its own samplers and schedules, and manages memory as it does for any model. The extension teaches Forge what H3 is, at runtime, and writes the MP4 with sound at the end. It installs no Python packages and **changes no Forge Neo file**: everything is added by hooks when the extension starts, and anything that is not H3 goes through Forge's original code untouched.

The H3 implementation is a port of ComfyUI's (revision `e9027f2`), following the pattern of the [Qwen-Image 2.1 extension](https://github.com/eduardoabreu81/qwen2.1-forge-neo) for how Forge Neo's internals are used.

Version 0.1.2 ran H3 through a separate DiffSynth pipeline installed into Forge's environment. The native backend replaced it in 0.2.0: the same short clip went from 312 s to 53.5 s, and Forge's samplers, LoRAs, memory features and presets became available.

## The model

H3 generates **video and audio together** in one diffusion transformer.

- **DiT.** Video latents, audio latents and the prompt are packed into one sequence and processed jointly, so picture and sound are generated in sync rather than one after the other. The extension reads both the pruned (compact shared modulation) and the full checkpoint layouts, and the bank of per-step heads that H3 uses.
- **Text encoder.** Qwen3-VL 32B, built on Forge Neo's own Qwen3-VL implementation with H3's differences (50 layers, no final norm). The prompt goes in without a chat template, as H3 was trained. The vision part reads the first and last frame pictures.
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
6. **After sampling:** the video and audio are decoded and written to MP4 with FFmpeg (H.264 and AAC, settings in the comment field), with a JSON file next to it.

Forge swallows exceptions raised inside script callbacks, so a rejected request is stored and raised again from inside the model, where Forge shows it in the result area.

### First and last frame

Ported from ComfyUI's MiniMax H3 image-to-video node. Each picture goes to the text encoder as `<Picture 1>: ` or `<Picture 2>: ` followed by the image, before the prompt, each text segment tokenized on its own and the vision blocks tagged as video. The video VAE also encodes each picture into a condition at frame 0 or at the last frame. Pictures go into both the prompt and the negative prompt. In img2img, Forge's own resize gives the first frame; the last frame is read from the ImageStitch Integrated arguments and cover-cropped to the output size.

### Live preview

H3's latent is packed, so Forge's preview cannot read it directly. The extension gives Forge the middle video frame:

- **RGB** preview: a linear projection of the 24 latent channels to color.
- **TAESD** preview: Kijai's taeh3 decoder (per-frame, in the TAESD layout), downloaded once to `models/VAE-taesd` through Forge's own downloader. If it is not available, the RGB preview is used.

## Memory handling

- Forge loads all four files together, about 50 GiB with the INT8 set.
- **Switching models:** Forge moves the outgoing model from VRAM to system RAM before dropping it. With H3 that copy alone could exhaust RAM, so the extension releases a replaced H3 model before Forge loads the next one. Measured: a 12.4 GiB peak instead of 46.3 GiB, 7.9 s, and an identical result when switching back.
- **Settings that force a reload** while H3 is loaded make Forge reload H3 from disk instead of moving it to RAM.
- **LoRAs** on INT8 layers are computed by Forge in full precision, which makes each step about 42-50% slower. The **Automatic (fp16 LoRA)** mode applies them on the fly and avoids a second copy of the weights.

## Compatibility check

At startup, before hooking anything, the extension checks that the running Forge Neo has every module, class and loader branch it builds on, INT8 support in Forge's quantized layers, and a recent enough comfy-kitchen. If anything is missing, it stays disabled and lists what is missing in the console; Forge Neo keeps working as usual.

## Tested environment

| | |
| --- | --- |
| GPU tests | NVIDIA A40 48 GB, about 50 GB RAM, RunPod |
| Forge Neo | `97b26fb` (`neo-2.29.2`) |
| Python / Torch | 3.13 / 2.13 with CUDA 13.0 |
| comfy-kitchen | 0.2.36, CUDA backend |
| Attention | PyTorch SDPA |
| Port source | ComfyUI `e9027f2` |
| Model files | Comfy-Org/MiniMax-H3 `e5eb578`, MiniMaxAI/MiniMax-H3 `42ed227` |

## Tests

61 CPU tests run without a GPU or model weights:

- the DiT, text encoder and VAE layouts against the real tensor names and shapes of nine published files (headers only);
- toy-sized forward passes of both modulation forms, the packed sequence against the per-stream forward, masked rows, and the VAE frame grid and audio rate;
- keyframe tokens and condition rows;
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
| `forge_h3/media.py` | MP4 export with sound |
| `forge_h3/ui.py`, `ui_state.py` | H3 panel and the adaptation of Forge's controls |
| `forge_h3/native/` | The model itself: DiT, text encoder and engine, VAEs, packed streams, Forge hooks, preset, preview decoder |
| `tests/` | CPU tests and Forge stand-ins |

The developer handover with the next steps is [HANDOVER.md](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/HANDOVER.md).
