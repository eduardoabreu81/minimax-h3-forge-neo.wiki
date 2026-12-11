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

- [The same prompt with each model, and two edits](#the-same-prompt-with-each-model-and-two-edits)
- [8 megapixels: surfer and beach](#8-megapixels-surfer-and-beach)
- [Editing with P-H3-Image: write the change in detail](#editing-with-p-h3-image-write-the-change-in-detail)
- [H3's video checkpoint as a still model](#h3s-video-checkpoint-as-a-still-model)
- [Speed and memory](#speed-and-memory)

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
