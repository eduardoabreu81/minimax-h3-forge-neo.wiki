# Settings and controls

H3 uses Forge Neo's normal controls. This page explains what each one does for a video and what the **MiniMax H3** panel adds. How to write the prompt is on its own page: [Writing Prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Writing-Prompts).

## The MiniMax H3 preset

Pick **MiniMax H3** (**h3** on an older Forge Neo) in the **UI** preset selector at the top of Forge. It sets the starting point of the reference workflows:

| Setting | Value |
| --- | --- |
| Sampler | Res Multistep |
| Schedule type | Simple |
| Steps | 20 |
| CFG | 1 |
| Shift | 12 |

Every Forge sampler and schedule works with H3; these are just the tested defaults. With the turbo LoRA use Euler at 8 steps and Shift 12, and with pi-H3 Euler at 4 steps ([Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options)). Euler at 12 steps also gives good results (see the [motorcycle clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#motorcycle-through-a-synthwave-city)). When you select an H3 checkpoint without the preset, the extension still switches the sampler to Res Multistep, the schedule to Simple and CFG to 1 once; you can change them afterwards. A preset of your own made from **MiniMax H3** in Forge's **Preset Editor** works the same.

## Frames: the length of the video

While an H3 checkpoint is selected, **Batch Size** becomes **Frames**, with the duration shown next to it. H3 runs at **24 frames per second** and needs a frame count on its **17n + 5** grid, so the slider moves in steps of 17:

| Frames | Length | Frames | Length |
| ---: | ---: | ---: | ---: |
| 5 | 0.21 s | 158 | 6.58 s |
| 22 | 0.92 s | 192 | 8.00 s |
| 73 | 3.04 s | 243 | 10.13 s |
| 124 | 5.17 s | 362 | 15.08 s (the maximum) |

The default is 124 frames (about 5 seconds). **Steps** stays the quality control, as with any model. Time grows faster than the length: a 15-second clip takes much more than five times a 3-second one, because every frame attends to every other frame.

## Width and height

- Both must be **multiples of 32**, at least 64.
- The model was trained around a 1K canvas; **768 pixels on the short side** gives the best results: 1152×768, 768×1152, 1024×576, 576×1024.
- Small sizes are fine for quick checks, but below about 544 on the short side the picture degrades, and with the turbo LoRA it can distort.
- Wide and tall formats both work. Sizes used in the [examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples): 576×1024, 1024×576, 768×1152, 1152×768, 960×544, 448×672, 640×384.
- **Still images** with MiniMax-H3-Image and P-H3-Image go well past 2048, but Forge's Width and Height sliders usually stop there. [Resolution Plus](https://github.com/eduardoabreu81/sd-resolution-plus-neo) raises them to 8192 and adds presets by megapixels (4, 8, 16 MP) and a ratio lock.

## Shift

With the MiniMax H3 preset, Forge's **Shift** slider sets H3's video flow shift.

| Use | Shift |
| --- | ---: |
| Regular generation (20 steps) | 12 |
| Turbo LoRA at 8 steps, from 544p up | 12 |
| pi-H3 adapter | not used (its own: 12, and 3 for the sound) |
| FastH3 8-step checkpoint | 10 |

Outside the MiniMax H3 preset the Shift slider belongs to the other preset (for example as Distilled CFG) and H3 keeps 12. The sound has its own shift, the **Audio shift** slider in the H3 panel (below).

## CFG and the negative prompt

H3 is used at **CFG 1**, where the negative prompt is ignored. CFG above 1 works: the prompt and the negative prompt are sampled separately, as ComfyUI does, which costs about 50% more time (72 s against 112 s on a short clip at CFG 3). Turbo LoRAs and FastH3 expect CFG 1.

## The MiniMax H3 panel

The panel shows up below the generation settings when an H3 checkpoint is selected.

| Control | What it does |
| --- | --- |
| **Mode** line (0.16.0) | What the current settings will make, and how long it is: **Text to video**, **First and last frame**, **References (2 pictures)**, **Still image edited from 1 picture**... with the guide and the motion control when they are set. It follows the checkpoint, the pictures and the Frames slider. |
| **Output** | **Video** writes an MP4. **Still image** returns a single picture as a PNG: a true single frame, with any H3 checkpoint, so the same seed gives another picture than the 5-frame still of older versions. In img2img, with Still image, the input image and the ImageStitch gallery are reference pictures (`<Picture 1>`, `<Picture 2>`...) for an edit, not a first or last frame. With MiniMax-H3-Image and P-H3-Image, Output is set to Still image by itself. |
| **Last frame** (0.16.0) | The last picture of the video, with an FL2VA checkpoint. It wins over a picture in ImageStitch Integrated. See [First and Last Frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame#last-frame). |
| **Add MiniMax's frame instruction to the prompt** (0.16.0) | On by default. With a first or last frame, the model reads the line it was trained with before your prompt, which stays as you wrote it. Turn it off to repeat a clip made before 0.16.0. |
| **Include generated audio** | On: the MP4 has stereo sound. Off: the MP4 has no audio track. H3 always computes picture and sound together, so turning it off does not make generation faster. |
| **Better sound with speed LoRAs** | Off by default. With a speed LoRA or pi-H3, H3 redoes the sound without the LoRAs after the clip is made, watching the clip; the picture does not change ([Better sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#better-sound)). Hidden for still images. |
| **Audio shift** | The flow shift of the sound, 3 by default (as in ComfyUI). Other values give another take of the same sound: at 6 the same line was delivered with a different rhythm, with a pause after the first words, and a little louder. Neither is better; try both. Values other than 3 are saved in the infotext. |
| **Soundtrack** | The MP4's sound: **Generated** (H3's own), or the original sound of the **Guide**, the **Control video** or **Reference video 1**. See [Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound#soundtrack). |
| **Reference video and audio** (Ref2VA) | Up to 3 videos and 3 audio clips as references, and **Use each video's soundtrack**. See [Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound). |
| **Guide** | A video and/or a sound anchored at a frame of the clip: **Guide video**, **Use the guide video's soundtrack**, **Guide audio**, **Guide frame**. |
| **Control** | The **Fun ControlNet**, **Control video**, **Preprocessor**, **Inpainting mask**, **Source video to redraw**, **Strength**, **Start**, **End**, and a **Second control**. See [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control). |
| **Upscale** | **Upscaler** and **Upscale by** (up to 4): enlarges the finished video frame by frame with Forge's own upscalers and saves it next to the original as `...-upscaled.mp4`. Use **4x-UltraSharp** for detail or **Lanczos** for a clean, instant enlargement; see [Choosing an upscaler](#choosing-an-upscaler). Not used for Still image. |
| Status line | Tells you what is missing (for example a VAE) or what the current mode does. |
| **Components** | The checkpoint, text encoder and VAEs the extension recognized, with their quantization, and the mode: FL2VA (text, first and last frame) or Ref2VA (reference pictures). |
| Picture note | A reminder of how the pictures are used: [first and last frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) with an FL2VA checkpoint, [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures) with a Ref2VA one. |

## Seeds and reproducibility

The seed works as usual: the same seed, prompt and settings give the same video on the same setup. The noise comes from Forge's RNG (the **Random number generator source** setting), so a seed does not give the same video as in ComfyUI. Keep the seed fixed while you compare settings.

An **edit** of a still image gets noise of its own (0.16.0), so the seed that made the picture is as good as any other: see [Editing with the same seed](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Still-Images#editing-with-the-same-seed). Edits made with an older version come out different with the same settings; pictures and videos from text do not change.

## Progress

A step of a long clip takes many seconds, so the progress bar also counts inside it (0.16.0): **Step 3/20, block 24/50**. H3 runs its 50 blocks once per step. It costs no time: 2.10 s per step with and without it on a short clip.

## Live preview

Forge's live preview works with H3 and shows the **middle frame** of the clip while it is generated.

- **RGB** (Forge's default) shows a small, rough color preview at the latent size. It costs nothing.
- **TAESD** uses madebyollin's [taeh3](https://github.com/madebyollin/taehv) video preview decoder, downloaded automatically (22 MB) to `models/VAE-taesd` the first time. It shows the middle frame at full size and is already clear about halfway through the steps. If it cannot be used, the extension falls back to the RGB preview and says so in the console. Kijai's earlier taeh3 file still works if it is the one in that folder.

![TAESD against RGB live preview](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/live-preview.jpg)

Set it with **Live Preview Method** in Forge's settings, under the live preview options.

## Output files

- From 0.11.0 the MP4 is saved where Forge Neo saves its own videos: the **Output directory for videos**, or the single **Output directory** when Settings sets one, in the same subfolder pattern as the images when **Save Images to Subdirectory** is on. It is named like Forge's images, the counter and then the images' file name pattern: `00042-<seed>.mp4` by default. Without the counter, a repeated name gets `-1`, `-2` instead of replacing a file. Up to 0.10.0 it went to the txt2img or img2img folder as `h3-<seed>-<id>.mp4`.
- A `.json` file with the same name records the prompt, the negative prompt, the size, frames, sampler, schedule, steps, CFG, seed, whether sound and first/last frames were used, and the full infotext.
- The infotext is also written into the MP4's comment field, so the settings travel with the file.
- The video is H.264 with AAC stereo sound, written by FFmpeg.
- With **Upscale** on, the enlarged copy is saved next to it with `-upscaled` added to the name.

## Choosing an upscaler

The **Upscale** list holds Forge's own upscalers, plus any model you put in `models/ESRGAN`. Each frame is enlarged on its own, so a model that invents detail also changes it a little from frame to frame. The same 2× enlargement of the fisherman clip (a 384×256 part of it, 2 seconds):

[![Lanczos, ESRGAN, 4x-UltraSharp and RealESRGAN x4plus](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/upscalers-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/upscalers-compare.mp4)

| Upscaler | Result | Flicker of fine detail |
| --- | --- | ---: |
| **Lanczos** (built in) | Clean and a little soft; instant | 0.68 |
| **ESRGAN** (built in, downloaded the first time) | A grid texture on the beard and jagged edges on the horizon | 1.26 |
| **[4x-UltraSharp](https://huggingface.co/Kim2091/UltraSharp/blob/main/4x-UltraSharp.safetensors)** | **The sharpest without artifacts**: natural beard and cap texture | 1.28 |
| [RealESRGAN x4plus](https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth) | Over-smoothed, the post and the beard look painted | 1.47 |

(Flicker: how much the finest detail changes between consecutive frames; lower is steadier.)

- For **detail**, download **4x-UltraSharp** into `models/ESRGAN`, refresh, and pick it.
- For a **clean** enlargement with no invented detail, use **Lanczos**.
- Model upscalers take time: ESRGAN needed about 4 seconds per frame on an A40 (5 minutes for a 3-second 1152×768 clip, 2×). Lanczos is instant.

The ESRGAN clip was made in Forge on an A40; the 4x-UltraSharp and RealESRGAN ones with the same models and the same steps (4× by the model, then Lanczos down to 2×), outside Forge.

## Not available with H3

**Hires. fix** and the **Refiner** are hidden while an H3 video checkpoint is selected and come back with any other model. With **MiniMax-H3-Image** and **P-H3-Image**, Hires. fix stays and runs [Regenerate 2K Detail](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#regenerate-2k-detail). The extension refuses these with a clear message instead of ignoring them:

- **Hires. fix** with H3 video, **Restore faces**, **inpainting** (img2img masks), variation seed and seed resize
- Batch Count above 1 (Frames sets the length instead)
- Generation **scripts** (X/Y/Z plot, Prompts from file...) for video: they work with still images only, so set the Script dropdown to None for a video
- The **Just resize (latent upscale)** resize mode in img2img
- First or last frame with **Still image** output

This page is about Forge Neo. What differs on reForge is on its own page: [reForge](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/reForge).

## Settings tab

**Settings → MiniMax H3** holds the FFmpeg path, the **Output scale** of still images, the **LCM noise** of the H3-Image LCM sampler and, from 0.14.0, **[H3] MiniMax-H3-Image below 4 MP**: a smaller Width x Height is generated at 4 MP and scaled down (the default), or at the size asked. See [Below 4 MP](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#below-4-mp).

## Writing prompts

See [Writing Prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Writing-Prompts): the model's own prompt layouts, the instruction lines for first and last frame, the reference format and tips for sound, speech and music.
