# Image Decoders

MiniMax-H3-Image's own VAE leaves a fine grain over the picture, which shows at 100% zoom: on skin, on a clear sky, on a blurred background. Two community options decode the same picture more cleanly. Both are **experimental**, since 0.11.0, and both are for MiniMax-H3-Image stills only.

| Decoder | What it does | Extra cost |
| --- | --- | --- |
| MiniMax-H3-Image VAE (native) | Detail and texture, with a fine grain on top | - |
| [Ostris H3 Image VAE](https://huggingface.co/ostris/ostris_h3_image_vae) | A retrained decoder: less grain, slightly softer texture | None: the same size and speed |
| [Steppe](https://huggingface.co/TensorForger/Steppe-H3-to-Flux.2) + FLUX.2 VAE | The picture is decoded by the FLUX.2 VAE: no grain, the texture kept | About 10% more time, two small files |

**In short:** seen whole on a screen, the three look the same. The difference is in the close-up: if you crop, print or upscale your pictures, Steppe gives the cleanest result; Ostris is the simple swap.

## Contents

- [How to use it](#how-to-use-it)
- [The same picture with each decoder](#the-same-picture-with-each-decoder)
- [Speed and memory](#speed-and-memory)
- [How Steppe works](#how-steppe-works)
- [Limits](#limits)

---

## How to use it

**Ostris:** download [ostris_h3_image_vae_fp16](https://huggingface.co/ostris/ostris_h3_image_vae/blob/main/ostris_h3_image_vae_fp16.safetensors) (1.2 GB) into `models/VAE` and select it **in place of** `minimax_h3_image_vae_fp16` under **VAE / Text Encoder**. Nothing else changes.

**Steppe:** download these two files into `models/VAE` and select them **next to** the MiniMax-H3-Image VAE, which stays selected (edits still use it to read your pictures):

| File | Size |
| --- | ---: |
| [steppe_h3_to_flux_2_200M_1step](https://huggingface.co/TensorForger/Steppe-H3-to-Flux.2/blob/main/steppe_h3_to_flux_2_200M_1step.safetensors) (TensorForger) | 0.4 GB |
| [full_encoder_small_decoder](https://huggingface.co/black-forest-labs/FLUX.2-small-decoder/blob/main/full_encoder_small_decoder.safetensors) (Black Forest Labs, the FLUX.2 small decoder), or Comfy-Org's `flux2-vae` if you already have it | 0.25 GB |

The console and the infotext mark the run as experimental. If one of the two files is missing, or the FLUX.2 VAE is an fp8 build, the extension says so before anything loads. Steppe's slower **base** model (`steppe_h3_to_flux_2_200M_base`, 30 steps) is recognized the same way; it was not tried on a GPU yet.

[Resolution Plus](https://github.com/eduardoabreu81/sd-resolution-plus-neo) lets the Width and Height sliders go past 2048.

---

## The same picture with each decoder

One sampling, decoded three times: MiniMax-H3-Image W4A8, the Qwen 3.5 2B and its [key](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders), H3-Image LCM, Simple, 6 steps, **2688x1536**, seed 20261205, on an 8 GB RTX 2070. Each sheet is a **100% crop**; from left to right: native, Ostris, Steppe with the FLUX.2 small decoder. The full prompts are in [Smaller Text Encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders#4-megapixels).

### Portrait

[![A printmaker's face at 100% with each decoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/printmaker-100pct.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/printmaker-100pct.jpg)

The native decoder keeps every wrinkle, with grain over the skin and the blurred wall. Ostris clears the grain and softens the skin. Steppe keeps the wrinkles and the beard hairs on a clean background.

### Fine detail

[![A watch movement at 100% with each decoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/watch-100pct.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/watch-100pct.jpg)

The engraving and the gear teeth are sharpest with Steppe; Ostris draws them a little softer.

### Anime

[![Hatsune Miku at 100% with each decoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/miku-100pct.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/miku-100pct.jpg)

Flat colour is where the grain shows most: the sky and the sleeve come out clean with Ostris and Steppe, and Steppe keeps the line art crisp.

### Landscape

[![Lofoten cabins at 100% with each decoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/lofoten-100pct.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/decoders/lofoten-100pct.jpg)

Water and snow: the difference is small here; the ripples on the water are sharpest with Steppe.

---

## Speed and memory

RTX 2070 (8 GB) with 32 GB of RAM, 2688x1536, the whole generation from the prompt to the saved picture:

| Decoder | Time per picture | VRAM peak | System RAM peak |
| --- | ---: | ---: | ---: |
| MiniMax-H3-Image VAE (native) | 138-159 s | 5.9-6.5 GiB | 24.8-25.4 GiB |
| Ostris H3 Image VAE | 139-153 s | 6.0-6.6 GiB | 25.9-26.4 GiB |
| Steppe + FLUX.2 small decoder | 150-167 s | 8.0 GiB | 26.2-26.8 GiB |

With Steppe the 8 GB card fills up during the decode; it never ran out of memory. On a card without native bf16 (Turing and older, like the 2070) the translator runs in fp32, which costs a few seconds; newer cards run it in bf16.

## How Steppe works

MiniMax-H3-Image keeps a picture very compressed: 24 numbers for every 16x16 pixels. Its decoder rebuilds the pixels from that, and the grain is what it cannot rebuild. The FLUX.2 VAE keeps about five times more per pixel (32 numbers for every 8x8 pixels), and its decoder is one of the best available.

Steppe is a small generative model (193M parameters) by TensorForger: it takes the H3-Image latent and writes the FLUX.2 latent of the same picture, in one pass, filling in the fine detail; Forge Neo's own FLUX.2 VAE then decodes it. Over 1000 photos, its author measures 37% less patch FID (the measure of fine detail) than the native decoder, and better results on every measure. In our CPU check, a picture encoded and decoded again came back at 28.6 dB PSNR through Steppe against 27.9 dB through the native decoder.

The extension runs TensorForger's code (MIT license, from [ComfyUI-Steppe](https://github.com/TensorForger/ComfyUI-Steppe) 1.2.0) and gives the same numbers as the original.

## Limits

- **Stills only**, MiniMax-H3-Image only: H3's video and P-H3-Image keep their own decoders
- Steppe **fills in** fine detail: it is plausible, not recovered, and the tiniest details (small text far away) can differ slightly from the native decode
- Steppe was trained on pictures up to 4 MP and tested up to 8 MP by its author; 16 MP was not tested
- The Steppe weights are under the [MiniMax-H3-Image license](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE), like the model; the FLUX.2 VAE under Apache 2.0
