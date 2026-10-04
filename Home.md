# MiniMax H3 for Forge Neo

Generate **videos with sound** with [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo). You use the same checkpoint selector, prompt box and **Generate** button as for any other model; H3 makes the picture and the sound together and Forge saves them as one MP4.

| | | |
| --- | --- | --- |
| [![Bus stop, 15 seconds](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bus-stop-15s.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#bus-stop-music-video-style) | [![Night train from a picture](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#night-train) | [![Neon alley, 15 seconds](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/neon-door-15s.gif)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#neon-alley-and-painted-door) |

> [!IMPORTANT]
> **Work in progress - version 0.4.0.** Text-to-video with sound and first/last frame work and were checked on an NVIDIA A40 (48 GB) with about 50 GB of system RAM. H3 is a very large model: smaller machines have not been tested yet.

## Pages

**Using the extension**

- [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started) - requirements, installation, the model files and your first video
- [Settings and Controls](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Settings-and-Controls) - Frames, size, steps, Shift, sound, live preview and writing prompts
- [First and Last Frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) - start a video from a picture, end it on another, or both
- [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options) - turbo LoRAs, FastH3 and Forge's speed features
- [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples) - every published clip, with its prompt, settings and time

**Reference**

- [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models) - which files work, which do not, and where to get them
- [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory) - measured times, RAM and VRAM
- [Troubleshooting](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Troubleshooting) - error messages and what to do
- [Technical Details](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Technical-Details) - how the extension runs H3 inside Forge Neo
- [Roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap) - current limits and what comes next

## What it does

- **Text to video with sound.** Describe the scene and what it sounds like: footsteps, rain, an engine, a line of dialogue, music.
- **Image to video.** The img2img picture becomes the first frame; a picture in Forge's **ImageStitch Integrated** becomes the last.
- **Up to 15 seconds** per clip at 24 frames per second, at sizes up to the model's native 1K canvas.
- **Native Forge.** Forge Neo's own loader, samplers, memory management, LoRAs, live preview, Never OOM and Sparse Attention, adapted to H3. No separate program, no new tab, no extra Python packages.
- **Safe.** The extension changes no Forge Neo file and stays out of the way when another model is selected.

## What to expect

H3 is demanding. On the test machine a 3-second clip at 768×1152 takes about 6 minutes at 20 steps and under 3 minutes with the turbo LoRA; a 15-second vertical clip takes 14 minutes with the turbo LoRA and 27 minutes at 20 steps. Forge loads about 50 GiB of model files into system RAM, so RAM matters as much as the GPU. Start with a short, small clip.

[Repository and README](https://github.com/eduardoabreu81/minimax-h3-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues)
