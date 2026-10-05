# Settings and controls

H3 uses Forge Neo's normal controls. This page explains what each one does for a video, what the **MiniMax H3** panel adds, and how to write prompts that H3 follows.

## The h3 preset

Pick **h3** in the **UI** preset selector at the top of Forge. It sets the starting point of the reference workflows:

| Setting | Value |
| --- | --- |
| Sampler | Res Multistep |
| Schedule type | Simple |
| Steps | 20 |
| CFG | 1 |
| Shift | 12 |

Every Forge sampler and schedule works with H3; these are just the tested defaults. Euler at 12 steps also gives good results (see the [motorcycle clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#motorcycle-through-a-synthwave-city)). When you select an H3 checkpoint without the preset, the extension still switches the sampler to Res Multistep, the schedule to Simple and CFG to 1 once; you can change them afterwards.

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

## Shift

With the h3 preset, Forge's **Shift** slider sets H3's video flow shift.

| Use | Shift |
| --- | ---: |
| Regular generation (20 steps) | 12 |
| Turbo LoRA at 8 steps, from 544p up | 6 |
| FastH3 8-step checkpoint | 10 |

Outside the h3 preset the Shift slider belongs to the other preset (for example as Distilled CFG) and H3 keeps 12. The sound has its own shift, the **Audio shift** slider in the H3 panel (below).

## CFG and the negative prompt

H3 is used at **CFG 1**, where the negative prompt is ignored. CFG above 1 works: the prompt and the negative prompt are sampled separately, as ComfyUI does, which costs about 50% more time (72 s against 112 s on a short clip at CFG 3). Turbo LoRAs and FastH3 expect CFG 1.

## The MiniMax H3 panel

The panel shows up below the generation settings when an H3 checkpoint is selected.

| Control | What it does |
| --- | --- |
| **Output** (txt2img) | **Video** writes an MP4. **Still image** returns a single picture, the first frame of a short 5-frame generation, as a PNG. |
| **Include generated audio** | On: the MP4 has stereo sound. Off: the MP4 has no audio track. H3 always computes picture and sound together, so turning it off does not make generation faster. |
| **Audio shift** | The flow shift of the sound, 3 by default (as in ComfyUI). Other values give another take of the same sound: at 6 the same line was delivered with a different rhythm, with a pause after the first words, and a little louder. Neither is better; try both. Values other than 3 are saved in the infotext. |
| Status line | Tells you what is missing (for example a VAE) or what the current mode does. |
| **Components** | The checkpoint, text encoder and VAEs the extension recognized, with their quantization. |
| Keyframe note | A reminder of how [first and last frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) work. |

## Seeds and reproducibility

The seed works as usual: the same seed, prompt and settings give the same video on the same setup. The noise comes from Forge's RNG (the **Random number generator source** setting), so a seed does not give the same video as in ComfyUI. Keep the seed fixed while you compare settings.

## Live preview

Forge's live preview works with H3 and shows the **middle frame** of the clip while it is generated.

- **RGB** (Forge's default) shows a small, rough color preview at the latent size. It costs nothing.
- **TAESD** uses madebyollin's [taeh3](https://github.com/madebyollin/taehv) video preview decoder, downloaded automatically (22 MB) to `models/VAE-taesd` the first time. It shows the middle frame at full size and is already clear about halfway through the steps. If it cannot be used, the extension falls back to the RGB preview and says so in the console. Kijai's earlier taeh3 file still works if it is the one in that folder.

![TAESD against RGB live preview](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/live-preview.jpg)

Set it with **Live Preview Method** in Forge's settings, under the live preview options.

## Output files

- The MP4 is saved in the usual output folder for txt2img or img2img, named `h3-<seed>-<id>.mp4`.
- A `.json` file with the same name records the prompt, the negative prompt, the size, frames, sampler, schedule, steps, CFG, seed, whether sound and first/last frames were used, and the full infotext.
- The infotext is also written into the MP4's comment field, so the settings travel with the file.
- The video is H.264 with AAC stereo sound, written by FFmpeg.

## Not available with H3

The extension refuses these with a clear message instead of ignoring them:

- **Hires. fix**, **Restore faces**, **inpainting** (img2img masks), variation seed and seed resize
- Batch Count above 1 (Frames sets the length instead)
- Generation **scripts** (the Script dropdown must be None)
- The **Just resize (latent upscale)** resize mode in img2img
- First or last frame with **Still image** output

A two-stage "hires fix" for video (a quick low-resolution pass, then a latent upscale and a short refinement) is the next big feature on the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).

## Writing prompts for H3

H3 reads plain natural language through a large vision-language text encoder, and it was trained on long, detailed descriptions. Plain prose works, and every tip below applies to it.

**MiniMax's own format.** MiniMax publishes the layout H3 was trained with in its [prompt guide](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md): three fields - `integrated_multimodal_description` (picture, actions, camera and dialogue along the timeline), `overall_soundscape` (ambient and action sounds) and `non_diegetic_music` (background music, or `N/A`) - with each speaker given an ID and each spoken line in `<d>[Language] ...</d>`. The extension passes it to the model unchanged. The RTX 4090 tests used it, for example:

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames two Brazilian women in their thirties at a small table in a busy boteco in Rio de Janeiro at night [...] The woman with curly hair in a red and black Flamengo shirt, with a warm, lively voice (S1), leans forward laughing and says: <d>[Portuguese] Não acredito que você ainda torce pro Fluminense!</d> The camera pushes in with small amplitude at slow speed as the woman with straight black hair in a maroon, green and white Fluminense shirt, with a low, teasing voice (S2), raises her glass with a smirk and answers: <d>[Portuguese] Pelo menos o meu time sabe jogar bola.</d> Both burst out laughing and clink their glasses.

overall_soundscape: Crowd chatter and clinking glasses fill the bar while the football commentary from the TV plays underneath. The two women laugh loudly and their glasses clink together at the end.

non_diegetic_music: N/A
```

**Describe every person.** A detail given to one person may be copied to the others: when only the first woman's Flamengo shirt was described, both came out in Flamengo shirts. Give each one their own clothes and hair.

**Describe the sound.** H3 generates sound from the prompt. Name what we should hear: "the knife on the board, the pan sizzling and the extractor fan humming". Say whether there is music, and of what kind, or write "No music".

**Dialogue in quotes.** Write who speaks and the exact line: `turns to someone off camera and says with a smile: "This needs a little more salt."` Keep lines short; a 3-second clip holds one short sentence. Speech is where steps matter most: use 20 steps, or at least 12 with a turbo LoRA.

**Say what to avoid in the prompt itself.** At CFG 1 the negative prompt is not used. Ending with "No music, no subtitles." or "No dialogue, subtitles, text overlays or music." works well.

**Give background sounds a moment.** A sound mentioned in passing ("a train arriving in the background") may be left out. Give it a time and some weight - "At 3 seconds a subway train pulls into the station behind him with a loud, long screech of brakes" - and it is there. Background sounds also need steps: with a turbo LoRA at 8 steps the train was missing, at 20 steps it came.

**Describe music like a producer.** Genre, tempo, instruments and where it sits in the mix: "a K-pop trap beat at 160 BPM with a heavy, booming 808 bass and crisp hi-hats, mixed just below the voices".

**Order events in time.** H3 follows a sequence: "the machine bursts open, water and clothes gush out, then fish, then a dog swimming, and finally a seal". For longer clips, give timings ("0-3 seconds: ...", "At 00:04.500, ...") and leave time for the last event.

**Camera and style.** Describe the shot ("one continuous shot", "handheld", "close-up, soft studio light", "tracking shot") and the look ("cel shaded", "subtle film grain").

**Structured prompts.** Long, structured prompts with subject definitions, a summary, a shot list and a soundscape section work too; the [bus stop example](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#bus-stop-music-video-style) uses one with about thirty timed shots.

**With pictures,** describe the motion and the sound rather than the picture itself; the picture already shows what things look like.
