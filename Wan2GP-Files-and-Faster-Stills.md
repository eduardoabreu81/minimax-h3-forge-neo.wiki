# Wan2GP Files and Faster Stills

Version 0.14.0 reads the H3 files of [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) as they are, and brings the still-image tools Wan2GP offers for MiniMax-H3-Image and P-H3-Image: **pDMD** (2 or 4 steps), **Regenerate 2K Detail** through Forge's Hires. fix, and a **4 MP canvas** for smaller pictures. It also adds Wan2GP's faster video decoders and lets P-H3-Image's small text encoder drive the video models.

Every picture and clip on this page was made **inside Forge Neo** by this extension (0.14.0), on one NVIDIA A40 (48 GB) on RunPod, Forge Neo `e7830806` (10 December 2026), with the same prompt and seed for each comparison. Click a picture to open it at full size.

## Contents

- [Wan2GP's checkpoints](#wan2gps-checkpoints)
- [pDMD: 2 or 4 steps](#pdmd-2-or-4-steps)
- [Regenerate 2K Detail](#regenerate-2k-detail)
- [Below 4 MP](#below-4-mp)
- [Faces at 1080p](#faces-at-1080p)
- [Wan2GP's VAEs](#wan2gps-vaes)
- [Wan2GP's image VAE and int8 text encoder](#wan2gps-image-vae-and-int8-text-encoder)
- [P-H3-Image's text encoder for video](#p-h3-images-text-encoder-for-video)
- [LoRAs for the other build](#loras-for-the-other-build)
- [Writing the long prompt](#writing-the-long-prompt)
- [What was not tested on a GPU](#what-was-not-tested-on-a-gpu)

---

## Wan2GP's checkpoints

Before 0.14.0, Wan2GP's MiniMax-H3-Image files stopped with `KeyError: 'model.diffusion_model.final_layer.video_out.weight'`. The model has six output heads, one per stretch of the denoising. MiniMax and Comfy-Org store the first one whole and the other five as differences from it; Wan2GP stores all six whole, under another name. The extension now rewrites them into the official layout when the file loads, exactly, so no file needs converting on disk.

| File (Wan2GP, [DeepBeepMeep/MiniMax-H3](https://huggingface.co/DeepBeepMeep/MiniMax-H3)) | Size | Status |
| --- | ---: | --- |
| `MiniMax-H3-Image-pruned_rank8_int8_convrot` | 21.1 GB | **Works.** Practically the same picture as Comfy-Org's pruned file |
| `MiniMax-H3-Image_int8_convrot` (full, not pruned) | 34.0 GB | **Works.** |
| `MiniMax-H3-Image-pruned_rank8_bf16`, `MiniMax-H3-Image_bf16` and the bf16 video checkpoints | 40-66 GB | Recognized and reordered on load (their attention is stored in another order); checked on the CPU, not on a GPU |

With **Euler**, which adds no noise between steps, Wan2GP's pruned file and Comfy-Org's give the same picture; only fine details move, because Comfy-Org stores a few small layers in 16-bit and Wan2GP in 32-bit:

[![Comfy-Org's and Wan2GP's pruned files, Euler, same seed](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-euler-compare.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-euler-compare.jpg)

*Left: Comfy-Org `minimax_h3_image_pruned_int8_convrot`. Right: Wan2GP `MiniMax-H3-Image-pruned_rank8_int8_convrot`. 2048x2048, Euler, 6 steps.*

With the **H3-Image LCM** sampler, which adds fresh noise at each step, that small difference grows into a different take of the same scene. Faces and hands are right in all three files:

[![Face crops with Comfy-Org pruned, Wan2GP pruned and Wan2GP full](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-lcm-face-crops.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-lcm-face-crops.jpg)

*100% crops, LCM 6 steps. Left to right: Comfy-Org pruned, Wan2GP pruned, Wan2GP full.*

## pDMD: 2 or 4 steps

The pDMD LoRA finishes MiniMax-H3-Image and P-H3-Image pictures in 2 or 4 steps.

1. Put [`minimax_h3_pdmd_2nfe_bf16`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/loras/minimax_h3_pdmd_2nfe_bf16.safetensors) (1.4 GB) in `models/Lora`.
2. Add `<lora:minimax_h3_pdmd_2nfe_bf16:1>` to the prompt.
3. Pick **Euler**, **4** steps (or 2, see below), CFG 1. The Schedule type is not used: the steps follow the schedule the LoRA was trained on (flow shift 12), and the infotext says `H3 pDMD`.

At the model's own step count (6 for MiniMax-H3-Image, 8 for P-H3-Image) the model's schedule stays, as in Wan2GP.

[![MiniMax-H3-Image: 6 steps, pDMD 4, pDMD 2, and 2 steps without the LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pdmd-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pdmd-h3-image.jpg)

*MiniMax-H3-Image, 2048x2048. Left to right: 6 steps without the LoRA, pDMD 4 steps, pDMD 2 steps, 2 steps without the LoRA (soft and unfinished, as expected).*

[![P-H3-Image: 8 steps, pDMD 4 and pDMD 2](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pdmd-p-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pdmd-p-h3-image.jpg)

*P-H3-Image, 2048x1536. Left to right: 8 steps, pDMD 4 steps, pDMD 2 steps.*

**Use 4 steps with MiniMax-H3-Image.** They are crisper than 2, and in later tests with the W4A8 checkpoint 2 steps left a fine grid texture over the picture, faint at 4. P-H3-Image came out clean at 4 steps. Each count gives a different picture for the same seed. At 4 MP the whole picture is only a little faster - 12.6 s at 4 steps against 14.3 s at 6 steps for MiniMax-H3-Image on the A40 - because reading the prompt and decoding take as long as before; Wan2GP reports about 25%. P-H3-Image took 9.9 s at 4 steps.

## Regenerate 2K Detail

Wan2GP's two-pass method for P-H3-Image, through Forge's own **Hires. fix**: the picture is composed at half the size, the MiniMax H3 latent upscaler doubles it, and the Open-H3 Regenerate 2K LoRA finishes it in 3 detail steps.

**Files:** the [Open-H3 Regenerate 2K LoRA](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/loras/open_h3_regenerate_2k_lora.safetensors) (6.2 GB) in `models/Lora` - the extension finds it by itself, no `<lora:...>` needed. The [latent upscaler](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler) (0.7 GB, Apache-2.0) downloads by itself into `models/latent_upscale_models` the first time.

**Settings:** Width and Height at **half** the final size (1024x768 for 2048x1536), then in Hires. fix:

| Field | Value |
| --- | --- |
| Upscale by | **2** |
| Upscaler | a **Latent** one |
| Hires steps | 3 (0 means 3) |
| Denoising strength | **0.7** as in Wan2GP; **0.5** keeps faces closer |
| Hires sampler | Use same sampler, or Euler |
| Hires CFG | 1 |
| Hires checkpoint and modules | Use same |

Other values are refused with a message that says which one to change. The Hires. fix upscaler and Schedule type are not used.

[![P-H3-Image: direct, 2K Detail at 0.7 and at 0.5, whole pictures](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-p-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-p-h3-image.jpg)

*P-H3-Image, the whole pictures, same prompt and seed. Left: 2048x1536 directly, Euler, 8 steps. Middle and right: 1024x768 with 2K Detail at Denoising 0.7 and 0.5. The sign "EPICES HASSAN" comes out right in all three. With the models already loaded, the 2K Detail picture took 17.6 s on the A40.*

[![P-H3-Image: direct, 2K Detail at 0.7 and at 0.5](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-p-h3-image-crop.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-p-h3-image-crop.jpg)

*P-H3-Image, crops at 100%. Left: 2048x1536 directly. Middle and right: 1024x768 with 2K Detail at Denoising 0.7 and 0.5. The face changes in the detail pass, as Wan2GP warns; the composition differs because the first pass starts smaller.*

On **MiniMax-H3-Image** the same settings work as an experiment (Wan2GP does not offer it there): 2048x2048 became 4096x4096 in 54.7 s, against 75.3 s for 16 MP directly, with a lot of fine detail - sometimes more texture than a direct 16 MP picture:

[![MiniMax-H3-Image: 16 MP directly and with 2K Detail](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-h3-image-crop.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/2k-detail-h3-image-crop.jpg)

*MiniMax-H3-Image, crops at 100%. Left: 4096x4096 directly. Right: 2048x2048 with 2K Detail.*

## Below 4 MP

MiniMax-H3-Image is made for 4 MP and more. A smaller **Width x Height** is now generated at 4 MP with the same proportions and scaled down with an exact area filter, as Wan2GP does; the infotext records `H3 Generation size`. **Settings → MiniMax H3 → [H3] MiniMax-H3-Image below 4 MP** switches back to generating at the size asked.

[![A record sleeve at 1024x1024: generated at 4 MP and scaled down, and generated at 1 MP](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/below-4mp-record.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/below-4mp-record.jpg)

*1024x1024. Left: generated at 4 MP and scaled down (the default), 33.6 s. Right: generated at 1 MP, 5.2 s - the badge text breaks down and the illustration loses its lines.*

## Faces at 1080p

A portrait at 1088x1920 (about 2 MP) comes out right either way, with a detailed English prompt: eyes, teeth, freckles and fingers.

[![A laughing woman at 1088x1920, on the 4 MP canvas and at the size asked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/face-1080p.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/face-1080p.jpg)

*Wan2GP's pruned file, LCM 6 steps, 1088x1920. Left: generated at 4 MP and scaled down (16.5 s). Right: generated at 1088x1920 (7.0 s).*

[![Face crops of both pictures at 100%](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/face-1080p-crop.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/face-1080p-crop.jpg)

What makes faces break is usually a short prompt, or a prompt in JSON: the model was trained on long English descriptions of the whole picture. See [Writing the long prompt](#writing-the-long-prompt).

## Wan2GP's VAEs

| File (Wan2GP) | In place of | Result on a 73-frame clip |
| --- | --- | --- |
| `minimax_h3_video_vae_int8_convrot` | the video VAE | 46.1 dB against the fp16 VAE |
| `minimax_h3_video_vae_qkv_split_int8_convrot` | the video VAE | **identical** to the line above |
| `p_h3_image_vae_qkv_split_int8_convrot` | P-H3-Image's VAE | **identical** to `p_h3_image_vae_int8_convrot`, pixel for pixel |
| `minimax_h3_sol_vae_int8_convrot` (experimental) | the video VAE | 41.1 dB; a distilled decoder that works on whole frames, about four times faster than the full VAE in Wan2GP's measurements |
| `minimax_h3_lightvae_lite_int8_convrot` and `_bf16` | the video VAE | 37.8 dB; a lighter decoder, slightly softer |

The `qkv_split` files store their attention in another order with the same names and sizes; before 0.14.0 they loaded without an error and gave a wrong picture. They are reordered on load now. All of them keep H3's own encoder, so first frame, last frame and references work as before. The Sol decoder is written from NVIDIA's [Sol-H3-VAE](https://huggingface.co/Efficient-Large-Model) reference (Apache-2.0).

| fp16 VAE | Sol | LightVAE lite |
| --- | --- | --- |
| [![fp16 VAE](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b.mp4) | [![Sol VAE](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b-sol.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b-sol.mp4) | [![LightVAE lite](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b-lightvae.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b-lightvae.mp4) |

*1152x768, 73 frames, 20 steps, W4A8 checkpoint. Click for the MP4 with sound.*

## Wan2GP's image VAE and int8 text encoder

Version 0.14.1 loads two more of Wan2GP's files for MiniMax-H3-Image ([#15](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/15)):

| File (Wan2GP) | Before 0.14.1 | Now |
| --- | --- | --- |
| [`minimax_h3_image_vae_fp16`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/minimax_h3_image/minimax_h3_image_vae_fp16.safetensors) (in its `minimax_h3_image` folder) | stopped with `size mismatch for video.post_quant_conv.weight` | **Works**, in place of Comfy-Org's file of the same name |
| [`Qwen3-VL-32B-Instruct-layer50_quanto_bf16_int8`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/Qwen3-VL-32B-Instruct/Qwen3-VL-32B-Instruct-layer50_quanto_bf16_int8.safetensors) | Forge closed without a message | **Works** as an int8 text encoder, with no extra RAM |

Wan2GP's VAE keeps one 1x1 convolution of the decoder in 3D, where Comfy-Org's file keeps it in 2D; on a single picture both do the same thing, so the extension reshapes it on load. The text encoder is saved in optimum-quanto's format: int8 weights with one scale per row, the same numbers Comfy-Org's int8 layout holds under other names. The extension renames them on load and Forge runs the file as its own int8. Layers sampled from the file came within about 1% of Wan2GP's bf16 build of the same encoder, the usual int8 rounding.

[![Wan2GP's quanto 32B and P-H3-Image's 4B text encoder, same seed](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-quanto-te-compare.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/wan2gp-quanto-te-compare.jpg)

*Wan2GP's pruned checkpoint and image VAE, 2048x2048, H3-Image LCM, 6 steps, same seed. Left: the quanto 32B text encoder, 63 s including loading (about 23 s of it is Forge computing the checkpoint hash on first use). Right: P-H3-Image's 4B text encoder, 29 s. Peak VRAM 41.5 GB for both. Extension 0.14.1, Forge Neo `ff4c88e4`, A40.*

## P-H3-Image's text encoder for video

P-H3-Image's text encoder, a Qwen3-VL 4B (about 5 GB in INT8), can take the place of H3's 32B (about 27 GB) in front of the **video** checkpoints, as Wan2GP offers. Select it with H3's video and audio VAEs; the console and the infotext mark it as an experiment. In our test the clip kept the scene, the motion and the Spanish line. Wan2GP notes that it follows long prompts less closely than the 32B; for a smaller encoder that stays closer to the 32B, see [Smaller Text Encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders).

| 32B text encoder | P-H3-Image's 4B |
| --- | --- |
| [![32B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te32b.mp4) | [![4B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te4b.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-te4b.mp4) |

*W4A8 checkpoint, Res Multistep, Simple, 20 steps, Shift 12, 1152x768, 73 frames, seed 20261209. 248 s with the 32B and 214 s with the 4B, both including loading the text encoder; GPU peak 45.0 GB and 41.6 GB on the A40. Click for the MP4 with sound: listen to both to compare the speech.*

## LoRAs for the other build

H3 comes in two builds: the **full** one and the smaller **pruned** one, which stores the per-block modulation layers in a compact shared form. A LoRA that changes those layers fits only the build it was made for. From 0.14.0:

- with a checkpoint of the other build of the same model in your checkpoints folder, the extension converts those layers (it reads only a few small tensors of that file);
- without it, those layers are left out with **one** message in the console, and the rest of the LoRA applies - before, Forge printed an error for each layer.

The conversion matched the LoRA on its own build within 1e-5 in our CPU checks. When you can, use the LoRA made for your build, such as Kijai's `_pruned_comfy` Acc LoRAs for pruned checkpoints.

On the GPU, the Acc 8-step LoRA made for the **full** build ran on the pruned W4A8 checkpoint with no full checkpoint present: the console said once that its 50 modulation layers were left out, and the clip came out clean, next to the one made with the LoRA for the pruned build:

| Full-build LoRA, modulation layers left out | Pruned-build LoRA |
| --- | --- |
| [![Acc LoRA for the full build on the pruned checkpoint](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-acc-full.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-acc-full.mp4) | [![Acc LoRA for the pruned build](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-acc-pruned.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/musician-acc-pruned.mp4) |

*`MiniMax-H3-FL2VA-Acc-8Step_comfy` (left) and `MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy` (right) on `minimax_h3_fl2va_pruned_w4a8_mixed`, the 32B INT8 text encoder, Euler, Simple, 8 steps, CFG 1, Shift 12, 1152x768, 73 frames, seed 20261209 - the same prompt as the clips above. 141 s and 111 s on the A40, both including loading the LoRA. Click for the MP4 with sound.*

## Writing the long prompt

MiniMax-H3-Image and P-H3-Image follow **long, detailed English descriptions** of the whole picture, usually starting with "The image is...". [Prompt Refiner](https://github.com/eduardoabreu81/sd-webui-prompt-refiner), another extension for Forge Neo, writes them from a short idea, with a text encoder you already have as the language model: its **MiniMax-H3-Image (text to image)**, **MiniMax-H3-Image (edit)** and **MiniMax H3 video** presets follow MiniMax's published layouts, and its **Auto** preset picks the right one for the selected checkpoint. P-H3-Image's text encoder (4B) and Comfy-Org's `qwen3.5_9b_w4a8_gptq` both work; the 9B writes richer prompts (276 tokens in 18 s on the A40). H3's own 32B text encoder cannot write text.

## What was not tested on a GPU

- **Wan2GP's bf16 checkpoints**: 40 GB and more each. The reordering was checked bit for bit on the CPU against the real files.
- **Converting a LoRA for the other build** with both builds present: the full checkpoint is 34 GB. Leaving the layers out (no file of the other build) was tested on the GPU.
- The decoding time of the **Sol VAE** on its own: the clip times above include loading each VAE.
- Wan2GP's quanto text encoder with the **full** checkpoint (34 GB): tested with the pruned one only. The two together need a lot of system RAM.
