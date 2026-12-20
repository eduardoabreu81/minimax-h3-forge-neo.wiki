# MiniMax H3 for Forge Neo

Generate **videos with sound** with [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo). You use the same checkpoint selector, prompt box and **Generate** button as for any other model; H3 makes the picture and the sound together and Forge saves them as one MP4.

[![A grey wizard on a stone bridge raises his staff and roars: You shall run on sixteen gigabytes of VRAM on Forge Neo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/gandalf-16gb-subtitled.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/gandalf-16gb.mp4)

*"You shall run... on sixteen gigabytes of VRAM... on Forge Neo!"* Made by this extension on a 16 GB card with 32 GB of RAM ([how](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)).

| | | |
| --- | --- | --- |
| [![Bus stop, 15 seconds](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bus-stop-15s.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#bus-stop-music-video-style) | [![Three reference pictures](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-three-pictures.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures) | [![A dunk with the player swapped](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-compare.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap) |

> [!IMPORTANT]
> **Work in progress - version 0.14.0.** Checked on an NVIDIA A40 (48 GB), an RTX 4090 (24 GB) and an RTX 2000 Ada (16 GB) with 32 GB of system RAM, using the [smaller files](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#smaller-set-for-24-gb-and-16-gb-cards). Still images with MiniMax-H3-Image also run on an 8 GB RTX 2070 with a [smaller text encoder](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders#on-an-8-gb-card). We have not tested video on cards under 16 GB yet, but [Signal Flag "Z"](https://www.youtube.com/watch?v=eBVHwCJ0DgQ) ran a 704×384, 56-frame clip on a 12 GB RTX 4070 Ti.

## What it does

- **Text to video with sound**, up to 15 seconds at 24 frames per second: footsteps, rain, an engine, dialogue in many languages, music.
- **First and last frame:** start a clip from a picture, end it on another, or both.
- **Reference pictures (Ref2VA):** up to 9 pictures of people, places and objects, kept in a new scene.
- **Reference videos and sound:** up to 3 videos and 3 audio clips as references, a guide video or voice at any frame, and the original sound of a source kept in the result ([Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound)).
- **Motion control and inpainting:** follow the pose, depth or edges of any video, or redraw part of it under a mask ([Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control)); swap a person in a video for another character ([Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap)).
- **Native Forge:** Forge Neo's own loader, samplers, memory management, LoRAs, live preview, Never OOM and Sparse Attention. No separate program, no new tab, no extra Python packages, no Forge file changed.

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started), then [Writing Prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Writing-Prompts) |
| A 16 GB card | [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards): the files, `--cuda-malloc` and the times |
| On reForge | [reForge](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/reForge): what the extension adds there, and how to set it up |
| A smaller text encoder | [Smaller Text Encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders): Qwen 3.5 2B-9B with Plato's Key in place of the 32B (experimental) |
| Faster video | [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options): pi-H3 in 4 or 2 steps, turbo and Acc LoRAs, FastH3, Sparse Attention, and the Better sound box |
| Wan2GP's files, faster stills | [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills): Wan2GP's checkpoints and VAEs, pDMD in 2 or 4 steps, Regenerate 2K Detail through Hires. fix |
| Cleaner still images | [Image Decoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Image-Decoders): the Ostris VAE, or Steppe with the FLUX.2 VAE, for MiniMax-H3-Image (experimental) |
| Which files and settings | The [Overview](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Overview) rates every tested option from 1 to 5 |
| See what it can do | [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples), what went wrong in [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), and every test clip in [All Generations](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/All-Generations) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Changelog) |

## What to expect

H3 is demanding. On an A40 a 5-second 960×544 clip takes about 3 minutes of sampling at 20 steps and about 1 minute with the turbo LoRA; a 15-second vertical clip takes 14 to 27 minutes. Forge keeps the model files in system RAM - about 50 GiB with the INT8 set, about 31 GiB with the smaller set for 24 GB cards - so RAM matters as much as the GPU. Start with a short, small clip.

[Repository and README](https://github.com/eduardoabreu81/minimax-h3-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues)
