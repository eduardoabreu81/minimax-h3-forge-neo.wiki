# Smaller Text Encoders (Plato's Key)

H3 reads the prompt with a **32B text encoder** (about 25 GiB in INT8), the largest part of the model after the checkpoint. **Plato's Key** lets a much smaller **Qwen 3.5** (2B, 4B or 9B) or **Qwen 3.8 27B** stand in for it: a small key file, made for each size, turns what the small model reads into what H3 expects. It works with H3, MiniMax-H3-Image and P-H3-Image. **Experimental**, since 0.10.0.

The keys and the method come from [ComfyUI-H3-Text-Encoders](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) by alisson-anjos (keys at [Alissonerdx/TE-PK-Minimax-H3](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3)), based on [Plato's Key](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) by Hazy Research. The extension runs them on Forge Neo's own Qwen 3.5.

## Contents

- [The files](#the-files)
- [How to use it](#how-to-use-it)
- [Video: the same prompt and seed with each text encoder](#video-the-same-prompt-and-seed-with-each-text-encoder)
- [Still images](#still-images)
- [Memory and speed](#memory-and-speed)
- [On an 8 GB card](#on-an-8-gb-card)
- [How close it is to the 32B](#how-close-it-is-to-the-32b)
- [Limits](#limits)

---

## The files

Download a text encoder and **the key made for it**. Both go in `models/text_encoder`.

| Size | Text encoder (Comfy-Org) | Key (Alissonerdx) | VRAM to read a prompt |
| --- | --- | --- | ---: |
| **Qwen 3.5 2B** - the smallest | [qwen3.5_2b_bf16](https://huggingface.co/Comfy-Org/Qwen3.5/blob/main/text_encoders/qwen3.5_2b_bf16.safetensors) (4.5 GB) | [minimax_h3_32b_pk_lora_qwen3.5_2b](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/blob/main/qwen3.5/minimax_h3_32b_pk_lora_qwen3.5_2b.safetensors) (0.17 GB) | 4.8 GiB |
| **Qwen 3.5 4B** | [qwen3.5_4b_bf16](https://huggingface.co/Comfy-Org/Qwen3.5/blob/main/text_encoders/qwen3.5_4b_bf16.safetensors) (9.3 GB) | [minimax_h3_32b_pk_lora_qwen3.5_4b](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/blob/main/qwen3.5/minimax_h3_32b_pk_lora_qwen3.5_4b.safetensors) (0.24 GB) | 9.6 GiB |
| **Qwen 3.5 9B** | [qwen3.5_9b_int8_convrot](https://huggingface.co/Comfy-Org/Qwen3.5/blob/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) (9.7 GB) | [minimax_h3_32b_pk_lora_qwen3.5_9b](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/blob/main/qwen3.5/minimax_h3_32b_pk_lora_qwen3.5_9b.safetensors) (0.37 GB) | 8.1 GiB |
| **Qwen 3.8 27B** | [qwen3.8_27b_w4a8](https://huggingface.co/Comfy-Org/Qwen3.8-27B/blob/main/text_encoders/qwen3.8_27b_w4a8.safetensors) (17.3 GB) | [minimax_h3_32b_pk_lora_qwen3.8_27b](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/blob/main/qwen3.8/minimax_h3_32b_pk_lora_qwen3.8_27b.safetensors) (0.58 GB) | 15.9 GiB |
| H3's own 32B, for comparison | qwen3vl_32b_minimax_h3_int8_convrot (27.1 GB) | | 27.5 GiB |

The **`pk_lora`** keys are the ones to use: they carry a small LoRA for the text encoder and read the prompt token by token as H3 does, which keeps the spoken lines whole. The lighter **`pk_ridge`** keys load too. The 9B is in INT8, which is why it needs less VRAM than the 4B in bf16. The Gemma 4 and Inkling keys from the same repository need text encoders that Forge Neo cannot run, and the extension refuses them.

## How to use it

1. Update Forge Neo: it needs Forge Neo's Qwen 3.5, in the `neo` branch since **October 21, 2026**
2. Under **VAE / Text Encoder**, select the Qwen 3.5 file **and** its key **instead of** H3's `qwen3vl_32b` text encoder, with the usual VAEs:
   - **H3:** the Qwen 3.5, the key, the video VAE and the audio VAE
   - **MiniMax-H3-Image:** the Qwen 3.5, the key and its image VAE
   - **P-H3-Image:** the Qwen 3.5, the key and its VAE, in place of its own text encoder
3. Generate as usual. The console and the infotext mark the run as experimental

From 0.14.0, **P-H3-Image's own text encoder** (a Qwen3-VL 4B, no key needed) can also drive the H3 video checkpoints, as Wan2GP offers; see [P-H3-Image's text encoder for video](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Wan2GP-Files-and-Faster-Stills#p-h3-images-text-encoder-for-video).

If the key does not match the text encoder (another size, or a Gemma 4 key), the extension says so before anything loads. A Qwen 3.5 selected without a key is taken for the prompt expander it usually is, and the extension says that too.

---

## Video: the same prompt and seed with each text encoder

H3 FL2VA checkpoint in W4A8 (Kijai), the **h3** preset (Res Multistep, Simple, 20 steps, Shift 12), 1152x768 or 768x1152, 124 frames, ck attention and Sparse Attention from 0.50. NVIDIA A40, Forge Neo `308fa6f9`. Each grid shows the 32B and the three Qwen 3.5 sizes; the links under it open each MP4 with its sound, the Qwen 3.8 27B included.

### Potter's workshop, two people speaking English

[![Potter's workshop with each text encoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-pk9.mp4)

[32B (original)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-h3_32b.mp4) · [9B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-pk9.mp4) · [4B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-pk4.mp4) · [2B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-pk2.mp4) · [Qwen 3.8 27B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S1-pk27.mp4)

With the 9B both lines are spoken whole, close to the 32B's take.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a ceramics workshop in a colonial town in Minas Gerais in warm afternoon light coming through a wooden window. An old master potter with a white beard, a clay-stained grey apron and a calm, husky voice (S1) sits at a spinning wheel while a young apprentice with short braids, a yellow headscarf and a bright, nervous voice (S2) watches from a stool. The master's wet hands pull the clay up into a tall vase and he says: <d>[English] Slowly, girl. The clay can feel it when you're in a hurry.</d> The camera pushes in with small amplitude at slow speed on the turning vase as the apprentice leans closer, laughs and answers: <d>[English] Then it already knows I can't wait to try!</d> The master smiles, stops the wheel and slides it toward her.

overall_soundscape: The potter's wheel hums and the wet clay squelches under his fingers; a rooster crows far away and swallows chirp outside the window. The wheel winds down to silence at the end.

non_diegetic_music: N/A
```

</details>

### Rooftop run in Hong Kong, two shots, music

[![Rooftop run with each text encoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-pk9.mp4)

[32B (original)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-h3_32b.mp4) · [9B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-pk9.mp4) · [4B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-pk4.mp4) · [2B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-pk2.mp4) · [Qwen 3.8 27B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S2-pk27.mp4)

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot at dusk shows the flat rooftops of Hong Kong's Kowloon district under a purple sky full of neon signs. A young courier in a red windbreaker, black cargo pants and a grey backpack sprints across a rooftop, vaults over an air-conditioning unit and leaps the gap to the next building. The camera tracks him from the side with large amplitude at fast speed. [Shot 2] A low-angle medium shot: he lands in a roll on the gravel, gets up breathing hard, glances back at the gap and grins, then shouts into his earpiece with a sharp, cheerful voice (S1): <d>[English] Package is safe. Tell her I'm two minutes out!</d> He runs off toward a glowing stairwell door.

overall_soundscape: City traffic and distant horns rise from the streets below; his sneakers slap the concrete, the jump whooshes past, gravel crunches when he lands and he pants heavily.

non_diegetic_music: Fast electronic drum and bass with a pulsing synth bass line, building toward the jump.
```

</details>

### Flamenco lesson, two people speaking Spanish

[![Flamenco lesson with each text encoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-pk9.mp4)

[32B (original)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-h3_32b.mp4) · [9B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-pk9.mp4) · [4B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-pk4.mp4) · [2B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-pk2.mp4) · [Qwen 3.8 27B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-S3-pk27.mp4)

The guitar is missing at the very start of the 32B's clip too: that comes from the prompt and the seed, not from the text encoder.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium two-shot in a whitewashed courtyard in Seville at night, with potted geraniums, string lights and an old fountain. A flamenco guitar teacher in her sixties with silver hair in a bun, a black shawl and a deep, raspy voice (S1) sits facing a teenage student with curly brown hair, a blue T-shirt and a soft, hesitant voice (S2), both holding guitars. The teacher strums a fast rasgueado, stops and taps her chest: <d>[Spanish] No con los dedos, niño. Con el corazón, ¿me oyes?</d> The camera pans slowly to the student, who takes a breath, nods and says: <d>[Spanish] Vale, maestra. Otra vez.</d> He plays the pattern again, clumsy at first and then steady, and she claps the compás with a proud smile.

overall_soundscape: The fountain trickles softly; two acoustic guitars ring in the courtyard, nails strike the strings in the rasgueado and her palms clap sharply on the beat. Distant voices drift from the street.

non_diegetic_music: N/A
```

</details>

### First frame

[![First frame with the 32B and with the 9B and its key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-first-frame-pk9.mp4)

[32B (original)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-first-frame-h3_32b.mp4) · [9B + key](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-first-frame-pk9.mp4) · first frame: frame 0 of the potter's clip

![The first frame](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-first-frame-picture.jpg)

With a key, the text encoder reads the text only: the picture reaches the checkpoint through the VAE, as before, and the clip still starts from it.

<details>
<summary>Prompt</summary>

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, the apprentice with the yellow headscarf takes the master's place at the potter's wheel, presses her palms around the clay and starts the wheel. The clay wobbles, then rises into a short, uneven bowl while the old master leans over her shoulder and guides her wrists with his hands. She looks up delighted and says: <d>[English] Look, master, it's standing up!</d> The camera stays at a steady medium shot.

overall_soundscape: The wheel hums, the clay squelches and the old man chuckles quietly; swallows chirp outside.

non_diegetic_music: N/A
```

</details>

---

## Still images

The same four prompts and seed on each model. Click a sheet to open it at full size.

### MiniMax-H3-Image

[![MiniMax-H3-Image with the 32B, 9B, 4B and 2B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-stills-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-stills-h3-image.jpg)

H3-Image LCM, Simple, 6 steps, 2048x1152. From left to right: 32B, 9B + key, 4B + key, 2B + key. The map title and the whole chalkboard come out right with every text encoder; the 2B wrote one letter wrong ("PASSWARD"). The fisherman keeps nearly the same face with all four.

### P-H3-Image

[![P-H3-Image with its own text encoder, 9B, 4B and 2B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-stills-p-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-stills-p-h3-image.jpg)

Euler, 8 steps, 2048x1152. From left to right: P-H3-Image's own 4B text encoder, 9B + key, 4B + key, 2B + key. The keys stand in for its text encoder with pictures very close to its own, and wrote the chalkboard better: its own text encoder wrote "FREE WILY" and moved the price.

<details>
<summary>Prompt: lantern</summary>

```text
A paper lantern festival on a river in Chiang Mai at night, hundreds of glowing lanterns rising into a starry sky, a young couple in the foreground holding one between their hands, warm orange light on their faces, photorealistic, shallow depth of field.
```

</details>
<details>
<summary>Prompt: atlas</summary>

```text
A hand-drawn antique map of an imaginary archipelago on yellowed parchment, with a compass rose, sea serpents, tiny sailing ships and the title 'ISLES OF THE WIND' in ornate calligraphy at the top.
```

</details>
<details>
<summary>Prompt: fisherman</summary>

```text
Close-up portrait of an old Korean fisherman with deep wrinkles, a grey wool cap and a weathered yellow raincoat, sea spray on his face, looking straight into the camera on a grey morning at the harbour of Busan, natural light, photorealistic, 85 mm lens.
```

</details>
<details>
<summary>Prompt: signboard</summary>

```text
A wooden chalkboard sign outside a small coffee shop in Melbourne that reads 'TODAY: FLAT WHITE $4.50 - BANANA BREAD $5 - FREE WIFI, PASSWORD IS ASK US NICELY', handwritten in white chalk, a bicycle leaning on the wall behind it, morning sun.
```

</details>

---

## Memory and speed

| Text encoder | VRAM to read a prompt | GPU peak while making a clip |
| --- | ---: | ---: |
| H3's 32B (INT8) | 27.5 GiB | 43.7-45.0 GB |
| Qwen 3.8 27B (w4a8) + key | 15.9 GiB | 34-36 GB |
| Qwen 3.5 9B (INT8) + key | 8.1 GiB | 30.4-31.4 GB |
| Qwen 3.5 4B (bf16) + key | 9.6 GiB | 28.5-31.5 GB |
| Qwen 3.5 2B (bf16) + key | 4.8 GiB | 28.1-29.6 GB |

A clip takes the same time with any of them (5.4-6.1 minutes here): the text encoder only runs while the prompt is read. Reading a prompt takes from half a second (2B, 9B) to three seconds (27B) longer with a key, which does not show next to the sampling. Stills took 8-22 seconds on MiniMax-H3-Image and 13-18 seconds on P-H3-Image with every text encoder.

On a 48 GB card Forge keeps the text encoder on the card next to the checkpoint, so these peaks are higher than what a smaller card needs. On a smaller card Forge moves the text encoder off the card while the checkpoint runs: see the 8 GB card below.

## On an 8 GB card

MiniMax-H3-Image fits on an **8 GB card with 32 GB of system RAM** with a small text encoder and its key. Measured on an RTX 2070 (8 GB) with 32 GB of RAM: the W4A8 checkpoint ([minimax_h3_image_pruned_w4a8](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/blob/main/diffusion_models/minimax_h3_image_pruned_w4a8.safetensors), 12.5 GB), the image VAE, H3-Image LCM, Simple, 6 steps, 2048x1152, seed 20261205, the lantern prompt from [Still images](#still-images).

| Text encoder + key | File | Time per image | VRAM peak (of 8 GB) | System RAM peak (of 32 GB) |
| --- | ---: | ---: | ---: | ---: |
| Qwen 3.5 2B (bf16) + key | 4.5 GB | 99 s | 6.7 GiB | 22.3 GiB |
| Qwen 3.5 4B (INT8) + key | 4.7 GB | 94 s | 6.7 GiB | 22.7 GiB |
| Qwen 3.5 9B ([w4a8](https://huggingface.co/Comfy-Org/Qwen3.5/blob/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors)) + key | 7.3 GB | 105 s | 7.3 GiB | 24.6 GiB |

[![MiniMax-H3-Image on an 8 GB card with the 2B, 4B and 9B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-h3-image.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-h3-image.jpg)

- About a minute and a half per 2048x1152 image with any of the three; the text encoder size barely changes the time.
- The VRAM peaks include about 1.1 GiB the desktop was already using.
- The 9B in w4a8 (`qwen3.5_9b_w4a8_gptq`, from Comfy-Org's MiniMax-H3-Image files) works with the same key as the 9B in INT8, and it is the smallest 9B file. The 4B in INT8 is a copy made outside Comfy-Org; the 4B in bf16 from the table above should behave the same, with more system RAM.
- In this test the 4B mixed up the two people (the woman is missing); the 2B and the 9B followed the prompt. One seed, so take it as one sample, not a ranking.

### 4 megapixels

The same card and settings at **2688x1536** (4.1 megapixels), four new prompts, 2B and 9B (w4a8) side by side:

| Text encoder + key | Time per image | VRAM peak (of 8 GB) | System RAM peak (of 32 GB) |
| --- | ---: | ---: | ---: |
| Qwen 3.5 2B (bf16) + key | 138-159 s | 5.9-6.5 GiB | 24.8-25.4 GiB |
| Qwen 3.5 9B (w4a8) + key | 142-170 s | 7.4-7.7 GiB | 26.0-27.1 GiB |

About 2 minutes 20 seconds per image, against about 1 minute 40 at 2048x1152: almost twice the pixels for about 40% more time. The first image after switching text encoders takes 15-25 seconds longer, since it loads the model.

#### Anime: Hatsune Miku on a rooftop stage

[![Anime: Hatsune Miku on a rooftop stage, 2B and 9B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-miku.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-miku.jpg)

Both get the character, the outfit and the screen text "MIKU LIVE 2026" right.

<details>
<summary>Prompt</summary>

```text
Anime key visual, clean cel shading with soft gradients, Hatsune Miku singing on an open-air rooftop stage in Shibuya at blue hour. Her very long turquoise twin tails swing out to the left in a wide arc, held by black and pink hair ties; she wears her grey sleeveless top with a turquoise tie, black detached sleeves with turquoise trim, a black pleated skirt and thigh-high black boots, and a slim headset microphone. Her right arm points to the sky, her eyes are closed, mouth open on a high note. Behind her a huge LED wall shows a turquoise waveform and the words "MIKU LIVE 2026" in bold white letters. Thousands of turquoise glow sticks fill the crowd below the stage, the neon skyline of Tokyo glows under a violet and orange sky, and confetti catches the stage lights. Dynamic low angle, sharp line art, vibrant saturated colors, detailed background, official illustration quality.
```

</details>

#### Photo realism: a woodblock printmaker in Kyoto

[![Photo realism: a woodblock printmaker in Kyoto, 2B and 9B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-printmaker.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-printmaker.jpg)

Skin, glasses, wood shavings and window light hold up with both; the 9B also puts ink on the block, as the prompt asks.

<details>
<summary>Prompt</summary>

```text
A close-up documentary photograph of an elderly Japanese woodblock printmaker in his small Kyoto workshop. He is in his late seventies, with a short white beard, deep wrinkles around his eyes, a faded indigo samue jacket and round steel-rimmed glasses pushed down his nose. He leans over a cherry wood block, carving a wave with a small V-gouge; curled wood shavings gather around his ink-stained fingertips. Soft north light from a paper shoji window falls from the left and shows every pore and grey hair; the background falls into warm shadow with rows of chisels on the wall and a stack of washi paper. Shot on a 90mm lens at f/2.8, shallow depth of field, natural colors, fine film grain, true to life skin texture.
```

</details>

#### Landscape: the Lofoten Islands in winter

[![Landscape: the Lofoten Islands in winter, 2B and 9B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-lofoten.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-lofoten.jpg)

Red cabins, pink peaks, the boat and its wake, the fading aurora: all there with both. The 2B lines up too many cabins.

<details>
<summary>Prompt</summary>

```text
A wide landscape photograph of the Lofoten Islands in Norway on a clear winter morning. In the foreground, a row of red wooden fishing cabins on stilts stands at the edge of a calm turquoise bay, with snow on their roofs and wooden racks of drying cod beside them. Jagged snow-covered granite peaks rise straight out of the sea in the middle distance, their tops lit pink and gold by the low sun while the valleys stay in cold blue shadow. Thin mist drifts over the water, a small white fishing boat leaves a long wake, and the last green trace of an aurora fades in the pale sky above. Mirror-like reflections, crisp air, sharp from front to back, shot on a 16mm wide angle lens, natural colors, high dynamic range.
```

</details>

#### Fine detail: a pocket watch movement

[![Fine detail: a pocket watch movement, 2B and 9B](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-watch.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/pk/pk-8gb-4mp-watch.jpg)

The 9B engraves "Geneve 1897" on the bridge; the 2B draws an unreadable flourish there. Jewels, blued screws and tweezers come out with both.

<details>
<summary>Prompt</summary>

```text
A macro photograph of a watchmaker's bench, looking down at an open mechanical pocket watch movement. Polished steel wheels with fine teeth, deep red ruby jewels set in gold chatons, blued steel screws and a balance wheel frozen mid-swing. The bridge is engraved in a delicate script with the words "Geneve 1897" and a pattern of Geneva stripes. A pair of brass tweezers holds a tiny screw just above the movement, and a black loupe lies on the green leather bench mat beside a small brass oiler and a few loose gears. Cool daylight from a window on the right, crisp focus on the engraving, soft falloff toward the edges, every scratch and reflection visible, 100mm macro lens, studio product photography.
```

</details>

## How close it is to the 32B

Over 56 prompts in eight languages, compared with the 32B INT8 position by position: the 9B and the 27B keys come to a cosine similarity of 0.89 on average, the 4B 0.88, the 2B 0.87; the prompt as a whole, 0.95-0.96. The key's author reports about 0.97-0.98 against the 32B in bf16, which did not fit in the test pod's 43 GB of system RAM; the difference is not settled yet. In the clips and stills above it does not show.

The 32B puts a near-constant value on the first position of every prompt, which the keys leave out; without it the first words of a clip can come out clipped. The extension restores it with the 32B's own value, measured on these 56 prompts (it matches the one in alisson-anjos's nodes at a cosine of 0.99998).

## Limits

- **Text only.** The keys' vision part (`pk_lora_vision`) is not used: pictures and reference videos reach H3 through the VAE only, and the text encoder does not see them. First frame works (above); Ref2VA with a key was not tested yet
- Tested on a 48 GB card and, for MiniMax-H3-Image, on an 8 GB card; H3 video on 12-24 GB cards with a key is next
- Qwen 3.5 0.8B needs a model folder in the transformers layout and was not tested
