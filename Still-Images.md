# Still Images

Every picture on this page was made **inside Forge Neo** by this extension, from the `feat/minimax-h3-image` branch that became 0.9.0, on one NVIDIA RTX 6000 Ada (48 GB) on RunPod, Forge Neo 2.32, with the INT8 ConvRot files of each model. Click a picture to open it at full size.

Three models make stills:

- **[MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)**, MiniMax's image model - the **MiniMax-H3-Image** preset (**h3i** on an older Forge Neo), with H3's text encoder (or P-H3-Image's, as an experiment)
- **[P-H3-Image](https://huggingface.co/PrunaAI/P-H3-Image-Comfy)** by PrunaAI - the **P-H3-Image** preset (**ph3** on an older Forge Neo), with its own text encoder and VAE
- **H3 itself**, with **Output: Still image** in the H3 panel - the **MiniMax H3** preset (**h3** on an older Forge Neo) and H3's video files

> [!TIP]
> From 0.14.0: Wan2GP's checkpoints load as they are, the **pDMD** LoRA makes both image models finish in 2 or 4 steps, Forge's **Hires. fix** runs Regenerate 2K Detail, and MiniMax-H3-Image pictures below 4 MP are made on a 4 MP canvas. See [Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills).

> [!TIP]
> For a cleaner picture at 100% zoom, MiniMax-H3-Image can be decoded through the FLUX.2 VAE with Steppe, or with the Ostris VAE: see [Image Decoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Image-Decoders).

## Contents

- [Setting up MiniMax-H3-Image and P-H3-Image](#setting-up-minimax-h3-image-and-p-h3-image)
- [The same prompt with each model, and two edits](#the-same-prompt-with-each-model-and-two-edits)
- [8 megapixels: surfer and beach](#8-megapixels-surfer-and-beach)
- [Editing with P-H3-Image: write the change in detail](#editing-with-p-h3-image-write-the-change-in-detail)
- [Editing with the same seed](#editing-with-the-same-seed)
- [H3's video checkpoint as a still model](#h3s-video-checkpoint-as-a-still-model)
- [Speed and memory](#speed-and-memory)

---

## Setting up MiniMax-H3-Image and P-H3-Image

Both image models are **experimental**, since 0.9.0. They make still images only, from text or edited from pictures.

### Files

| Model | Checkpoint (`models/Stable-diffusion`) | Text encoder (`models/text_encoder`) | VAE (`models/VAE`) |
| --- | --- | --- | --- |
| **MiniMax-H3-Image** | `minimax_h3_image_pruned_*` from [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/tree/main): bf16, int8_convrot or w4a8 | H3's own `qwen3vl_32b_minimax_h3_int8_convrot`, the same file as for video | `minimax_h3_image_vae_fp16`, from the same repository |
| **P-H3-Image** | `p-h3-image_*` from [PrunaAI/P-H3-Image-Comfy](https://huggingface.co/PrunaAI/P-H3-Image-Comfy/tree/main): bf16, int8_convrot or w4a8; or H3's FL2VA checkpoint with `p-h3-image_lora_bf16` | its own Qwen3-VL 4B text encoder from the same repository: bf16, int8_convrot or w4a8 | its own VAE from the same repository: bf16 or int8_convrot |

No video VAE and no audio VAE: the image models do not use them.

- MiniMaxAI's original image VAE (`vae/diffusion_pytorch_model.safetensors` in [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)) has the same tensors and works too. MiniMaxAI's original `transformer/` folder is split into several files and cannot be selected: use Comfy-Org's single file.
- The NVFP4 text encoder is refused, as for H3 ([Troubleshooting](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Troubleshooting#selecting-the-model)).
- Other files that work: Wan2GP's checkpoints, image VAE and int8 text encoder ([Wan2GP Files and Faster Stills](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills)), a small Qwen 3.5 with its key in place of either text encoder ([Smaller Text Encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders)), and two cleaner decoders for MiniMax-H3-Image ([Image Decoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Image-Decoders)).

### Presets

| UI preset | Sampler | Schedule type | Steps | CFG | Size |
| --- | --- | --- | ---: | ---: | --- |
| **MiniMax-H3-Image** (**h3i** on an older Forge Neo) | H3-Image LCM | Simple | 6 | 1 | 2048x2048 |
| **P-H3-Image** (**ph3** on an older Forge Neo) | Euler | not used | 8 | 1 | 2048x2048 |

Neither preset has a Shift slider. Forge Neo keeps a checkpoint and a **VAE / Text Encoder** selection for each preset: select the files once in each one, and from then on switching between **MiniMax H3**, **P-H3-Image** and **MiniMax-H3-Image** switches the files too. The presets show in Forge's **Preset Editor** (Settings > System), where you can change them. A preset is a convenience: the files you select decide which model runs.

### How the extension tells them apart

- **By the files.** P-H3-Image's checkpoint cannot be told from H3's, so the text encoder and VAE selected under **VAE / Text Encoder** decide. MiniMax-H3-Image's checkpoint has no audio stream, and its VAE's decoder is half as wide as P-H3-Image's.
- The **Components** section of the MiniMax H3 panel shows **Mode: MiniMax-H3-Image** or **Mode: P-H3-Image**, and the infotext records `H3 Variant`.
- Mixing P-H3-Image's files with H3's, or adding H3's video or audio VAE to an image model, is refused with a message that says what to deselect.
- With MiniMax-H3-Image, **P-H3-Image's text encoder** (about 5 GB in INT8, against 25.3 GiB for H3's) and **P-H3-Image's VAE** are accepted in place of its own, as experiments; the console and the infotext (`H3 Experimental`) say so. Both come from [aoleg's fork](https://github.com/aoleg/pruna-P-H3-Image-forge-neo).
- **Output** is set to **Still image** by itself and locked while these files are selected; an API request that asks for Video gets a still too.

### Editing

- In **img2img**, the input image is `<Picture 1>` and the **ImageStitch Integrated** gallery holds the next ones: up to **16** pictures in all for MiniMax-H3-Image, **9** for P-H3-Image. Name them in the prompt: "put the hat from `<Picture 2>` on the man in `<Picture 1>`".
- **MiniMax-H3-Image** gets the pictures before the prompt, labelled `Picture 1:`, `Picture 2:` as ComfyUI does, and the prompt as you wrote it. Its text encoder sees each picture at 1024 pixels on the short side, its VAE at 1024 to 2048, whatever the picture's size.
- **P-H3-Image:** an instruction that does not start with `Edit <Picture` is sent as `Edit <Picture 1>. ` followed by your text, as in PrunaAI's workflow. Describe the result in detail: see [Editing with P-H3-Image](#editing-with-p-h3-image-write-the-change-in-detail).
- The guide, the Fun ControlNet and reference videos and audio are refused with the image models.
- **Snapback** (0.13.0): with aoleg's stand-alone [Snapback](https://github.com/aoleg/sd-forge-neo-Snapback) extension installed, an edit of `<Picture 1>` gets the parts it did not change put back from the original, pixel for pixel, so a chain of edits does not drift. It applies when the input image has the proportions of the output (within 2%), with both image models; Snapback's own settings decide the rest. An H3 edit comes back zoomed by 0.5 to 0.8% about the centre, so Snapback lines the two pictures up before comparing them. Checked on the CPU.

### Samplers and schedules

**MiniMax-H3-Image** carries six output heads, one for each stretch of the denoising. Its default, **H3-Image LCM** on **Simple** at **6 steps**, follows the grid the checkpoint declares for them (MiniMax's published one when a file has none) and is MiniMax's own recipe. LCM adds fresh noise after each step, so the picture comes out clean where Euler leaves speckle at the grid's last step.

For **Euler** and **Heun**, the **Schedule type** list adds four schedules, each ending at a noise level of 0.42 or above, where the picture stays clean (from aoleg's same-seed tests, [#8](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/8)):

| Schedule type | Result |
| --- | --- |
| **H3-Image 8-step** | The crispest; followed a long description a little more closely in our tests |
| **H3-Image 8-step softer** | Between the 8-step and P-H3-Image's grid on sharpness and fine grain |
| **H3-Image 6-step** | The checkpoint's own grid, with its last step lifted |
| **P-H3-Image** | P-H3-Image's grid, softer still |

Forge's own schedules follow the checkpoint's grid too, and each step blends the heads of the stretches it spans. There is no flow shift and no CFG: MiniMax's own servers accept only 6 steps and guidance 1. The infotext's `H3 Sigmas` names the schedule used.

**LCM noise** (0.13.0): **Settings → MiniMax H3 → [H3] LCM noise, first step** and **[H3] LCM noise, last step**, 1.10 and 0.90 by default, from 0.5 to 2.0, set how much fresh noise the H3-Image LCM sampler adds between steps: higher adds fine texture, lower smooths. The steps between run linearly from one value to the other. The infotext records values other than the defaults, and pasting it sets them back. Other samplers do not use them.

**P-H3-Image** always samples on its own grid (read off the same curve for another step count), whatever the Schedule type, with both flow shifts at 1, whatever the Shift and Audio shift sliders. Use Euler, 8 steps, CFG 1.

### Blank reference (experimental)

A **Blank reference** section in the MiniMax H3 panel (0.12.0), for MiniMax-H3-Image in text to image: the model gets a black 1024x1024 picture as `<Picture 1>`, as if for an edit, without editing anything. **From** and **to** set the part of the denoising that sees it, in percent; each sixth is one of the model's six steps, at any step count or schedule.

- The default, **33 to 100**, keeps the composition of the plain prompt, and in aoleg's tests at 16 MP gave about 12% less pixel-level grit and a little more colour.
- **0 to 100** gives denser colour and deeper shadows, but changes the composition as another seed would.
- With the blank reference, aoleg found LCM noise at 1.2 and 0.9 gave the least grit.
- The infotext records the range (or `off`), and pasting it sets the panel back; an infotext made before 0.12.0 leaves the panel as it is.
- An edit keeps its own pictures and does not use it; nor do P-H3-Image and H3. With a [Plato's Key](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders) the text encoder does not see the picture, but the checkpoint still does.

From [aoleg's fork](https://github.com/aoleg/pruna-P-H3-Image-forge-neo), whose tests the numbers above come from. Checked on the CPU, not yet on a GPU with this extension.

### Sizes

- **MiniMax-H3-Image:** MiniMax gives a working range of about 4 to 20 megapixels, best around 16 MP: 4096x4096, 4736x3552, 5472x3072, 6272x2688. A smaller size is generated on a 4 MP canvas and scaled down ([Below 4 MP](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#below-4-mp)). The VAE decodes in 256-pixel tiles, as MiniMax's configuration does.
- **P-H3-Image:** up to about 8 megapixels; 2048x2048 is its preset size.
- Forge's Width and Height sliders usually stop at 2048: [Resolution Plus](https://github.com/eduardoabreu81/sd-resolution-plus-neo) raises them to 8192.

### Not included

- The **prompt expanders**: MiniMax-H3-Image-PE, the Qwen 3.5 9B Comfy-Org suggests, and PrunaAI's 9B prompt upsampler. Write the long description yourself, or let [Prompt Refiner](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#writing-the-long-prompt) write it.
- ComfyUI's attention choice stored in the int8 MiniMax-H3-Image checkpoint (`comfy_attention.config`) is dropped at load: Forge's own attention runs.
- P-H3-Image's int8 and w4a8 text encoders store the word table in ConvRot INT8; it is turned back into a plain bf16 table when it loads (about 0.8 GB).

---

## The same prompt with each model, and two edits

[![Six bakery pictures: P-H3-Image, MiniMax-H3-Image with each text encoder and recipe, and two edits](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/models-and-edits.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/models-and-edits.jpg)

One long English description of a bakery in Lisbon, seed 123, 2048x2048:

1. **P-H3-Image**, Euler, 8 steps
2. **MiniMax-H3-Image** with P-H3-Image's 5 GB text encoder, H3-Image LCM, 6 steps
3. **MiniMax-H3-Image** with H3's 32B text encoder, H3-Image LCM, 6 steps (the h3i preset)
4. **MiniMax-H3-Image** with H3's text encoder, Euler, 8 steps on the H3-Image 8-step schedule
5. **P-H3-Image edit** of picture 1: "change the sign and make it late evening" - the change is left out and the picture comes back with more contrast (see [below](#editing-with-p-h3-image-write-the-change-in-detail))
6. **MiniMax-H3-Image edit** of picture 3 with a second picture as reference: "dress her in the red hoodie from `<Picture 2>`" - only the hoodie changes

The sign text is right with every model and both text encoders. P-H3-Image's small text encoder in front of MiniMax-H3-Image (2) holds up well against H3's 32B one (3), which is good news for 12 and 16 GB cards. Euler on the H3-Image 8-step schedule (4) followed the long description a little more closely in these runs; Euler on Simple leaves grain.

<details>
<summary>Description</summary>

```
A photograph of a small corner bakery in Lisbon in the early morning. A baker in her fifties, with flour dusting her forearms and a navy linen apron, stands behind a glass counter filled with pasteis de nata, golden croissants and round country loaves, smiling at the camera. Behind her, blue and white azulejo tiles cover the wall from floor to ceiling, and a black chalkboard sign above the shelves reads "FRESH BREAD SINCE 1952" in white hand-lettered chalk. Warm low sunlight comes through the front window on the left, catching flour dust floating in the air and glinting on the glass of the counter. Shot on a 35 mm lens at eye level, natural colors, fine detail on the glazed tiles, the flaky pastry crust and the lines of her face.
```

</details>

---

## 8 megapixels: surfer and beach

MiniMax-H3-Image is made for large pictures: MiniMax gives a range of about 4 to 20 megapixels. These are **3872x2176** (8.4 MP), Euler, 8 steps, H3-Image 8-step, H3's text encoder, about **30 seconds** each.

> [!TIP]
> Forge's Width and Height sliders usually stop at 2048. [Resolution Plus](https://github.com/eduardoabreu81/sd-resolution-plus-neo) raises them to 8192, with presets by megapixels (4, 8, 16 MP) and a ratio lock.

[![A surfer seen from behind his shoulder rides a wave toward a beach packed with a cheering crowd](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/surfer-8mp.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/surfer-8mp.jpg)

Seed 504: the wave, the spray and the jersey hold up close, and the "GO KAI!" banner is written right.

[![A packed city beach seen straight down from a drone](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/beach-drone-8mp.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/beach-drone-8mp.jpg)

Seed 123: umbrellas, towels, the sandcastle and every shadow from forty meters up.

Its limits at this size: faces in a crowd far from the camera are only a few pixels each, and small text far away (a scoreboard) does not come out readable.

<details>
<summary>Descriptions</summary>

Surfer:

```
A highly detailed action photograph taken from just behind and slightly above a surfer's right shoulder as he rides along the face of a big glassy wave toward the beach in the final of a surf contest. In the foreground, the surfer crouches low on a white shortboard, wet dark hair, a red contest jersey with the number "7" on his back, his right hand trailing in the wall of water. To the left the green-blue wave rises taller than him and starts to curl over, sunlight shining through its thin lip, spray blowing off the top. Ahead, beyond the shallow whitewater, the beach is packed with hundreds of spectators on their feet cheering for him: arms raised, people on friends' shoulders, flags waving, phones held up, a long banner reading "GO KAI!" held by a group of kids. A contest scaffold with a big scoreboard showing "FINAL HEAT" stands on the sand next to a row of team tents. Late afternoon sun from behind the beach, backlit spray and drops of water frozen in the air. Shot on a 24 mm lens at a fast shutter, sharp detail on the water texture, the surfer's skin and jersey, and the crowd.
```

Beach:

```
A highly detailed top-down drone photograph of a packed city beach on a hot Sunday at midday, looking straight down from about forty meters. The frame is split diagonally: on one side the turquoise sea with rows of white breaking waves and dozens of swimmers, bodyboarders and a few surfers waiting on their boards; on the other side the pale sand covered with hundreds of people on colorful towels, under round umbrellas in red, yellow, blue and striped patterns seen from above. Kids dig a big sandcastle with a moat, a group plays volleyball around a net whose shadow falls across the sand, a vendor walks between the towels with a cooler on a strap, two dogs run along the wet sand at the waterline, and a lifeguard on a red quad bike is parked by a yellow flag. Each person casts a short shadow; you can see sunglasses, hats, books, coolers, flip-flops and footprints. Hard noon sun, saturated natural colors, crisp detail on every tiny figure, towel pattern and wave.
```

</details>

---

## Editing with P-H3-Image: write the change in detail

P-H3-Image edits came out with more contrast and saturation, and often without the change that was asked for. To see whether that was the extension or the model, the same edit ran in **PrunaAI's own ComfyUI workflow** (`p-h3-image_edit.json`), with the same files, picture, instruction and seed, at the same 4 MP:

[![The original, the Forge edit, the ComfyUI edit and the ComfyUI edit with the prompt upsampler](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/ph3-edit-forge-vs-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/ph3-edit-forge-vs-comfyui.jpg)

Top left the original; then Forge, ComfyUI, and ComfyUI with PrunaAI's 9B **prompt upsampler**, which turned the short request into a full edit brief ("late evening, dark blue sky outside, warm pendant lamp..."). All three edits are practically the same picture: the evening never happens, and the photo comes back with more contrast. The extension does what the official workflow does; this is how P-H3-Image treats this kind of edit.

What does work, on the same picture ("turn the scene into late evening", 1 MP, below):

[![Evening edits: P-H3-Image at 1 MP with Euler and Heun, at 4 MP, and MiniMax-H3-Image](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/evening-edit.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/evening-edit.jpg)

- **MiniMax-H3-Image** (bottom middle) makes the evening and keeps the baker, the counter and the tiles: for changes of light, time of day or season, it is the better editor
- **P-H3-Image at 1 MP** (top middle and right, Euler and Heun) makes the evening but redraws the whole bakery
- **P-H3-Image at 4 MP** (bottom left) keeps everything and leaves the change out
- A **"keep the picture exactly as it is"** edit changes almost nothing with either model (saturation within 1 to 8%), so there is no color shift in the edit path itself
- For P-H3-Image, describe the result you want in detail, as a full description of the edited picture, rather than a short instruction

---

## Editing with the same seed

[![A breakdancer and a solar car, each as generated, then edited with the same seed before and after 0.16.0](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/edit-same-seed.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/edit-same-seed.jpg)

*2048x2048. Top: MiniMax-H3-Image, "Change only the dancer's clothes: he now wears a bright red tracksuit...". Bottom: P-H3-Image, the team shirts and caps in green. Every edit uses the seed that made its picture.*

Up to 0.15.2, editing a picture with the **seed that generated it** gave harsh contrast, burned colours and gritty textures: the edit started from the very noise the picture was made of. Another seed was fine. From 0.16.0 an edit gets noise of its own, so any seed gives a clean result.

- **Old edits change:** the same picture, prompt, seed and settings give another take than in an older version.
- **Pictures and videos from text do not change:** they are the same, pixel for pixel.

---

## H3's video checkpoint as a still model

[![Frames of a first and last frame clip, the two inputs, a Still image edit and a Still image from text, all with H3's FL2VA checkpoint](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/h3-video-checkpoint.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/stills/h3-video-checkpoint.jpg)

With **Output: Still image**, H3's own FL2VA checkpoint renders a single frame (Res Multistep, 20 steps, Shift 12):

- **Edit** (middle row, right): "dress the baker in `<Picture 1>` in a red hoodie" - only the hoodie changes, at 1024x1024
- **From text** (bottom): the bakery description at 1280x704

The top row is a **first + last frame** clip (73 frames, 960x544) from the square morning picture to the square evening one, with **Resize mode: Resize and fill**. Both pictures go in whole, as 0.7.5 promised, and the clip moves from day to evening; but Forge's fill stretches the picture's edges into bands, and H3 keeps them for the whole clip. With pictures of another shape than the video, **Crop and resize** gives a cleaner clip.

---

## Speed and memory

On the RTX 6000 Ada, with the models already loaded:

| Model | Size | Recipe | Time | VRAM at peak |
| --- | --- | --- | ---: | ---: |
| MiniMax-H3-Image | 2048x2048 | H3-Image LCM, 6 steps | about 10 s | about 41 GB with H3's text encoder resident |
| MiniMax-H3-Image | 3872x2176 | Euler, 8 steps | about 30 s | about 22 GB |
| P-H3-Image | 2912x2912 | Euler, 8 steps | about 27 s | about 32 GB |
| P-H3-Image edit | 2048x2048 | Euler, 8 steps | about 40 s | about 33 GB |

Forge keeps the text encoder in VRAM next to the DiT while both fit, so a full card is normal on a large GPU; on smaller cards it moves them in and out. The first picture after a model switch also loads the files, which takes one to two minutes from a network disk.

Also checked: **Output scale** (Settings → MiniMax H3 → [H3] Output scale) at 1/2, the **ER SDE** and **DPM++ 2M SDE** samplers (no NaN), and P-H3-Image's VAE in front of MiniMax-H3-Image (marked experimental in the infotext).
