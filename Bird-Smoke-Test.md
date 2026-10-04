# Bird smoke test: first T2V with audio

This is the **original, untrimmed first test clip** from the working Forge Neo integration. It confirms the initial text-to-video and audio export path with a deliberately short request.

It was made with **version 0.1.2** and its DiffSynth runtime. Version 0.2.0 runs the same prompt and settings in 53.5 seconds instead of 312.3, with a different picture, since the noise now comes from Forge's RNG.

[![The bird test preview](https://raw.githubusercontent.com/eduardoabreu81/minimax-h3-forge-neo/main/.github/images/bird-smoke-test.jpg)](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/bird-smoke-test.mp4)

**[Watch or download the MP4 with sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/.github/media/bird-smoke-test.mp4)**

## Prompt

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

Negative prompt was empty.

## Settings and result

| Item | Recorded value |
| --- | --- |
| Extension | 0.1.2, work in progress |
| Generation | Forge Neo txt2img Generate callback |
| Test date | 2026-10-02 |
| GPU | One NVIDIA A40, advertised 48 GB VRAM |
| Allocated system RAM | 50 GB |
| Resolution | 640×384 |
| Frames / frame rate | 22 / 24 FPS |
| Duration | 0.916667 s of video; approximately 0.917 s of audio |
| Steps / CFG | 20 / 1 |
| Sampler / schedule | Euler / Simple |
| Seed | 123 |
| Memory usage | Economical |
| Include generated audio | Enabled |
| Full request time | 312.3 s (5 min 12 s) |
| Forge-reported time | 311.1 s |
| Sampled system GPU memory peak | 24.3 GiB |
| Torch active / reserved peak | 23.90 / 23.92 GiB |
| Video encoding | H.264 |
| Audio encoding | AAC, stereo, 32 kHz |
| File size | 110,574 bytes |

The test used the standard **FL2VA INT8 ConvRot H3 diffusion model and Qwen3-VL text encoder**, plus the **original FL2VA video and audio VAEs**. Exact source revisions and hashes are in the [environment records](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/BENCHMARK_ENVIRONMENT.json).

## Validation

The complete MP4 decoded without errors. Video frame count, resolution and duration were checked, and decoded audio was nonzero, with RMS about **−22.25 dBFS**. The original file is published without reencoding; its SHA256 is:

```text
5675c13579044e31370149a22330254639eec1f928cec58e43cff22c3a30357c
```

This short smoke test does not establish sustained motion quality, birdsong fidelity or exact sound synchronization. Those remain separate assessments. The [full smoke-test record](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/docs/RUNPOD_SMOKE_RESULT.json) preserves the evidence.

For longer scenes, see the [15-second neon alley and six-second laundromat examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples-and-Benchmarks).
