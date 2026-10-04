# MiniMax H3 for Forge Neo

Generate videos with sound using Forge Neo's existing prompt, model selectors and **Generate** button. Since version 0.2.0 the extension runs H3 on Forge Neo's own loader, samplers and memory management, with a small **MiniMax H3** collapsible panel in the familiar txt2img/img2img interface.

> [!IMPORTANT]
> **Work in progress. Text-to-video (T2V) with generated audio works.**
> Version 0.2.0 was checked on an NVIDIA A40 with the standard H3 INT8 model and text encoder and the Comfy-Org VAEs. **First and last frame** is new and still waits for its first GPU check.

## Start here

- [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started): installation, first generation and the main controls.
- [Examples and Benchmarks](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples-and-Benchmarks): real videos, settings and generation times on an A40.
- [Bird Smoke Test](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bird-Smoke-Test): the first short video with sound, its prompt and exact settings.
- [Roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap): what works now and what comes next.

## What to expect

Use native Forge controls for the checkpoint, additional components, prompt, resolution, sampler, scheduler, CFG, Shift and seed. **Frames controls video length; Steps controls denoising.** There is no new generation tab and no separate ComfyUI server to run.

Video generation is still demanding, but much faster than in 0.1.2. On the tested A40, a six-second clip at 448×672 takes about 3 minutes at 20 steps, and a 15-second vertical 1K clip about 27 minutes. Forge loads about 50 GiB of model files, so system RAM matters as much as the GPU. Start with a short clip before a longer render.

This wiki is for everyday use. Model revisions, file hashes and validation records are in the [repository documentation](https://github.com/eduardoabreu81/minimax-h3-forge-neo/tree/main/docs).

[Repository and installation README](https://github.com/eduardoabreu81/minimax-h3-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues)
