# Speed comparisons

The same prompt and seed with different speed settings, to see what each one costs in picture and sound. **Each MP4 plays the variants one after another, each with its own sound**, with the setting and the sampling time in the corner. The settings themselves are explained in [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options); a quick rating of each is in the [Overview](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Overview).

- [Attention, turbo and samplers (three scenes)](#attention-turbo-and-samplers)
- [Turbo LoRA from a picture](#turbo-lora-from-a-picture)
- [Sparse Attention on a long clip](#sparse-attention-on-a-long-clip)

## Attention, turbo and samplers

One NVIDIA A40 with about 50 GB of RAM, Forge Neo `d70373e` with comfy-kitchen 0.2.37, the W4A8 checkpoint and the INT4 text encoder, Simple schedule (Beta for ER SDE), CFG 1, Shift 12 at 20 steps and Shift 6 with the Comfy-Org turbo LoRA. Times are sampling only, without loading and decoding.

The **ck attention** rows use Forge Neo's `--use-ck-attention` (Comfy Kitchen's INT8 attention), which H3 uses since 0.6.0: 3-10% faster, with the same picture.

**ER SDE + Beta** with the turbo LoRA takes one more step and the same time per step, so it is 12-17% slower than the 8-step Res Multistep turbo.

### Anime: a perfect test score

[![Anime: a perfect test score](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-anime.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-anime.mp4)

576×768, 141 frames, seed 701.

| Setup | Sampling |
| --- | ---: |
| SDPA, 20 steps | 169 s |
| ck attention, 20 steps | 155 s (-8%) |
| Turbo LoRA, Res Multistep, 8 steps | 60 s |
| Turbo LoRA, ER SDE + Beta, 9 steps | 70 s |

All four are good. Only the ER SDE + Beta turbo clip brings the shocked girl's eyes back to normal when she takes the test paper, which made it the best of the four here. Japanese speech in all of them.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] 2D-animated, anime style, a medium shot frames two high school girls in navy sailor uniforms by the window of a sunny classroom after school. The girl with a short black bob and a calm, deadpan voice (S2) holds up a test paper marked with a big red 100 and says: <d>[Japanese] 満点取っちゃった。</d> The girl with long pink twin tails and a high, bright voice (S1) freezes; her eyes go huge and round, her jaw drops wide open and she lets out a long, held cry of surprise, holding the note: <d>[Japanese] えええええええーーーっ？！</d> The camera pushes in with large amplitude at fast speed on her shocked face as comic sweat drops fly off her head, then she snatches the paper with both hands and shouts: <d>[Japanese] うそでしょ？！マジで？！</d>\n\noverall_soundscape: Cicadas buzz outside the open window over quiet after-school classroom ambience. A chair scrapes when the girl jumps and the test paper rustles as she grabs it.\n\nnon_diegetic_music: A short comedic brass sting hits on the shout, followed by a light, bouncy xylophone pattern at a fast tempo.
```

</details>

### Claymation: a robot waters a flower

[![Claymation: a robot waters a flower](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-claybot.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-claybot.mp4)

640×384, 124 frames, seed 702.

| Setup | Sampling |
| --- | ---: |
| SDPA, 20 steps | 65 s |
| ck attention, 20 steps | 63 s (-3%) |
| Turbo LoRA, Res Multistep, 8 steps | 23 s |
| Turbo LoRA, ER SDE + Beta, 9 steps | 27 s |

All four are good. Both turbo clips have the music from the first second (the 20-step ones bring it in at the hop); the ER SDE one has a weaker picture.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Claymation, stop-motion, a static shot frames a small round clay robot with a dented tin-colored body and one big glowing eye on a windowsill, beside a clay flower pot with a tiny wilted sprout. The robot lifts a miniature watering can and pours a thin stream of water onto the soil; the sprout straightens, grows two leaves and opens a bright orange flower. The robot tilts its head, its eye blinks twice, and it does a small happy hop that makes the watering can rattle. Visible fingerprints on the clay and slightly choppy stop-motion movement.\n\noverall_soundscape: Small mechanical whirs and clicks follow each robot movement, water trickles onto the soil and the flower opens with a soft pop. A clock ticks quietly in the room.\n\nnon_diegetic_music: A light pizzicato string melody at a moderate tempo, joined by a glockenspiel when the flower opens.
```

</details>

### Wildlife: a fox dives into the snow

[![Wildlife: a fox dives into the snow](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-fox.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/speed-fox.mp4)

960×544, 124 frames, seed 703.

| Setup | Sampling |
| --- | ---: |
| SDPA, 20 steps | 178 s |
| ck attention, 20 steps | 160 s (-10%) |
| ck attention + Sparse Attention from 0.50 | 147 s (-17%) |
| Turbo LoRA, Res Multistep, 8 steps | 63 s |
| Turbo LoRA, ER SDE + Beta, 9 steps | 72 s |

The three 20-step clips have a clean picture but no zoom on the dive. Only the two turbo clips zoom in (timidly), with a softer, slightly pixelated picture.

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wildlife-documentary telephoto shot frames a red fox standing still in a vast snowy meadow at dawn, its ears turning toward a sound under the snow. The camera holds a static shot as the fox crouches and leaps high into the air. As it dives headfirst into the deep snow, the camera zooms in quickly on the spot where it lands, the fox's body vanishing up to the hind legs, then the fox pulls back out shaking powdery snow from its fur. Low golden sunlight, breath steaming in the cold air, fine snow crystals glittering.\n\noverall_soundscape: A gentle wind hisses over the snow and distant crows call. The fox's paws crunch softly, followed by a muffled thump and a spray of powder snow as it lands.\n\nnon_diegetic_music: N/A
```

</details>

## Turbo LoRA from a picture

The bicycle and train pictures again, with the Comfy-Org turbo LoRA at 8 steps and Shift 6, about half the time of the 20-step clips in [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#starting-from-a-picture).

| Bicycle, turbo | Night train, turbo |
| --- | --- |
| [![Bicycle, turbo LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame-turbo.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame-turbo.mp4) | [![Night train, turbo LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame-turbo.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame-turbo.mp4) |
| 768×1152, 73 frames, 8 steps, Shift 6, seed 7: **170.7 s** | 1152×768, 73 frames, 8 steps, Shift 6, seed 7: **155.7 s** |

Both use Res Multistep and add `<lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>` to the same prompts.

## Sparse Attention on a long clip

[![The motorcycle clip with Sparse Attention](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-sparse-attention.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-sparse-attention.mp4)

The motorcycle clip with Forge's **Sparse Attention Integrated** turned on: **293.7 s** instead of 380.6 s, with a similar picture and sound. This was Forge's own sparse attention (version 0.3.0); since 0.4.0 the extension runs H3's version, which took 276.7 s on the same clip. Same prompt, size and seed as the [motorcycle clip](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#motorcycle-through-a-synthwave-city).
