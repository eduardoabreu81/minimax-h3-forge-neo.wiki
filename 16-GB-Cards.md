# 16 GB cards

H3 runs on a **16 GB card with 32 GB of system RAM** since version 0.6.0. Everything on this page was measured on an NVIDIA RTX 2000 Ada (16 GB) with a 31 GB memory limit on RunPod, on 6 October 2026, Forge Neo `d70373e` with comfy-kitchen 0.2.37.

[![A grey wizard on a stone bridge raises his staff and roars: You shall run on sixteen gigabytes of VRAM on Forge Neo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/gandalf-16gb-subtitled.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/gandalf-16gb.mp4)

*"You shall run... on sixteen gigabytes of VRAM... on Forge Neo!"* 960×544, 192 frames (8 seconds), 20 steps, made on that card with the GGUF checkpoint and Never OOM in 27 minutes. The first frame is a picture made with Krea 2 Turbo in Forge Neo.

## The setup

| | |
| --- | --- |
| Checkpoint | [W4A8](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_fl2va_pruned_w4a8_mixed.safetensors) (Kijai), or the [GGUF Q4_K](https://huggingface.co/unsloth/MiniMax-H3-GGUF/blob/main/minimax_h3_fl2va_pruned-Q4_K.gguf) (unsloth) |
| Text encoder | [INT4](https://huggingface.co/Merserk/MiniMax-H3-INT4-ConvRot/blob/main/qwen3vl_32b_minimax_h3_int4_convrot.safetensors) (Merserk) |
| VAEs | The usual Comfy-Org video and audio VAEs |
| Forge Neo launch flag | **`--cuda-malloc`** |
| Extension | 0.6.0 or later |
| Never OOM Integrated | Off for short, small clips; on for longer or larger ones |

The official INT8 set (INT8 checkpoint and INT8 text encoder, about 50 GiB) does not fit in 32 GB of RAM.

## Measured times

h3 preset (Res Multistep, Simple, 20 steps, CFG 1, Shift 12), full request time.

| Files | Options | Clip | Time | Per step |
| --- | --- | --- | ---: | ---: |
| W4A8 + INT4 | `--cuda-malloc` | 640×384, 73 frames (3 s) | 143 s | 5.7 s |
| W4A8 + INT4 | `--cuda-malloc` + Never OOM | 640×384, 73 frames | 161 s | 7.5 s |
| W4A8 + INT4 | Never OOM | 640×384, 73 frames | 197 s | 8.5 s |
| GGUF Q4_K + INT4 | Never OOM | 640×384, 73 frames | 272 s | 9.9 s |
| GGUF Q4_K + INT4 | Never OOM | 960×544, 124 frames (5 s) | 881 s | 38.9 s |
| GGUF Q4_K + INT4 | Never OOM, first frame | 960×544, 192 frames (8 s) | 1608 s | 73.2 s |

- **W4A8 is faster than GGUF** here too: Forge dequantizes GGUF weights at every step.
- **Without Never OOM the whole checkpoint stays on the card** and each step needs only about 1 GB more, so a short clip runs a third faster than with it.
- **`--cuda-malloc` helps with Never OOM as well** (8.5 to 7.5 s per step), because Never OOM moves the model in and out of VRAM at every step.
- 960×544 without Never OOM was not tried; turn it on if a clip runs out of VRAM.

| Street food in Hanoi, W4A8, `--cuda-malloc`, 143 s | A ferry on the Bosphorus, GGUF, Never OOM, 881 s |
| :---: | :---: |
| [![A street vendor in Hanoi folds a crispy pancake and speaks Vietnamese](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-hanoi.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-hanoi.mp4) | [![A tea seller on a ferry pours tea at sunset and speaks Turkish](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-ferry.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-ferry.mp4) |

In the ferry clip the seller fills all five glasses at once from a single teapot: a slip of the model, not of the card.

## What made it fit

Two things stood in the way, one in each memory.

**System RAM.** Forge keeps the checkpoint, the text encoder and the VAEs in system RAM: 11 + 15 + 5.5 GB with the GGUF set, more than the 31 GB limit. Forge loads them as views of the files on disk, which the system can drop and read again, but whenever a part came back from the GPU (the text encoder after reading the prompt, the checkpoint with Never OOM) Forge made a fresh copy in RAM that the system cannot drop, and the process was killed. Since 0.6.0 the extension points those weights back to their files instead. The console shows how much of each part stays file-backed:

```text
[MiniMax H3] text encoder: 12.5 of 15.4 GiB stay file-backed in system RAM
[MiniMax H3] diffusion model: 10.6 of 10.7 GiB stay file-backed in system RAM
```

The Forge process then peaked at 28.6 GiB, mostly pages the system can reclaim. This applies only to H3's own parts; other models in Forge are not touched.

**VRAM.** The first step ran out of memory with 2.8 GB free: the text encoder (14.6 GB) had just left the card, and the memory it left behind was too fragmented for the checkpoint. Forge's **`--cuda-malloc`** flag hands memory management to the CUDA driver's asynchronous allocator, which reuses those pieces, and the same clip ran with the checkpoint fully on the card.

## Tips

- Add `--cuda-malloc` to the launch arguments; Forge suggests it in the console on RTX cards.
- Start with 640×384 and 73 frames, then go larger with Never OOM.
- Keep the prompt and change the seed between tries: the text encoder only goes back to the card when the prompt changes.
- A fast drive helps: weights the system dropped from RAM are read again from disk on the next step that needs them.

## Under 16 GB

We have not tested these cards ourselves. [Signal Flag "Z"](https://www.youtube.com/watch?v=eBVHwCJ0DgQ) ran H3 on a **12 GB RTX 4070 Ti**: a 704×384 clip of 56 frames with the INT8 checkpoint and text encoder and a turbo LoRA at 4 steps, and a 5-second clip from a first and a last frame. They describe it as running right at the limit of the card, and suggest starting with a small size.
