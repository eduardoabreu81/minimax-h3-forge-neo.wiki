# Models

H3 needs four parts: the **checkpoint** (the diffusion model), the **text encoder** (Qwen3-VL 32B), the **video VAE** and the **audio VAE**. This page lists the files that were checked, where they go and what is not supported yet.

The extension recognizes files by their **tensor layout and quantization**, not by their name. A file called H3 on Civitai or Hugging Face may still be another architecture or format; if the extension cannot use a file, it says so instead of generating garbage.

## Folders

| Part | Forge folder | Selected in |
| --- | --- | --- |
| Checkpoint | `models/Stable-diffusion` | the checkpoint selector |
| Text encoder | `models/text_encoder` | **VAE / Text Encoder** |
| Video VAE, audio VAE | `models/VAE` | **VAE / Text Encoder** |
| LoRAs | `models/Lora` | the prompt, `<lora:name:weight>` |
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

The text encoder includes the vision weights that [first and last frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) use.

## Checkpoints

| File | Size | Status |
| --- | ---: | --- |
| `minimax_h3_fl2va_pruned_int8_convrot` (Comfy-Org) | 19.5 GiB | **Recommended.** Used for every standard example. |
| `minimax_h3_fl2va_pruned_w6a8` (Comfy-Org) | 14.9 GiB | Works. Bird test 64.4 s against 53.5 s. |
| `minimax_h3_fl2va_pruned_fp8_scaled` (Comfy-Org) | 19.5 GiB | Works. Slower on the A40 (99.6 s), which has no FP8 tensor cores; may do better on newer cards. |
| `minimax_h3_fl2va_int8_convrot`, full, not pruned (Comfy-Org) | 31.7 GiB | Recognized, not generated with: it needs more system RAM than the test machine had. |
| [`fastvideo_fasth3_8step_v2_pruned_int8_convrot`](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) (FastVideo) | 22.1 GB | **Works** at 8 steps, Shift 10. See [FastH3](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#fasth3). |
| H3 Eros Max beta5, INT8 and W4A8 (Civitai) | 13 GiB (W4A8) | **Works.** See [community checkpoints](#community-checkpoints). |
| `minimax_h3_ref2va_*` (reference-to-video) | | **Refused:** the Ref2VA mode is not supported yet. Its tensors are identical to FL2VA, so the name is how it is told apart. |
| GGUF files | | **Not supported** yet. |

"Pruned" checkpoints store the per-block modulation layers in a compact shared form; they are smaller and need less RAM than the full ones. The extension reads both forms.

## Text encoders

| File | Size | Status |
| --- | ---: | --- |
| `qwen3vl_32b_minimax_h3_int8_convrot` (Comfy-Org) | 25.3 GiB | **Recommended.** Used for every example. |
| `qwen3vl_32b_minimax_h3_nvfp4_awq` (Comfy-Org) | | **Refused:** Forge Neo loads it without a warning, but its prompts come out wrong (a bird prompt gave a dog). |

The text encoder is the largest file, and Forge keeps it in system RAM with the checkpoint. Loading it only while the prompt is encoded is on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).

## VAEs

| File | Size | Status |
| --- | ---: | --- |
| `minimax_h3_video_vae_fp16` (Comfy-Org) | 4.9 GiB | **Recommended.** |
| `minimax_h3_audio_vae_fp32` (Comfy-Org) | 0.6 GiB | **Recommended.** |
| Original MiniMax FL2VA [video VAE](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/42ed227ee7df40d41602854ae760620d6eb651fe/FL2VA/video_vae/source/model.safetensors) and [audio VAE](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/42ed227ee7df40d41602854ae760620d6eb651fe/FL2VA/audio_vae/model.safetensors) | 9.7 / 0.6 GiB | Work, with output identical to the Comfy-Org VAEs. Both are called `model.safetensors` at the source: give them different names. |
| [`minimax_h3_video_vae_int8_convrot`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_video_vae_int8_convrot.safetensors) (Kijai) | | **Works.** Only the decoder's large linear layers are INT8. On a test clip it matched the fp16 VAE at 47.9 dB PSNR, visually the same. |

## LoRAs

| File | Status |
| --- | --- |
| [`minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) (Comfy-Org, 1.8 GiB) | **Works.** 208 keys, none skipped. |
| [larryvrh turbo LoRA](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora), v4 step600 ema | **Works.** 208 keys, none skipped. |
| INT8 repacks of LoRAs | Not supported yet. |

See [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#turbo-loras) for the settings and the RAM note.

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
