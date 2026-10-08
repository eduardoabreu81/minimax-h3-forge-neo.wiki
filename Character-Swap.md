# Character swap

Replace a person in a video with another character - a new person, an anime character - and keep the scene, the camera and the motion. Two ways work with this extension (0.7.0 or later), both on a **Ref2VA** checkpoint with the source as a [reference video](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound):

| | Character Swap LoRA | Motion-only reference |
| --- | --- | --- |
| What you add | akatz-ai's LoRA and a short instruction | The source video with the person in negative, prepared beforehand |
| Prompt | One instruction | MiniMax's full reference format |
| Steps | 8 with the Acc or turbo LoRA | 20, no LoRA |
| Strong at | Keeping the scene and the position | Keeping the face and the motion |
| Weak at | Facial expressions, fine hand details, more than 5 seconds | Needs a clean mask of the person |

## Contents

- [The character](#the-character)
- [With the Character Swap LoRA](#with-the-character-swap-lora)
- [With a motion-only reference](#with-a-motion-only-reference)
- [Tips](#tips)

---

## The character

Give the new character as **pictures** in ImageStitch Integrated. A **character sheet** - front, side and back in one picture - helps the face and the body turn with the motion; a single front picture tends to keep the face turned to the camera. The sheets below were made with Krea 2 Turbo in Forge Neo.

| A new character | Hatsune Miku |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref-nerd-sheet.jpg" alt="Character sheet of a young woman with a black bob, round glasses and a lavender track jacket" width="360"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref-miku-sheet.jpg" alt="Character sheet of Hatsune Miku in anime style" width="360"> |

Say in the prompt that the sheet only shows the character and does not appear in the video.

## With the Character Swap LoRA

[MiniMax H3 Character Swap LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA) by akatz-ai (`h3_character_swap_pro4500_1000.safetensors`, in `models/Lora`, weight 1). Its author's instruction, with the person to replace named as they look in the video:

```text
Replace only the basketball player in the white jersey and black shorts in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected player's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

Settings: Ref2VA checkpoint, the source video in **Reference video and audio** with **Use each video's soundtrack** on, **Soundtrack: Reference video 1** to keep its sound, and the Ref2VA [Acc 8-Step LoRA](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#acc-8-step-loras) at 8 steps with **Euler** (or the Ref2V turbo LoRA at 8 steps, Res Multistep).

### A dunk filmed from a drone

[![Source, Hatsune Miku and a new character](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-miku.mp4)

Miku keeps her anime look in the live-action court, and both characters jump, dunk and drop with the original timing. One detail is lost in both: the original player's other hand grips the rim. MP4s: [Miku](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-miku.mp4), [new character](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-nerd.mp4).

### A dunk filmed from below

[![Source and the new character](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-low-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-low-nerd.mp4)

The source has no sound, so the sound is H3's own (**Soundtrack: Generated**).

### A dance

[![Source, Miku and the new character](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-miku.mp4)

Both follow the dance. The new character used the short instruction from the LoRA's training plus one sentence about who she is: *"Swap the woman with long red hair and the black leather outfit in `<Video 1>` with the character in `<Picture 1>`. She keeps the face, short black inverted bob with bangs, round glasses and lavender track jacket of `<Picture 1>`."* Miku's face stays rather blank: the LoRA's author warns that expressions do not follow the source. MP4s: [Miku](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-miku.mp4), [new character](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-nerd.mp4).

On the side-profile part of the same dance Miku keeps the body position well, but a few people appear in the background that the source does not have ([MP4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-miku-side.mp4), [preview](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-side-compare.gif)). With the base checkpoint at 20 steps and no Acc LoRA: [preview](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-base-compare.gif), [MP4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-base.mp4).

| Clip | Steps | Sampler | Seed | Time |
| --- | ---: | --- | ---: | ---: |
| Dunk from a drone, Miku / new character | 8 (Acc) | Euler | 1106 | 864.7 s / 876.4 s |
| Dunk from below | 8 (Acc) | Euler | 1107 | 852.6 s |
| Dance, Miku | 8 (Acc) | Euler | 1102 | 1076.5 s |
| Dance, new character | 8 (turbo) | Res Multistep | 1102 | 1283.5 s |
| Dance, side profile, Miku | 8 (Acc) | Euler | 1102 | 875.9 s |
| Dance, base | 20 | Res Multistep | 1101 | 1940.3 s |

All 768×1344, 124 frames, Ref2VA INT8, on an A40; the two front dances ran while another job kept the processor busy, so they took longer. The reference videos were full size (up to 1080×1920), which nearly doubles the work at every step; see [Tips](#tips).

## With a motion-only reference

A recipe from a [RunComfy workflow](https://www.runcomfy.com/comfyui-workflows/minimax-h3-character-replacement-comfyui-sam3-ref2va), with **no LoRA**: the source video becomes a motion reference in which the person is shown **in negative** (inverted colors) over the untouched scene. H3 sees the body, the motion and the scene clearly, but cannot copy the original face, hair or clothes, so it takes them from the character's pictures.

The extension does not make this video yet; prepare it beforehand:

1. **Mask the person** in every frame with a segmentation tool that knows what a person is - SAM 3 in the RunComfy workflow, or a background remover when the person is the only subject.
2. **Invert the colors inside the mask** and leave the rest as it is.
3. **Shrink it** to about 288×512 (or 512×288), keeping the source's sound.

Then use it as `<Video 1>` with the character's pictures, a Ref2VA checkpoint, 20 steps and no LoRA, and a full replacement prompt in MiniMax's reference format. Describe the motion and say what to keep from the video:

```text
<Video 1> is a short continuous motion reference showing a woman walking toward the camera down a wide stone ramp beside a grand old granite building. Use only her motion, timing, the ramp, the building, the street, the camera movement and the lighting; do not preserve the original woman, her headwrap or her olive-green dress.
```

### A walk on a street

The camera moves back, the street is full of things, and the new character walks exactly like the source.

[![Source, motion reference in negative and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-motion-only-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-motion-only.mp4)

### A dance

[![Source, motion reference in negative and result](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-motion-only-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-motion-only.mp4)

| Clip | Size | Steps | Sampler | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: |
| Walk ([MP4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-motion-only.mp4), [reference](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-motion-reference.mp4)) | 1344×768 | 20 | Res Multistep | 1108 | 794.8 s |
| Dance ([MP4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-motion-only.mp4), [reference](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-motion-reference.mp4)) | 768×1344 | 20 | Res Multistep | 1102 | 770.0 s |

<details>
<summary>Prompt (walk)</summary>

```text
subject_definitions:
<Subject 1> is the fictional young adult Korean woman shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back: a black inverted bob with bangs, round gold-rimmed glasses, a fit athletic build, a lavender track jacket, black leggings and white sneakers. The sheet only shows her appearance; it does not appear in the video.
<Video 1> is a short continuous motion reference showing a woman walking toward the camera down a wide stone ramp beside a grand old granite building. Use only her motion, timing, the ramp, the building, the street, the camera movement and the lighting; do not preserve the original woman, her headwrap or her olive-green dress.
<Audio 1> is the source soundtrack; preserve its timing and ambience.

summary:
[complete character replacement from frame one] Beginning on the very first frame, replace the walking woman in <Video 1> completely with <Subject 1>. The same recognizable woman from <Picture 1> walks down the ramp for the entire clip.

retention_analysis:
<Subject 1>: attribute_transfer - transfer her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings, white sneakers and body proportions consistently to every frame.
<Video 1>: partially_preserved - preserve only the walk and its timing, the stone ramp, the black handrail, the granite building, the lamp posts, the trees, the backward camera movement and the lighting.
<Audio 1>: preserve - preserve the source ambience and its timing.

replacement_constraints:
The opening frame must already show <Subject 1>; there must be no reveal, morph, transition or delayed replacement. Remove every trace of the original woman's headwrap and olive-green dress. Never show or blend the original woman at any moment. Maintain one stable identity and the same lavender outfit from the first frame to the last.

detailed_description:
Photorealistic continuous shot. <Subject 1>, already fully transformed in the opening frame, walks toward the camera down the wide stone ramp at the same easy, relaxed pace as <Video 1>, glances at the building beside her, then looks ahead with a calm smile, her bob swinging with each step. The camera moves backward smoothly at chest height, keeping her centered, exactly as in <Video 1>. Stable face, glasses, bob, outfit and limbs; no cuts, no identity drift, no wardrobe changes, no duplicated limbs.

overall_soundscape:
Preserve the source footsteps, light city traffic and breeze. No dialogue or invented speech.

non_diegetic_music:
None.
```

</details>

The mask must hold **only the person**. A background remover that also took the hoop and the court lines of a basketball court put those in negative too, and H3 copied the wrong colors: see [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers#the-court-in-negative).

## Tips

- **Short shots.** The LoRA's author found 4-5 seconds the most reliable; on a 15-second dance the swap did not hold ([Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers#fifteen-seconds-of-swap)).
- **Keep the LoRA's full instruction.** The short training caption alone copies the motion but can mix the original face and hair into the new character; one sentence about the character's look fixes most of it. Removing "and all other people" made our results slightly worse, even where nobody else is in the video.
- **Do not ask for strong expressions** with the LoRA: its author found that it can cancel the swap.
- **Small reference videos.** The source video joins the model's work at every step; a full-size one nearly doubles the time, and a 15-second one fits on a 48 GB card only at about 288×512.
- **Keep the sound** with **Soundtrack: Reference video 1**, so a song or the sounds of the scene stay exact.
- Only one character at a time: the LoRA was not trained on multiple swaps.

Sources of the examples: walk and dunks from [Pexels](https://www.pexels.com) (videos 8217043, 5586710 and 13668425); dance cover of "BAD" (ATEEZ) by [Innah Bee](https://www.youtube.com/shorts/KEh0kEMlVPc); Hatsune Miku © Crypton Future Media, INC. ([piapro.net](https://piapro.net)), used without commercial purpose.
