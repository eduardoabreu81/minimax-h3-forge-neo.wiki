# Models

H3 needs four parts: the **checkpoint** (the diffusion model), the **text encoder** (Qwen3-VL 32B), the **video VAE** and the **audio VAE**. This page lists the files that were checked, where they go and what is not supported yet. The image models, MiniMax-H3-Image and P-H3-Image, have files of their own: see [Setting up MiniMax-H3-Image and P-H3-Image](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Still-Images#setting-up-minimax-h3-image-and-p-h3-image).

The extension recognizes files by their **tensor layout and quantization**, not by their name. A file called H3 on Civitai or Hugging Face may still be another architecture or format; if the extension cannot use a file, it says so instead of generating garbage.

## Folders

| Part | Forge folder | Selected in |
| --- | --- | --- |
| Checkpoint | `models/Stable-diffusion` | the checkpoint selector |
| Text encoder | `models/text_encoder` | **VAE / Text Encoder** |
| Video VAE, audio VAE | `models/VAE` | **VAE / Text Encoder** |
| LoRAs | `models/Lora` | the prompt, `<lora:name:weight>` |
| Fun ControlNet | `models/ControlNet` | **Control** in the MiniMax H3 panel |
| Preview decoder (taeh3) | `models/VAE-taesd` | downloaded automatically |

Select exactly one text encoder, one video VAE and one audio VAE. The **Components** section of the MiniMax H3 panel shows what was recognized.

## Recommended set

The tested starting point, from [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/e5eb578a89295337b8ff433a035929ce0279e0b6) (revision `e5eb578`):

| Part | File | Size |
| --- | --- | ---: |
| Checkpoint | [minimax_h3_fl2va_pruned_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) | 19.5 GiB |
| Text encoder | [qwen3vl_32b_minimax_h3_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) | 25.3 GiB |
| Video VAE | [minimax_h3_video_vae_fp16](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/vae/minimax_h3_video_vae_fp16.safetensors) | 4.9 GiB |
| Audio VAE | [minimax_h3_audio_vae_fp32](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/vae/minimax_h3_audio_vae_fp32.safetensors) | 0.6 GiB |

The text encoder includes the vision weights that [first and last frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) and [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures) use.

### Smaller set for 24 GB and 16 GB cards

Swap the checkpoint and the text encoder; the VAEs stay the same. Tested on an RTX 4090 and an A40 on 5 October 2026, and on a 16 GB RTX 2000 Ada with 32 GB of RAM on 6 October ([16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)).

| Part | File | Size |
| --- | --- | ---: |
| Checkpoint | [minimax_h3_fl2va_pruned_w4a8_mixed](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_fl2va_pruned_w4a8_mixed.safetensors) (Kijai) | 11.7 GiB |
| Text encoder | [qwen3vl_32b_minimax_h3_int4_convrot](https://huggingface.co/Merserk/MiniMax-H3-INT4-ConvRot/blob/main/qwen3vl_32b_minimax_h3_int4_convrot.safetensors) (Merserk) | 13.9 GiB |

- The **W4A8 checkpoint** stores 4-bit weights and computes with 8-bit activations. Its clips are as good as the INT8 checkpoint's; with the same seed they differ more than any other swap, because the checkpoint decides the picture.
- The **INT4 text encoder** gives almost the same clips as the INT8 one: same framing, same action. One cartoon with a chain of four actions (a cat ends up wearing a flower pot as a hat) went wrong with the INT8 checkpoint and the INT4 text encoder - a second pot appeared - and right with the W4A8 checkpoint and the same text encoder.
- On the RTX 4090 this pair used about **35 GB of system RAM** and ran **about 20% faster** than the INT8 checkpoint, which does not fit in 24 GB with the rest. See [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory#rtx-4090-24-gb).
- The same text encoder is also on Civitai (model 2830162, `minimaxH3INT4Convrot_qwen3vl32bInt4`): it is the same file.
- The same scenes generated in each format, with sound: [Format Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Format-Comparisons).

## Checkpoints

| File | Size | Status |
| --- | ---: | --- |
| `minimax_h3_fl2va_pruned_int8_convrot` (Comfy-Org) | 19.5 GiB | **Recommended.** Used for every standard example. |
| `minimax_h3_fl2va_pruned_w6a8` (Comfy-Org) | 14.9 GiB | Works. Bird test 64.4 s against 53.5 s. |
| `minimax_h3_fl2va_pruned_fp8_scaled` (Comfy-Org) | 19.5 GiB | Works. Slower on the A40 (99.6 s), which has no FP8 tensor cores; may do better on newer cards. |
| `minimax_h3_fl2va_int8_convrot`, full, not pruned (Comfy-Org) | 31.7 GiB | Recognized, not generated with: it needs more system RAM than the test machine had. |
| [`fastvideo_fasth3_8step_v2_pruned_int8_convrot`](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) (FastVideo) | 22.1 GB | **Works** at 8 steps, Shift 10. See [FastH3](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#fasth3). |
| [`minimax_h3_fl2va_pruned_w4a8_mixed`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_fl2va_pruned_w4a8_mixed.safetensors) (Kijai) | 11.7 GiB | **Works.** Recommended for 24 GB cards: same quality as INT8, same speed on the A40, faster on the RTX 4090. |
| [`minimax_h3_fl2va_pruned_INT4BQ`](https://huggingface.co/tsolful/Minimax_H3_INT4MixedConvRot/blob/main/minimax_h3_fl2va_pruned_INT4BQ.safetensors) (tsolful, INT4 and INT8 layers) | 14.8 GiB | **Works**, acceptable. Pictures and sound are fine, but it follows the actions less precisely: a skater rode toward the camera instead of being tracked, Holi powder was not thrown up. W4A8 is smaller and better. |
| [`minimax_h3_fl2va_pruned_int4_convrot`](https://huggingface.co/Merserk/MiniMax-H3-INT4-ConvRot) (Merserk; also Civitai model 2830162) | 10.6 GiB | **Loads, not recommended.** About 25% faster per step, but the quality breaks down: the bird of the first test vanished from the clip. Its INT4 *text encoder* is good. |
| [`minimax_h3_fl2va_pruned-Q4_K.gguf`](https://huggingface.co/unsloth/MiniMax-H3-GGUF/blob/main/minimax_h3_fl2va_pruned-Q4_K.gguf) (unsloth) | 10.6 GiB | **Works.** Close to W4A8 to watch and listen to, but the slowest format (Forge dequantizes it at every step), with the RAM of the W4A8 set. Other GGUF builds from Q2_K to Q8_0 load the same way. |
| GGUF IQ1/IQ2/IQ3/IQ4 builds | | **Refused:** Forge Neo cannot dequantize these types. |
| H3 Eros Max beta5, INT8 and W4A8 (Civitai) | 13 GiB (W4A8) | **Works.** See [community checkpoints](#community-checkpoints). |
| [`minimax_h3_ref2va_pruned_int8_convrot`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) (Comfy-Org) | 19.5 GiB | **Works**: the [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures) mode, up to 9 pictures. Its tensors are identical to FL2VA, so the extension tells them apart by `ref2va` in the file name. |
| [`Minimax-h3_Singularity_ref2va_Pruned_v1.3_int8`](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity) (WarmBloodAban) | | **Works**, a Ref2VA fine-tune; the most natural skin in our close-ups. See [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#the-official-ref2va-or-the-singularity-fine-tune). |
| Wan2GP's checkpoints ([DeepBeepMeep/MiniMax-H3](https://huggingface.co/DeepBeepMeep/MiniMax-H3)): MiniMax-H3-Image pruned and full INT8 | 21-34 GB | **Work** (0.14.0), read in their own layout. The bf16 builds, video ones included, are reordered on load (checked on the CPU). See [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills). |
| [`minimax_h3_ref2va_pruned_w4a8_mixed`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_ref2va_pruned_w4a8_mixed.safetensors) (Kijai) | 11.0 GiB | **Works**, the same quality and speed as the INT8 Ref2VA on the A40. |

"Pruned" checkpoints store the per-block modulation layers in a compact shared form; they are smaller and need less RAM than the full ones. The extension reads both forms.

## Text encoders

| File | Size | Status |
| --- | ---: | --- |
| `qwen3vl_32b_minimax_h3_int8_convrot` (Comfy-Org) | 25.3 GiB | **Recommended.** Used for every example. |
| [`qwen3vl_32b_minimax_h3_int4_convrot`](https://huggingface.co/Merserk/MiniMax-H3-INT4-ConvRot/blob/main/qwen3vl_32b_minimax_h3_int4_convrot.safetensors) (Merserk) | 13.9 GiB | **Works.** Almost the same clips as the INT8 text encoder, about 11 GiB smaller. Recommended for 24 GB cards. |
| `qwen3vl_32b_minimax_h3_nvfp4_awq` (Comfy-Org) | | **Refused:** Forge Neo loads it without a warning, but its prompts come out wrong (a bird prompt gave a dog). |
| [`qwen3vl_32b_minimax_h3-Q2_K_M.gguf`](https://huggingface.co/unsloth/MiniMax-H3-GGUF/blob/main/qwen3vl_32b_minimax_h3-Q2_K_M.gguf) (unsloth) | 12.2 GB | **Works** (0.7.3). The vision part is inside the file, so first frame works too (tested). A different take of the same seed from the INT8 text encoder, with no visible loss; the smallest text encoder. The Q4_K_M build (17.0 GB) from the same repository should work the same way; it was not tested. |
| Wan2GP's [`Qwen3-VL-32B-Instruct-layer50_quanto_bf16_int8`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/Qwen3-VL-32B-Instruct/Qwen3-VL-32B-Instruct-layer50_quanto_bf16_int8.safetensors) | 26.7 GB | **Works** (0.14.1): optimum-quanto's int8, read as Forge's own int8 on load. See [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#wan2gps-image-vae-and-int8-text-encoder). |
| llama.cpp GGUF text encoders | | **Refused:** they keep Qwen3-VL's vision part in a separate file, which first and last frame need. |
| [`steppe_h3_to_flux_2_200M_1step`](https://huggingface.co/TensorForger/Steppe-H3-to-Flux.2/blob/main/steppe_h3_to_flux_2_200M_1step.safetensors) (TensorForger) with a FLUX.2 VAE | 0.4 + 0.25 GB | **Works, experimental** (0.10.0): decodes MiniMax-H3-Image stills through the FLUX.2 VAE, next to its own VAE. See [Image Decoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Image-Decoders) |
| Wan2GP's [`minimax_h3_image_vae_fp16`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/minimax_h3_image/minimax_h3_image_vae_fp16.safetensors) | 1.2 GB | **Works** (0.14.1) in place of Comfy-Org's MiniMax-H3-Image VAE of the same name. |
| [`ostris_h3_image_vae_fp16`](https://huggingface.co/ostris/ostris_h3_image_vae/blob/main/ostris_h3_image_vae_fp16.safetensors) (ostris) | 1.2 GB | **Works** (0.10.0) in place of the MiniMax-H3-Image VAE: less grain, softer texture. See [Image Decoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Image-Decoders) |
| [`p-h3-image_text_encoder_int8_convrot`](https://huggingface.co/PrunaAI/P-H3-Image-Comfy/blob/main/text_encoders/p-h3-image_text_encoder_int8_convrot.safetensors) (PrunaAI), with the **video** checkpoints | 5.1 GB | **Works, experimental** (0.14.0): P-H3-Image's 4B in place of the 32B for H3 video, as Wan2GP offers. See [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#p-h3-images-text-encoder-for-video). |
| Qwen 3.5 2B, 4B, 9B or Qwen 3.8 27B with its Plato's Key (Comfy-Org, Alissonerdx) | 4.5-17.3 GB | **Works, experimental** (0.10.0): a smaller language model and a key file in place of the 32B, also for MiniMax-H3-Image and P-H3-Image. See [Smaller Text Encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders). |

The text encoder only runs while the prompt is encoded, so its precision does not change the speed of a clip; it changes the system RAM. Forge keeps it in RAM with the checkpoint. Loading it only while the prompt is encoded is on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).

## VAEs

| File | Size | Status |
| --- | ---: | --- |
| `minimax_h3_video_vae_fp16` (Comfy-Org) | 4.9 GiB | **Recommended.** |
| `minimax_h3_audio_vae_fp32` (Comfy-Org) | 0.6 GiB | **Recommended.** |
| Original MiniMax FL2VA [video VAE](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/42ed227ee7df40d41602854ae760620d6eb651fe/FL2VA/video_vae/source/model.safetensors) and [audio VAE](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/42ed227ee7df40d41602854ae760620d6eb651fe/FL2VA/audio_vae/model.safetensors) | 9.7 / 0.6 GiB | Work, with output identical to the Comfy-Org VAEs. Both are called `model.safetensors` at the source: give them different names. |
| [`minimax_h3_video_vae_int8_convrot`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_video_vae_int8_convrot.safetensors) (Kijai) | | **Works.** Only the decoder's large linear layers are INT8. On a test clip it matched the fp16 VAE at 47.9 dB PSNR, visually the same. |
| Wan2GP's video VAEs: `minimax_h3_video_vae_int8_convrot` and its `qkv_split` copy | 2.8 GB | **Work** (0.14.0): 46.1 dB against the fp16 VAE; the `qkv_split` copy gives the identical clip. |
| Wan2GP's [`minimax_h3_sol_vae_int8_convrot`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/minimax_h3/minimax_h3_sol_vae_int8_convrot.safetensors) | 2.0 GB | **Works, experimental** (0.14.0): a distilled decoder on whole frames, 41.1 dB. |
| Wan2GP's `minimax_h3_lightvae_lite_int8_convrot` and `_bf16` | 1.2-2.0 GB | **Work** (0.14.0): a lighter decoder, 37.8 dB, slightly softer. |
| Wan2GP's `p_h3_image_vae_qkv_split_int8_convrot`, for P-H3-Image | 2.8 GB | **Works** (0.14.0): the same picture as `p_h3_image_vae_int8_convrot`, pixel for pixel. |

## LoRAs

| File | Status |
| --- | --- |
| [`minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) (Comfy-Org, 1.8 GiB) | **Works.** 208 keys, none skipped. |
| [`minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) (Comfy-Org, 1.8 GiB), for Ref2VA | **Works**, but the sound is poor at its 4 steps. |
| [larryvrh turbo LoRAs](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) (4-step and v4) | **Not supported yet:** keys without the `diffusion_model.` prefix, and per-block `adaln_proj` layers that pruned checkpoints do not have. |
| [`MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy.safetensors) and [`MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy.safetensors) (alibaba-pai, converted by Kijai, 1.7 GB each) | **Works**, 8 steps with Euler. See [Acc 8-Step LoRAs](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#acc-8-step-loras). |
| [`minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16`](https://huggingface.co/lightx2v/Minimax-h3-Turbo) (lightx2v), for Ref2VA | **Works** at 8 steps, Res Multistep. |
| [`h3_character_swap_pro4500_1000`](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA) (akatz-ai) | **Works**, with the Acc or turbo LoRA. See [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap). |
| [`h3-realism-people-t2v-i2v-r2v`](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA) (fal), trigger `r34l1sm` | **Works**, with the turbo or Acc LoRA. |
| [`minimax_h3_pdmd_2nfe_bf16`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/loras/minimax_h3_pdmd_2nfe_bf16.safetensors) (Wan2GP, 1.4 GB), for MiniMax-H3-Image and P-H3-Image | **Works** (0.14.0): 2 or 4 steps with Euler. See [pDMD](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#pdmd-2-or-4-steps). |
| [`open_h3_regenerate_2k_lora`](https://huggingface.co/DeepBeepMeep/MiniMax-H3/blob/main/loras/open_h3_regenerate_2k_lora.safetensors) (Wan2GP, 6.2 GB) | **Works** (0.14.0) through Hires. fix, found by itself: no `<lora:...>`. See [Regenerate 2K Detail](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#regenerate-2k-detail). |
| A LoRA made for the full build on a pruned checkpoint, or the other way round | **Works** (0.14.0) when a checkpoint of the other build is in your checkpoints folder; otherwise its modulation layers are left out with one message. See [LoRAs for the other build](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#loras-for-the-other-build). |
| INT8 repacks of LoRAs | Not supported yet. |

See [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#turbo-loras) for the settings and the RAM note.

## Fun ControlNet

| File | Size | Status |
| --- | ---: | --- |
| [`minimax_h3_fun_controlnet_union_2.0_pruned_int8_convrot`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/model_patches/minimax_h3_fun_controlnet_union_2.0_pruned_int8_convrot.safetensors) (alibaba-pai, Kijai's INT8) | 4.5 GB | **Works**, used for every control example. See [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control). |
| [`minimax_h3_fun_controlnet_union_2.0_pruned_bf16`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/model_patches/minimax_h3_fun_controlnet_union_2.0_pruned_bf16.safetensors) | 8.4 GB | The same model in bf16. |
| The first union model (`minimax_h3_fun_controlnet_union_pruned_*`) | | Older; use 2.0. |

## Community checkpoints

Community fine-tunes work when they keep H3's architecture and use a quantization Forge Neo understands. The extension reads the quantization from the file itself, including the `_quantization_metadata` that some converters write, and ignores extra keys it does not need.

### H3 Eros Max beta5

A community fine-tune of H3 on Civitai, with the turbo distillation merged in. It is an **adult-oriented model**; here it was tested only with ordinary scenes.

| | |
| --- | --- |
| Files tested | The INT8 file (Star Converter format) and the 13 GiB file labelled "fp8", which is actually a W4A8 format (4-bit weights with a codebook). Both load as they are. |
| With | The standard INT8 text encoder and the Comfy-Org VAEs |
| Settings | Res Multistep, Simple, **8 steps**, CFG 1, Shift 12, no LoRA |
| Time | About 140 s for 73 frames at 1152×768; 777 s for 362 frames at 576×1024 |
| Examples | [Five clips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#community-checkpoint-h3-eros-max) |

Adult checkpoints on Civitai need an account to download.

### Checking another file

1. Put it in the right folder and refresh the model list.
2. Select it. If the **MiniMax H3** panel does not appear for a checkpoint, the extension did not recognize it as H3.
3. Generate a short test (the bird from [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started#make-your-first-video)). A clear error in the result area means the format is not supported; garbage output means the format loads but is read wrongly, which is worth an [issue](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues) with the file's link.

## License

MiniMax H3 has its own license. Commercial use of the outputs needs a commercial license from MiniMax; see the [official ComfyUI guide](https://docs.comfy.org/tutorials/video/minimax/minimax-h3) and the [model repository](https://github.com/MiniMax-AI/MiniMax-H3). Community fine-tunes may add their own terms.
