# Troubleshooting

The extension explains what is wrong instead of failing silently. Its messages appear in Forge's result area and in the console, starting with `[MiniMax H3]` or `H3`. Find yours below.

## At startup

| Console message | What to do |
| --- | --- |
| `[MiniMax H3] native backend enabled (torch ...)` | All good. |
| `[MiniMax H3] This Forge Neo is too old for the extension...` | Forge Neo lacks something the extension needs, listed below the message. Nothing was changed. Update Forge Neo (`git pull` on the `neo` branch) and restart. |
| `[MiniMax H3] failed to enable, Forge Neo is unchanged:` followed by an error | Forge Neo keeps working without H3. [Report it](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues) with the full console output. |
| `H3 native controls were not found for txt2img` | The panel could not attach to Forge's controls. Update Forge Neo and restart. |

## Selecting the model

| Message or symptom | What to do |
| --- | --- |
| The **MiniMax H3** panel does not appear | It only shows when an H3 checkpoint is selected. If your checkpoint is H3 and the panel stays hidden, the file was not recognized: check [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models). |
| `Select the H3 text encoder in Forge's VAE / Text Encoder field.` (or video VAE, audio VAE) | Select all three components under **VAE / Text Encoder**. |
| `More than one H3 ... is selected.` | Keep only one text encoder, one video VAE and one audio VAE. |
| `Unrecognized H3 component: <file>` | A selected module is not an H3 file (for example a VAE from another model). Deselect it. |
| `P-H3-Image and MiniMax H3 components are mixed` | Select either P-H3-Image's text encoder and VAE, or H3's text encoder, video VAE and audio VAE. See [Setting up MiniMax-H3-Image and P-H3-Image](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Still-Images#setting-up-minimax-h3-image-and-p-h3-image). |
| `MiniMax-H3-Image does not take the ...` / `The MiniMax-H3-Image diffusion model needs its own image VAE` | With a MiniMax-H3-Image checkpoint select only H3's text encoder (or P-H3-Image's) and `minimax_h3_image_vae_fp16`: no video VAE, no audio VAE. |
| `The selected checkpoint is not a recognized H3 diffusion model.` | The checkpoint is not H3, or uses a format that is not supported. |
| `The NVFP4 AWQ text encoder does not encode prompts correctly in Forge Neo.` | Use `qwen3vl_32b_minimax_h3_int8_convrot`, or the INT4 text encoder for a smaller file. |
| `<file>: llama.cpp GGUF text encoders keep the vision part in a separate file, which H3 cannot load.` | Use [unsloth's GGUF text encoder](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#text-encoders), which carries it inside, or a safetensors one: the INT8, or the [INT4](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#smaller-set-for-24-gb-and-16-gb-cards) for less RAM. |
| `<file> uses GGUF types Forge Neo cannot dequantize (IQ1_S...)` | Forge Neo reads GGUF builds from Q2_K to Q8_0, not the IQ ones. Pick a Q-type build. |
| `<file>: GGUF is supported for the H3 diffusion model and text encoder only.` | A GGUF VAE was selected; use the safetensors VAEs. |
| `H3 sampling produced NaN or Inf values` | The generation broke down and the video would be black or noise. Try another sampler, scheduler or attention option. |
| `The H3 video VAE produced NaN or Inf values` | The video VAE overflowed in half precision; start Forge Neo with `--fp32-vae`. |
| `H3 audio has NaN or Inf samples` | The sound came out invalid; turn off **Include generated audio** to keep the video. |
| `Upscaler <name> was not found` | Pick an upscaler from the **Upscale** list of the H3 panel. |
| `Selected H3 component is unavailable: <file>. Refresh the model list.` | The file was moved or deleted. Refresh the lists. |
| `Model file is unavailable` / `Invalid safetensors header` | The file is missing, incomplete or damaged. Download it again and compare its size. |
| `KeyError: 'model.diffusion_model.final_layer.video_out.weight'` with a Wan2GP checkpoint | Update to 0.14.0 or later: Wan2GP's MiniMax-H3-Image files load as they are. |
| `Regenerate 2K Detail ...` with a setting to change | The message names it: Upscale by 2, a Latent upscaler, Use same checkpoint and modules. See [Regenerate 2K Detail](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#regenerate-2k-detail). |
| `Regenerate 2K Detail needs the Open-H3 Regenerate 2K LoRA` | Put `open_h3_regenerate_2k_lora.safetensors` (6.2 GB) in `models/Lora` and refresh. |
| `... adaLN layers are made for the full build ... left out` (or the pruned build) | The LoRA was made for the other build. Use the version for your checkpoint, or keep a checkpoint of the other build in your checkpoints folder to convert it. |
| `Forge did not load the H3 model.` | Loading failed earlier; the console has the reason, usually a missing component or not enough RAM. |

## Generating

| Message | What to do |
| --- | --- |
| `H3 width and height must be multiples of 32, at least 64.` | Use sizes like 640×384, 1152×768 or 576×1024. |
| `H3 Frames must follow 17n + 5, from 5 to 362` | Use the Frames slider, which moves in steps of 17 (22, 73, 124, 158 ...). |
| `H3 makes one video per run: set Batch Count to 1.` | Set Batch Count to 1; Frames sets the length. |
| `Disable Hires. fix for H3 video generation.` / `Disable Restore faces for H3 generation.` | Turn them off. |
| `Disable variation seed and seed resize for H3.` | Turn off the extra seed options. |
| `Forge's scripts (X/Y/Z plot, Prompts from file...) work with H3 still images. For video, select Script: None.` | Set the Script dropdown to None for a video. |
| `H3 does not inpaint: remove the mask and use the plain img2img image input.` | Remove the mask; use the plain img2img image input. |
| `Add an input image for H3 in img2img: it becomes the first frame.` | In img2img, add a picture, or use txt2img. |
| `H3 does not take the latent upscale resize mode.` | Choose another **Resize mode** in img2img. |
| `The img2img input image did not reach H3.` | Set **Settings → VAE → VAE for Encoding** to **Full** and check the console for an earlier error. |
| `H3 Still image takes reference pictures, not a first or last frame.` | Choose **Video**, or turn off ImageStitch Integrated. |
| `the prompt is longer than the text encoder accepts` | Shorten the prompt. |
| `FastH3 checkpoint: use 8 steps and Shift 10; turn on Sparse Attention Integrated for its VSA attention` (console) | A reminder, not an error. |
| `Sparse Attention Integrated: H3 sparse attention (...)` (console) | H3's own sparse attention is in use. With **Verbose** on, each block reports whether it ran sparse or dense and why. |
| `on-the-fly LoRA: N quantized layers keep their quantized matmul` (console) | Normal in **Automatic (fp16 LoRA)** mode, or with a LoRA and **Never OOM** / a partly loaded checkpoint: the LoRA is added as a separate term. |
| A person or object "morphs" while turning, with Sparse Attention on | Set its **Timestep Range** to 0.50 - 1.00 and **Extra Tokens** to 256, or turn it off for that clip. See [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#sparse-attention-integrated). |
| `N images in ImageStitch Integrated: H3 uses the first one as the last frame.` (console) | With an FL2VA checkpoint the gallery holds one last frame. Keep only one image, or select a Ref2VA checkpoint for [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures). |
| `A Ref2VA checkpoint takes reference pictures, not a first or last frame.` | Select an FL2VA checkpoint for first and last frame, or write a reference prompt for the Ref2VA one. |
| `Reference pictures need a Ref2VA checkpoint.` | Select a checkpoint with `ref2va` in its name. The extension tells the modes apart by the file name, since their tensors are identical. |
| `H3 reference videos must last at least 2 seconds` / `H3 reference audio must last 2 to 15 seconds` | Use longer clips; audio clips longer than 15 seconds must be cut first. |
| `... lasts 40.00 s: H3 uses its first 15.00 s` (console) | Normal: reference videos may last 15 seconds in all, and a longer one is cut to its first seconds, sound included. |
| `H3 reference videos may last 15 seconds in all; ... would get 0.0 of them` | The videos before it already used the 15 seconds: remove a video or use shorter ones. |
| `Soundtrack ... needs a reference video` / `... has no sound` | The chosen **Soundtrack** needs that source, with sound; or choose **Generated**. |
| `The second H3 control uses the Fun ControlNet of the first` on every generation | A bug in 0.7.0 and 0.7.1: the **Second preprocessor** started on the first control's choice instead of Off. Update to 0.7.2 and restart Forge Neo. On purpose, it means a second control is set without a Fun ControlNet under **Control**. |
| `Select a Fun ControlNet model under H3 Control` / `Fun ControlNet ... was not found` | Put the Fun ControlNet in `models/ControlNet`, press 🔄 and select it. See [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control#setup). |
| `H3 inpainting needs the video to redraw` | Add the source video, or a control video, next to the mask. |
| `Forge Neo has no ... preprocessor` | Forge's built-in ControlNet extensions must be enabled. |
| `Acc (PDD) LoRA with 32 heads: it is made for the Euler sampler` (console) | Switch the sampler to **Euler** and use 8 steps. |
| The clip follows the prompt more than the control video | Describe the person and the place, not the moves, and leave out the pose or the direction the person faces. See [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control#tips). |
| `H3 Ref2VA takes up to 9 reference pictures; 10 were given` | Remove pictures from the ImageStitch Integrated gallery. In img2img the input image counts as `<Picture 1>`. |

## The video file

| Message or symptom | What to do |
| --- | --- |
| `FFmpeg is missing.` | The automatic install did not work (the console says why when Forge starts), or Forge was started with `--skip-install`, which skips it. Restart Forge with internet access, install FFmpeg and make sure it is on the `PATH`, or set **H3 FFmpeg executable** in **Settings → MiniMax H3**. |
| `H3 FFmpeg executable does not exist.` | The path in **Settings → MiniMax H3** is wrong. Correct it or clear it. |
| `H3 video export failed: ...` | FFmpeg could not write the file. The message ends with FFmpeg's own error; check disk space and the output folder. |
| The MP4 has no sound | Check that **Include generated audio** is on. Some players mute videos by default. |
| Where is the MP4? | From 0.11.0, in Forge Neo's videos output folder, named like the images (`00042-<seed>.mp4` by default); up to 0.10.0, in the txt2img or img2img output folder as `h3-<seed>-<id>.mp4`. The result area also says where it was saved. |
| Generation was interrupted | No MP4 is written. The next generation works normally. |

## Memory

| Symptom | What to do |
| --- | --- |
| Forge is killed (or the console just stops) while loading H3 | Not enough system RAM: H3 needs about 50 GiB with the tested files. Close other programs and start Forge fresh before loading H3. |
| Killed while adding a turbo LoRA or during a long clip with a LoRA | Set **Diffusion in Low Bits** to **Automatic (fp16 LoRA)** and load the model again. See [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#turbo-loras-and-system-ram). |
| Killed when changing the text encoder | Restart Forge, then select the new text encoder before generating. |
| `CUDA out of memory` at the first step on a 16 GB card, with gigabytes "reserved but unallocated" | Start Forge Neo with `--cuda-malloc`: the memory the text encoder left behind is fragmented. See [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards). |
| `CUDA out of memory` | Turn on **Never OOM Integrated** with the UNet always offloaded, or use fewer frames or a smaller size. On a 24 GB card, use the [smaller set](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#smaller-set-for-24-gb-and-16-gb-cards). Once, the first GGUF clip after loading the model ran out by a few MB and the same clip then ran normally: try again before changing settings. |
| Out of memory on the **second** clip in a row with a first and last frame, or on an edit with several pictures, while the first one ran | Update to 0.16.0: the text encoder needed more VRAM for the pictures than the extension kept free. |
| `CUDA out of memory` with a long reference video | Use a smaller reference video, about 288×512: it shows the motion as well and costs much less. See [Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound#tips). |
| `released the replaced H3 model without copying it to system RAM` (console) | Normal: the extension frees H3 before Forge loads another model, to avoid running out of RAM. |

## Quality

| Symptom | What to do |
| --- | --- |
| An edit comes out with harsh contrast and burned colours | Update to 0.16.0, or use another seed than the one that made the picture. See [Editing with the same seed](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Still-Images#editing-with-the-same-seed). |
| A fine grid over a pDMD picture | Use 4 steps instead of 2. |
| The background cross-fades halfway between a first and a last frame | The two pictures show the same place behind a moving subject. See the [tips](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame#tips). |
| The live preview stays blurry | Set **Live Preview Method** to **TAESD**; the taeh3 decoder downloads by itself to `models/VAE-taesd`. |
| MiniMax-H3-Image faces or text look poor | Write a long, detailed English description (a short or JSON prompt gives weaker pictures), and keep **[H3] MiniMax-H3-Image below 4 MP** on its default. See [Faces at 1080p](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#faces-at-1080p). |
| Distorted or melting picture | Use a larger size: 768 on the short side is best, at least 544 with a turbo LoRA. |
| Weak or garbled speech | Use 20 steps, or at least 12 with a turbo LoRA. Keep the line short for the clip length. |
| Invented text or signs | Common at 8 steps; add "no subtitles, no text" to the prompt or use more steps. |
| The last event of the prompt is missing | Give it time: put events in order with timings and leave room at the end, or use more frames. |
| Unwanted music | Say "No music" in the prompt. At CFG 1 the negative prompt is ignored. |
| A different video from ComfyUI with the same seed | Expected: Forge and ComfyUI produce noise differently. |
| A reference person or object does not look like the picture | Describe in `subject_definitions` what to keep (face, hair, clothes, shape) and use the full-reference format; see [Reference Pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures#writing-the-prompt). |
| Poor sound with the Ref2VA turbo LoRA | Expected at its 4 steps; use 20 steps for clips with speech or music. |
| The last frame is not reached | Give the clip a few seconds, and keep **Add MiniMax's frame instruction to the prompt** on. |

## Reporting a problem

Open an [issue](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues) with:

- the full console output from startup to the error;
- your GPU, system RAM and Forge Neo version (shown at the bottom of the page);
- the files selected (the **Components** section of the H3 panel);
- the settings, ideally the `.json` file saved next to the video.
