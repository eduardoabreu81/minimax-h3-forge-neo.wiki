# Roadmap and current limits

**Work in progress.** This is a working extension, not complete support for every H3 file or ComfyUI workflow. The plans below are not promises or dates.

## New in 0.14.0

- Wan2GP's H3 checkpoints, VAEs and LoRAs load as they are
- **pDMD**: MiniMax-H3-Image and P-H3-Image in 2 or 4 steps
- **Regenerate 2K Detail** for still images through Hires. fix - a two-stage pass for stills; the one for video is still ahead
- MiniMax-H3-Image below 4 MP on a 4 MP canvas, P-H3-Image's text encoder for video, Wan2GP's Sol and LightVAE decoders, LoRAs across the full and pruned builds

See [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills).

## Works now (0.7.3)

Everything here was generated on an NVIDIA A40 (48 GB) with about 50 GB of system RAM; 0.5.0 was also tested on an RTX 4090 (24 GB) and 0.6.0 on an RTX 2000 Ada (16 GB).

- **Text to video with sound**, up to 15 seconds, on Forge Neo's own loader, samplers and memory management
- **First and last frame**: img2img picture as the first frame, ImageStitch Integrated picture as the last, or both
- **Reference pictures (Ref2VA)**: up to 9 pictures that define people, places and objects
- **Reference videos and audio clips** for Ref2VA (up to 3 of each), longer videos cut to the 15 seconds H3 takes
- **Guide**: a video or a sound anchored at a frame of the clip, with any checkpoint
- **Soundtrack**: the original sound of a guide, control or reference video in the MP4
- **Fun ControlNet-Union 2.0** with Forge's preprocessors (pose, depth, canny, HED, MLSD, scribble, gray), a second control and **video inpainting**
- **Acc 8-Step LoRAs** (alibaba-pai), with other LoRAs and in every LoRA mode
- **16 GB cards with 32 GB of RAM** with the smaller set: weights stay file-backed in system RAM when they leave VRAM
- **ck attention** (`--use-ck-attention`), 3-10% faster
- Forge Neo's own **Spectrum Integrated** at its defaults, 21-25% faster
- **Still image** and **video without sound**
- The **h3** UI preset, **Frames** in place of Batch Size, Shift on the preset slider
- **Turbo LoRAs** (Comfy-Org FL2VA 8-step and Ref2VA 4-step), on the fly or merged
- **FastH3 8-step V2**, with full attention or its own sparse attention (VSA)
- **Community checkpoints** in supported formats (tested: H3 Eros Max beta5 INT8 and W4A8)
- The Comfy-Org, original MiniMax and Kijai INT8 video VAEs
- **Live preview**, sharp with **TAESD** (madebyollin's taeh3), **Never OOM Integrated**
- **Sparse Attention Integrated** with H3's prompt, pictures and soundtrack kept exact, and **FastH3's VSA**
- The **Audio shift** slider
- On-the-fly LoRAs that keep the INT8 layers quantized
- **Safe model switching**: H3 is released before Forge loads another model, so switching does not run out of RAM
- **24 GB cards** with Forge's own offloading (RTX 4090, 10-second clips up to 960×544)
- **Smaller files**: Kijai's W4A8 checkpoint, Merserk's INT4 text encoder, tsolful's mixed INT4/INT8 checkpoint, **GGUF checkpoints** from Q2_K to Q8_0 and **unsloth's GGUF text encoder** (0.7.3)
- **Smaller text encoders** (experimental): Qwen 3.5 2B, 4B or 9B, or Qwen 3.8 27B, with a Plato's Key in place of the 32B, for H3, MiniMax-H3-Image and P-H3-Image (0.10.0)
- **Cleaner MiniMax-H3-Image stills** (experimental): TensorForger's Steppe translator decodes them through the FLUX.2 VAE; the Ostris H3 Image VAE works as a swap (0.10.0)
- **Upscale of the finished video** frame by frame with Forge's upscalers (0.7.3)
- **Hires. fix and the Refiner hidden** while an H3 checkpoint is selected, and a clear message instead of a black video when a generation breaks down (0.7.3)
- **Faster MP4 saving** (0.7.1): finished frames go straight into the MP4

## Next: longer videos and steadier sound

- **Long videos in segments**: clips longer than 15 seconds made of shorter ones, each continuing the previous one, with color matching and a new seed at cuts.
- **Guide sound kept as it is**: today H3 can drift away from a guide sound halfway through (for example the music changes mid-clip), and Soundtrack only puts the original sound back in the MP4. Keeping the guide sound fixed while the video is made would let the picture follow it to the end, for lip sync and music videos.
- **Motion-only references made for you**: the person in a reference video masked, shown in negative and shrunk automatically, as in [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap#with-a-motion-only-reference); it needs a segmentation model that recognizes people.
- **Reference video size**: an option to read reference videos smaller, for speed and memory.
- **Camera moves**: ready-made camera motions (push in, pull back, orbit, drone) with a camera LoRA.
- **Person removal**: akatz-ai's Person Remover LoRA, which needs the same two pieces as above (long videos in segments and a model that finds people).

## Later: two-stage video ("hires fix" for video)

A quick draft at low resolution, then a 3D latent upscale and a short refinement (about 6 steps at denoise 0.4), as some ComfyUI workflows do. It gives a fast preview of the motion before spending time on the full size. It needs its own version of Forge's hires pass for H3's packed video+audio latent.

## Speed

- **[Veda](https://github.com/veda-sparse/Veda-on-ComfyUI) sparse attention** ([#9](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/9)): a learned predictor that picks about 10% of the attention tiles, with its own INT8 Triton kernel, reported 1.5 to 2 times faster than default and Sage attention at about 1 MP and 10 to 15 seconds. First a comparison on a rented GPU against Sage and the extension's own sparse attention, for speed and quality; then a port if it pays off. It needs an RTX 30 card or newer (SM80+) and Triton, and was trained with the 8-step Turbo LoRA
- A **lighter video VAE** (LynnReal) for faster decoding
- 960×544 and longer clips on 16 GB cards without Never OOM
- Merged LoRAs already cost nothing per step; on the fly they still cost about 10%

## Memory and smaller machines

Forge loads the checkpoint, text encoder and VAEs together: about 50 GiB with the INT8 set, about 31 GiB with the smaller set that runs on 24 GB cards. Since 0.6.0 the weights stay file-backed in system RAM when they leave VRAM, so 16 GB cards with 32 GB of RAM already work.

Next:

- The 0.7 features (Fun ControlNet, reference videos and sound, Guide, Acc 8-Step LoRAs) on 24 GB and 16 GB cards: so far they were only made on the A40
- 12 GB cards, with GGUF checkpoints and Never OOM

Each step needs measurements first.

A separate extension that releases replaced models early for **any** large model (Wan 2.2, Flux, Qwen-Image), not just H3, is also planned.

## More files

Each needs its own check before it is listed as working:

- The **NVFP4 AWQ text encoder** (refused today: prompts come out wrong in Forge)
- **llama.cpp GGUF text encoders**, which keep Qwen3-VL's vision part in a separate file (unsloth's GGUF text encoder already works)
- The **full INT8 checkpoint** (needs more RAM)
- INT8 repacks of LoRAs
- The **larryvrh turbo LoRAs**, which need their own key mapping and the per-block `adaln_proj` layers
- More of Kijai's files: the ELM longlive, PDMD, DMAD and flashgen LoRAs, and the W6A8 g32 Ref2VA checkpoint

## More creative controls

- First and last frame with Still image, and image editing from a first frame

## Principles

- UI and public documentation in English; features fit Forge's existing controls and the H3 panel, with a new tab only for a concrete reason.
- **Frames is the length, Steps is the quality.**
- Unsupported combinations get a clear message, never silent fallbacks.
- The model's own formats are kept as they are (for example `<Picture N>` for keyframes), without aliases.
- The extension never edits Forge Neo's files.
- Each release is checked against the latest Forge Neo before it goes out.
