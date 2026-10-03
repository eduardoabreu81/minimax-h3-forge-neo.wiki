# MiniMax H3 for Forge Neo

Generate videos with sound using Forge Neo's existing prompt, model selectors and **Generate** button. The extension adds a small **MiniMax H3** collapsible panel in the familiar txt2img/img2img interface.

> [!IMPORTANT]
> **Work in progress. Text-to-video (T2V) with generated audio already works.**
> The verified setup uses the standard H3 INT8 model and text encoder with the original FL2VA video/audio VAEs. Other model variants and generation modes still need validation.

## Start here

- [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started): installation, first generation and the main controls.
- [Examples and Benchmarks](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples-and-Benchmarks): three real videos, settings and generation times on an A40.
- [Bird Smoke Test](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bird-Smoke-Test): the first short video with sound, its prompt and exact settings.
- [Roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap): what works now and what we plan to validate next.

## What to expect

Use native Forge controls for the checkpoint, additional components, prompt, resolution, sampler, scheduler, CFG and seed. **Frames controls video length; Steps controls denoising.** There is no new generation tab and no separate ComfyUI server to run.

Video generation is demanding. The six-second example took about 15 minutes on the tested A40; the 15-second vertical 1K example took about 80 minutes. Start with a short clip before committing to a longer render.

This wiki is for everyday use. Exact runtime setup, model revisions, file hashes and validation records remain in the [repository documentation](https://github.com/eduardoabreu81/minimax-h3-forge-neo/tree/main/docs).

[Repository and installation README](https://github.com/eduardoabreu81/minimax-h3-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues)
