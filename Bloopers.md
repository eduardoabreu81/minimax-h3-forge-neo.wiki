# Bloopers

Not every clip comes out right. These went wrong while we tested the extension, and each one taught us something. They are here so you can recognize the problem and avoid it.

Click a preview to download the **MP4 with sound**. The previews are silent GIFs at a lower frame rate. Every clip was made inside Forge Neo on an NVIDIA A40 (48 GB) and is the MP4 exactly as Forge saved it; the previews of 0.7.0 put the source next to the result. Every other clip, good or bad, is in [All Generations](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/All-Generations).

## Contents

- [The tent that changed shape](#the-tent-that-changed-shape)
- [The vase that appeared out of nowhere](#the-vase-that-appeared-out-of-nowhere)
- [Too short to reach the last frame](#too-short-to-reach-the-last-frame)
- [The dog that drifted in the turn](#the-dog-that-drifted-in-the-turn)
- [The INT4 ConvRot checkpoint](#the-int4-convrot-checkpoint)
- [Reference pictures with 4 turbo steps](#reference-pictures-with-4-turbo-steps)
- [The leg that never went up](#the-leg-that-never-went-up)
- [The side profile that was not there](#the-side-profile-that-was-not-there)
- [Fifteen seconds with a pose](#fifteen-seconds-with-a-pose)
- [The short caption](#the-short-caption)
- [The court in negative](#the-court-in-negative)
- [Fifteen seconds of swap](#fifteen-seconds-of-swap)
- [Spectrum with a bigger Cache Window](#spectrum-with-a-bigger-cache-window)

---

## The tent that changed shape

| First frame | Last frame | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-tent-first.jpg" alt="A tent by a lake before dawn" width="200"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-tent-last.jpg" alt="The same place at sunrise, a man stretching" width="200"> | [![The tent changes shape at the start](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-tent.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-tent.mp4) |

**What went wrong:** right at the start the tent transforms into a different tent.

**Why:** the last picture was made from the first one with img2img, and img2img redraws everything, the tent included. The two pictures had two different tents, and H3 has to land on both, so it morphs one into the other.

**How to avoid it:** for first and last frame, keep everything that should not change **identical** in both pictures. Make the last picture with an image editing model that changes only what you ask (the light, the person) and leaves the rest alone.

| Model | Size | Frames | Steps | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 960×544 | 124 | 20 | 815 | 321.6 s |

<details>
<summary>Prompt</summary>

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot 1) aligns with the 5.17-second mark of the target video.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, a static wide shot frames a small orange tent on the grassy shore of a still mountain lake at blue hour before dawn, snowy peaks mirrored in the water and a faint mist over the lake. Dawn breaks quickly, like a time-lapse: the sky warms from deep blue to gold and the first sunlight touches the peaks and slides down toward the lake. The tent door unzips, a young man in a red fleece crawls out, stands up beside the tent and stretches both arms up toward the sun, and (S1) says in a bright, sleepy voice: <d>[Polish] Dzień dobry, góry!</d> The shot ends at sunrise with golden light on the peaks and their reflection, and the man stretching beside the open tent.

overall_soundscape: Birds start to sing one after another, water laps softly on the shore, the tent zip rasps open and he lets out a long yawn.

non_diegetic_music: N/A
```

</details>

---

## The vase that appeared out of nowhere

| Last frame | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-glass-last.jpg" alt="A glassblower holding a finished amber vase" width="300"> | [![The vase pops into her hand](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-glass.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-glass.mp4) |

**What went wrong:** the prompt grows the vase on the end of the blowpipe, but the finished vase simply appears in her other hand.

**Why:** the last-frame picture shows the vase already in her hand, not on the pipe. H3 always lands on the last picture, so whatever the prompt does not lead to is forced in at the end.

**How to avoid it:** make the last picture the **natural end of the action** you describe, and check it for anything you did not ask for (an extra person, an object in the wrong place): everything in a keyframe is kept.

| Model | Size | Frames | Steps | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 960×544 | 124 | 20 | 811 | 258.3 s |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a glassblower in a dim workshop in front of a roaring furnace: a woman in her forties with short gray hair, a brown leather apron and heat-resistant gloves turns a glowing blob of molten glass on the end of a long steel blowpipe. She blows gently into the pipe and the blob swells; she rolls it on a steel table and shapes its neck with wooden jacks, and the camera pushes in with small amplitude at slow speed as the glass grows into a tall, narrow amber vase. At the end she lifts the finished vase, still glowing orange, up in front of the open furnace mouth, looks at it with satisfaction and (S1) says in a warm, low voice: <d>[Spanish] Ya está, perfecta.</d> The shot ends on the glowing vase held up in front of the furnace, her face lit orange beside it.

overall_soundscape: The deep roar of the furnace, the hiss of hot glass touching the wet wooden jacks, the clink of the steel pipe on the table rails and her steady breath into the pipe.

non_diegetic_music: N/A
```

</details>

---

## Too short to reach the last frame

| Last frame | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-workshop.jpg" alt="A watchmaker's workshop" width="300"> | [![A sub-second clip that never reaches the picture](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-22-frames.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-22-frames.mp4) |

**What went wrong:** a quick 22-frame test (less than a second) with the workshop as the last frame. The clip ends somewhere else.

**Why:** H3 was trained on clips of about 5 to 15 seconds. In under a second there is no room to arrive at the picture.

**How to avoid it:** give the clip time. Every clip with pictures that worked had 73 frames (3 seconds) or more, and at 124 frames (5 seconds) the last frame was always reached.

| Model | Size | Frames | Steps | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 640×384 | 22 | 20 | 720 | 49.8 s |

<details>
<summary>Prompt</summary>

```text
A slow push-in through a cozy watchmaker's workshop, clocks ticking.
```

</details>

---

## The dog that drifted in the turn

[![The dog drifts sideways in the turn](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dog.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dog.mp4)

**What went wrong:** the golden retriever runs off along the surf fine, but the wide turn does not come out right: the dog drifts through it instead of running a clean arc back to the camera.

**Why:** a fast turn while the camera tracks is a lot of motion to resolve at once. The same prompt with Sparse Attention from 30% drifted the same way, so it is not the attention.

**How to avoid it:** we have not found a sure fix. Try other seeds, give the turn more time (a longer clip or a slower, simpler move), or keep the camera static so only the dog moves.

| Model | Size | Frames | Steps | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| INT8 | 1024×576 | 124 | 20 | 7 | 303.3 s |

<details>
<summary>Prompt</summary>

```text
A golden retriever runs along the edge of the surf on a wide beach at sunset, splashing through shallow water, then turns around in a wide arc and races back toward the camera with its ears flapping. Low tracking shot. Sound of the waves, paws splashing, panting and one happy bark. No music, no subtitles.
```

</details>

---

## The INT4 ConvRot checkpoint

**Laundromat:**

[![INT8 and INT4 ConvRot side by side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-laundromat.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-laundromat.mp4)

**Bird:**

[![INT8 and INT4 ConvRot side by side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-bird.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-bird.mp4)

The previews show the INT8 checkpoint on the left and the INT4 ConvRot checkpoint on the right; the MP4 links are the INT4 clips. The INT8 MP4s, same prompt and seed: [laundromat](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int8-laundromat.mp4), [bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int8-bird.mp4).

**What went wrong:** with the INT4 ConvRot checkpoint (Merserk, also Civitai model 2830162) three machines gush at once, the water looks like glass, and the clothes, fish and dog never come out: only a dark animal shows up near the end. In the bird test there is no bird at all, only leaves against the sky.

**Why:** at 4 bits for every layer the model loses too much. It is about 25% faster per step, but the quality breaks down.

**How to avoid it:** for a small checkpoint use **W4A8** (Kijai) or **GGUF Q4_K** (unsloth), which keep the quality; see [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#checkpoints). The INT4 *text encoder* from the same author is good: it is the one used on 16 GB cards.

| Model | Size | Frames | Steps | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: |
| Laundromat, INT8 | 640×384 | 141 | 20 | 2026 | 119.4 s |
| Laundromat, INT4 ConvRot | 640×384 | 141 | 20 | 2026 | 85.6 s |
| Bird, INT8 | 640×384 | 73 | 20 | 123 | 129.2 s |
| Bird, INT4 ConvRot | 640×384 | 73 | 20 | 123 | 77.5 s |

All four with the INT8 text encoder.

<details>
<summary>Laundromat prompt</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.

One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays.
```

</details>

<details>
<summary>Bird prompt</summary>

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

</details>

---

## Reference pictures with 4 turbo steps

[![The watchmaker clip with the ref2v turbo LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-ref2va-turbo4.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-ref2va-turbo4.mp4)

**What went wrong:** the picture holds up, but **listen to it**: the voice and the ticking clocks sound poor next to the [20-step clip](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-three-pictures.mp4) with the same prompt and pictures.

**Why:** the ref2v turbo LoRA runs in 4 steps, and 4 steps are too few for the sound. Sampling took 36 s against 238 s, but the audio pays for it.

**How to avoid it:** use the turbo LoRA with reference pictures only for quick drafts, and render the final clip at 20 steps. The three pictures and the full prompt are in [Reference Pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures#three-pictures-a-person-a-place-and-an-object).

| Model | Size | Frames | Steps | Shift | Seed | Time |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Ref2VA W4A8 + INT4 text encoder + ref2v turbo LoRA | 960×544 | 124 | 4 | 12 | 713 | 143.2 s |

---

## The leg that never went up

[![Source, pose map and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-leg-lift.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-leg-lift.mp4)

**What went wrong:** near the end of the dance the dancer kicks one leg high behind her. The new character follows the rest of the dance, but never lifts that leg, and some arm moves differ.

**Why:** two things together. The pose map (middle) loses the leg when it goes behind the body, so the control has nothing to follow there. And the prompt described a generic routine ("arm swings, shoulder pops, quick turns"), which competed with the pose map; where the map was weak, the text won.

**How to avoid it:** describe the person and the place, not the moves; add **depth** as the second control so a hidden limb keeps its volume (pose 0.7 + depth 0.3 helped the body but not this leg); for an exact copy of a move, use a [motion-only reference](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap#with-a-motion-only-reference), which followed the dance more closely.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA INT8 + Acc 8-Step, pose control | 768×1344 | 124 | Euler | 8 | 1102 | 530.5 s |

---

## The side profile that was not there

[![Source and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-side-profile.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-side-profile.mp4)

**What went wrong:** the source dancer stands at an angle, facing the camera; the new character stands in strict side profile and later turns to the camera on her own.

**Why:** we wrote the prompt from memory: "she stands in right side profile... then she turns toward the camera". A pose map does not show which way a person faces, so H3 followed the text.

**How to avoid it:** with a control video, do not describe the pose or the direction the person faces; if you do, check it against the video.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA INT8 + Acc 8-Step, pose control | 768×1344 | 124 | Euler | 8 | 1102 | 505.5 s |

---

## Fifteen seconds with a pose

[![Source and result, 15 seconds](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dance-15s-pose.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dance-15s-pose.mp4)

**What went wrong:** over a whole 15-second dance the new dancer follows the motion only loosely and loses the turns to the side.

**Why:** one front picture of the dancer, so H3 keeps her facing the camera; and 15 seconds is the most H3 makes in one go, where long sequences of moves drift.

**How to avoid it:** a [character sheet](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap#the-character) for the turns, and shorter shots.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA INT8, pose control, Sparse Attention 0.50 | 768×1344 | 362 | Res Multistep | 40 | 1102 | 6242.0 s |

---

## The short caption

[![Source and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-short-caption.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-short-caption.mp4)

**What went wrong:** the swap copies the dance well, the backward kick included, but the new character has long hair and a face halfway between hers and the original dancer's.

**Why:** the prompt was only the Character Swap LoRA's short training caption, *"Swap the woman with long red hair and the black leather outfit in `<Video 1>` with the character in `<Picture 1>`."* It says nothing about what changes, so H3 kept some of the original.

**How to avoid it:** add one sentence about the character's look (face, hair, glasses, clothes), or use the LoRA author's [full instruction](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap#with-the-character-swap-lora).

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA INT8 + Character Swap + Ref2V turbo 8-step | 768×1344 | 124 | Res Multistep | 8 | 1102 | 863.6 s |

---

## The court in negative

[![Source, motion reference and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dunk-mask.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dunk-mask.mp4)

**What went wrong:** the swap itself works, but the court line turns dark at the start and the hoop gets a cyan edge.

**Why:** the [motion-only reference](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap#with-a-motion-only-reference) (middle) was masked with a background remover, which picks "the main object", not "the person". On an empty court seen from above it also took the hoop and parts of the lines, and those went into the reference in negative too. H3 copies the reference scene color by color, mistakes included.

**How to avoid it:** mask with a tool that knows what a person is (SAM 3 with the word "person"), and check the reference video before generating.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA INT8, no LoRA | 768×1344 | 124 | Res Multistep | 20 | 1106 | 777.9 s |

---

## Fifteen seconds of swap

[![Source and result, 15 seconds](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-swap-15s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-swap-15s.mp4)

**What went wrong:** over the whole 15-second dance Miku does not hold: the original dancer shows through and the dance drifts away from the source.

**Why:** the Character Swap LoRA was trained on short scenes; its author found 4-5 seconds reliable and saw the swap last about 5 seconds on a 10-second test.

**How to avoid it:** swap 4-5 second shots. The clip itself ran fine on a 48 GB card with the smaller files (W4A8 and INT4) and the reference video at 288×512; at full size the reference does not fit.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Ref2VA W4A8 + INT4 text encoder + Character Swap + Acc 8-Step | 768×1344 | 362 | Euler | 8 | 1102 | 1869.2 s |

---

## Spectrum with a bigger Cache Window

[![Without Spectrum, with its defaults and with Cache Window 3](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-spectrum-window3.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-spectrum-window3.mp4)

**What went wrong:** the fisherman changes his jacket for a vest, gets a different cap, and a white shape appears in his lap.

**Why:** [Spectrum Integrated](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#spectrum-integrated) skips some steps and predicts them from the steps the model did run. With **Cache Window 3** and **Warmup Steps 4** it skipped 10 of the 20 steps, too many for the prediction, and the clip drifted into another scene. With its defaults (Cache Window 2, Warmup Steps 6) it skipped 6 and kept the scene (middle).

**How to avoid it:** keep Spectrum at its defaults with H3. They saved 21-25% with the same scene; Cache Window 3 saved 45% and broke it.

| Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Standard (INT8), Spectrum with Cache Window 3 and Warmup Steps 4 | 1152×768 | 73 | Res Multistep | 20 | 5 | 118.4 s |

<details>
<summary>Prompt</summary>

```text
An old fisherman with a white beard sits on a weathered wooden pier mending a fishing net. He looks up toward the camera, smiles and says in a gravelly voice: "The sea always gives back what it takes." Seagulls cry overhead, the wood creaks and small waves lap against the posts. Golden afternoon light, close-up. No music, no subtitles.
```

</details>

---

Commercial use of H3 outputs needs a commercial license from MiniMax; check the model's license before using clips like these.
