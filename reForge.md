# reForge

The extension also runs on **[reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)** (Panchovix, Gradio 6). reForge makes MiniMax H3 videos and MiniMax-H3-Image pictures itself, on ComfyUI's code; the extension adds what its own H3 lacks and changes no reForge file.

## What each part does

| | reForge alone | With the extension |
| :--- | :--- | :--- |
| Video with sound from text | yes | yes |
| First and last frame | yes, in the Video tab | the same fields |
| Reference pictures, videos and sounds (Ref2VA) | yes, in the Video tab | the same fields |
| MiniMax-H3-Image from text | yes | adds the H3-Image LCM sampler, the H3-Image schedules and the 4 MP canvas for smaller pictures |
| Editing pictures with MiniMax-H3-Image or a video checkpoint | no | yes, through **Reference images** |
| P-H3-Image, from text and for edits | no | yes |
| pDMD, Regenerate 2K Detail, Blank reference, Snapback, Steppe decoding | no | yes |
| Motion control (Fun ControlNet) | follows one picture | follows a whole video, with a second control and inpainting |
| Guide: a voice or a video anchored at a frame | no | yes |
| Original sound of a source in the MP4, and the Audio shift | no | yes |
| Wan2GP's checkpoints, int8 text encoder and VAEs | no | yes |

**Only on Forge Neo:** the [smaller text encoders](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Smaller-Text-Encoders) with Plato's Key, [Sparse Attention](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#sparse-attention-integrated), the UI presets, and the panel's mode line, Last frame field, instruction line and progress inside each step.

## Setting it up

1. **Extensions → Install from URL**: `https://github.com/eduardoabreu81/minimax-h3-forge-neo`, then restart.
2. Put the files in the folders listed in [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models). The Fun ControlNet goes in `models/ControlNet`, the LoRAs in `models/Lora`.
3. Pick the checkpoint, the **SD VAE** and the **Text Encoder** at the top of the page. For a video, reForge finds the audio VAE in `models/VAE` by itself.
4. Click **Family defaults** for the model's steps and CFG.

| Model | Sampler | Schedule type | Steps | CFG |
| --- | --- | --- | ---: | ---: |
| H3 video | RES Multistep | Simple | 20 | 1 |
| MiniMax-H3-Image | H3-Image LCM | Simple | 6 | 1 |
| P-H3-Image | Euler | Simple | 8 | 1 |
| Either image model with the pDMD LoRA | Euler | Simple | 4 | 1 |

The **MiniMax H3** panel shows when an H3 checkpoint is selected: with the Blank reference for MiniMax-H3-Image in txt2img, and with the Audio shift, the Soundtrack, the Guide and the Control for a video, in txt2img (with **Frames** above 1) and in the **Video** tab. The other options are under **Settings → MiniMax H3**, including the two Steppe files and Snapback, which reForge has no other place for.

## Editing pictures

Put the pictures in reForge's **Reference images** field in txt2img, in order, and write the instruction as the prompt, with `<Picture 1>`, `<Picture 2>` for each one. The edit is made at **Width** and **Height**: set them to the proportions of the picture. Any seed works, also the one that made the picture ([why that matters](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Still-Images#editing-with-the-same-seed)).

## Clips made on reForge

All three on one A40 (48 GB): `minimax_h3_fl2va_pruned_w4a8_mixed`, the INT8 text encoder, 1152×768, 124 frames (5.17 s), RES Multistep, Simple, 20 steps, Shift 12, CFG 1. Click a preview for the MP4 with sound.

### Order up, in Japanese

[![A young cook tosses noodles over a flame in a food truck and shouts an order](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-cook.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-cook.mp4)

From text, seed 2102, 460 s.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot from outside the serving window of a small food truck at night, strings of warm bulbs overhead and steam in the air. A Japanese man in his early twenties with a white headband, a black t-shirt and a blue apron tosses noodles and green onions on a smoking iron griddle with two steel spatulas, a tall flame flaring up behind his hands. He scoops the noodles into a paper box, looks up at the people waiting and shouts in a bright, youthful, energetic voice (S1): <d>[Japanese] 三番、いくよ！</d> Then he slides the box across the counter with a grin. The camera pushes in with small amplitude at slow speed. No subtitles, no text overlays.

overall_soundscape: His voice close and clear, the noodles sizzling on the griddle, the scrape and clink of the steel spatulas and a low hum of people outside.

non_diegetic_music: N/A
```

</details>

### The same line, in space

[![A young pilot in a spaceship cockpit says the same line](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-pilot-guide.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-pilot-guide.mp4)

Seed 2103, 470 s. The clip above is the **Guide audio** at frame 0 and the **Soundtrack** is **Guide**: the pilot's lips follow the cook's voice, and the MP4 keeps his sound. That includes everything else in it: listen closely and the noodles still sizzle in the cockpit. A clean recording of the voice avoids that.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, science fiction, a medium close-up inside the tight cockpit of a small spaceship flying fast through a field of asteroids. A woman in her early twenties with short dark hair, a scar on one eyebrow and an orange flight suit grips the control stick with both hands, her shoulders pushed into the seat as the ship banks, red and blue instrument lights sliding over her face and rocks rushing past the canopy. She looks straight ahead and shouts in a bright, youthful, energetic voice (S1): <d>[Japanese] 三番、いくよ！</d> Then she slams a lever forward and stars streak past the glass. The camera stays fixed on the dashboard in front of her. No subtitles, no text overlays.

overall_soundscape: Her voice close and clear over the hiss and rattle of the cockpit.

non_diegetic_music: N/A
```

</details>

### Three shots

[![Two fencers salute, clash and one lifts her mask smiling](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-fencing.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/reforge-fencing.mp4)

Seed 2301, 461 s. Each shot's time is in the prompt, and the cuts came within two frames of it. The [same prompt on Forge Neo](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#three-shots-in-one-clip) makes the same three shots.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot of two fencers in white uniforms facing each other on a lit strip in a dark sports hall; on the left a tall woman in her twenties with a red glove (S1), on the right a man in his twenties with a blue glove (S2). They salute and lower their masks. [Shot 2] At 00:01.500, the camera cuts to a low medium shot from the side as the woman lunges forward, the blades clash twice and the man steps back. The camera trucks left with medium amplitude at fast speed. [Shot 3] At 00:03.500, the camera cuts to a close-up of the woman as a green light flashes on her; she lifts her mask, her face sweaty and smiling, and says, out of breath: <d>[English] That one was mine!</d> No subtitles, no text overlays.

overall_soundscape: Shoes squeaking on the strip, two sharp clashes of steel, a loud electronic buzz on the hit and the cheer of a small crowd.

non_diegetic_music: N/A
```

</details>
