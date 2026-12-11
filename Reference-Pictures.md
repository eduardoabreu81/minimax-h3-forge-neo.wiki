# Reference pictures (Ref2VA)

H3's **Ref2VA** checkpoints take up to **9 reference pictures** that define who and what appears in the video: a person, a place, an object, a pet. Unlike [first and last frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame), the pictures are not frames of the clip: H3 keeps their identity and builds a new shot around them.

Since 0.7.0 a Ref2VA checkpoint also takes **videos and sounds** as references: see [Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound) and [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap).

| References | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-woman.jpg" alt="Picture 1: a woman with copper-red hair, glasses and a mustard sweater" width="120"> <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-workshop.jpg" alt="Picture 2: a watchmaker's workshop" width="120"> <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-watch.jpg" alt="Picture 3: a brass pocket watch" width="120"> | [![She winds the watch at the workbench and it starts ticking](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-three-pictures.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-three-pictures.mp4) |

## What you need

A Ref2VA checkpoint in place of the FL2VA one; the text encoder, the VAEs and the MiniMax H3 preset (h3 on an older Forge Neo) stay the same.

| File | Size | Notes |
| --- | ---: | --- |
| [`minimax_h3_ref2va_pruned_int8_convrot`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) (Comfy-Org) | 19.5 GiB | Tested |
| [`minimax_h3_ref2va_pruned_w4a8_mixed`](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/minimax_h3_ref2va_pruned_w4a8_mixed.safetensors) (Kijai) | 11.0 GiB | Tested; the same quality and speed as INT8 on the A40, the choice for 24 GB cards |
| [`minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16`](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/e5eb578a89295337b8ff433a035929ce0279e0b6/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) (Comfy-Org LoRA) | 1.8 GiB | Works, but at 4 steps the sound came out poor (see below) |

A Ref2VA checkpoint has the same tensors as an FL2VA one, so the extension tells them apart by the **file name**: keep `ref2va` in it. The **Components** section of the H3 panel then says **Mode: Ref2VA**.

## Adding the pictures

The pictures come from Forge Neo's own image inputs, in the order H3 numbers them:

| Tab | `<Picture 1>` | `<Picture 2>` onwards |
| --- | --- | --- |
| txt2img | the first image in **ImageStitch Integrated** | the next images in its gallery |
| img2img | the img2img input image | the images in **ImageStitch Integrated** |

1. Select the Ref2VA checkpoint and the usual components.
2. Turn on **ImageStitch Integrated** and add the pictures to its gallery, in the order your prompt numbers them. In img2img, the input image counts as the first one.
3. Write the prompt in the reference format (below) and generate.

Up to 9 pictures in all. More are refused with `H3 Ref2VA takes up to 9 reference pictures; 10 were given`. Each picture keeps its own proportions: it is scaled down (never up) to the pixel area of the clip, as ComfyUI's Ref2VA node does with its "match" size, so square, portrait and landscape pictures all work in the same clip.

A Ref2VA checkpoint does not take a first or last frame, and an FL2VA checkpoint does not take reference pictures: both combinations are refused with a message instead of being mixed up. Denoising strength is not used.

## Writing the prompt

Ref2VA was trained with MiniMax's **full-reference format**, described in its [reference prompt guide](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md). Six sections, in this order:

| Section | What goes in it |
| --- | --- |
| `subject_definitions` | One line per reference: `<Subject 1> is the woman from <Picture 1>, preserving ...` with the features to keep |
| `summary` | Starts with `[reference generation]` and says in one paragraph what the clip shows, using the subject labels |
| `retention_analysis` | One line per subject: where it appears and what is kept (`fully_preserved - her face, freckles ...`) |
| `detailed_description` | A style sentence, then `[Shot 1] ...` with the action, the camera, the speakers and their lines in `<d>[Language] ...</d>` |
| `overall_soundscape` | Ambience and physical sounds |
| `non_diegetic_music` | Background music, or `N/A` |

Write `<Picture N>` exactly as the model expects; the extension passes the prompt unchanged. Describe what each subject should keep (face, hair, clothes, the shape of an object), then write the shot as for any H3 prompt. The full prompts of the examples below follow this format.

## Examples

All on one NVIDIA A40 with the W4A8 Ref2VA checkpoint, the INT4 text encoder and the MiniMax H3 preset (Res Multistep, Simple, 20 steps, CFG 1, Shift 12), 960×544. The reference pictures were made with Krea 2 Turbo in Forge Neo. Times are sampling only.

### One picture: a person in a new place

| Reference | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-woman.jpg" alt="Picture 1: the woman" width="160"> | [![She wipes a fogged window and says a line in Italian](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-one-picture.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-one-picture.mp4) |

124 frames, seed 711, **199 s** (185 s without pictures). Her identity carried over very well. The prompt puts her in a vintage tram on a rainy evening; the window she wipes reads more like a house window, so the setting is followed more loosely than the person.

<details>
<summary>Prompt</summary>

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her facial identity, light freckles, curly copper-red hair tied in a loose bun, round tortoiseshell glasses, chunky mustard-yellow knit sweater, and warm photorealistic appearance.

summary:
[reference generation] The target video is a 5-second landscape clip showing <Subject 1> riding a vintage yellow tram up a steep narrow street on a rainy evening. She wipes the fogged window with her sleeve, sees that the rain has stopped, and says one happy line in Italian.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, freckles, copper-red curly bun, tortoiseshell glasses, mustard-yellow knit sweater, and body proportions remain clearly recognizable throughout the shot, while the setting is entirely new.

detailed_description:
The target video is a 5-second single continuous landscape shot in cinematic photorealistic live action, with warm interior tram light against the cool blue of a wet evening street, soft reflections, and gentle film grain.
[Shot 1] A medium close-up from inside a vintage wooden tram frames <Subject 1> sitting by a fogged window, the tram rocking gently as it climbs a steep cobbled street lined with tiled facades and glowing street lamps. Raindrops streak the glass and the street outside is blurred by condensation. She lifts her sleeve and wipes a clear patch on the window, then leans closer and notices that the rain has stopped, a few last drops sliding down the glass. Her face lights up, she turns toward the camera with a bright smile and (S1) says in a warm, cheerful voice: <d>[Italian] Finalmente ha smesso di piovere!</d> Her mouth moves clearly with every word. After the line she lets out a short contented sigh, rests her chin on her hand and looks back out at the shining wet street as the tram keeps climbing. The camera holds a steady handheld framing with very small movements that follow the rocking of the tram.

overall_soundscape:
The steady rumble and metallic clatter of the tram wheels on the rails, a soft bell ring, the creak of the wooden carriage, and faint dripping water outside. Muffled city sounds pass by the window.

non_diegetic_music:
N/A
```

</details>

### Three pictures: a person, a place and an object

The clip at the top of the page. In img2img: the woman is the input image (`<Picture 1>`), the workshop and the watch are in the gallery. 124 frames, seed 713, **238 s**. The woman, the workshop and the engraved watch all carried over, with her line in German.

<details>
<summary>Prompt</summary>

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her facial identity, light freckles, curly copper-red hair tied in a loose bun, round tortoiseshell glasses, chunky mustard-yellow knit sweater, and warm photorealistic appearance.
<Subject 2> is the watchmaker's workshop from <Picture 2>, preserving the worn oak workbench, the green brass lamp, the many antique wall clocks, the tiny tools and loupe, the small leaded window, and the warm late-afternoon sunbeams with dust in the air.
<Subject 3> is the antique brass pocket watch from <Picture 3>, preserving its brass case, the swallow engraved inside the lid, the white enamel dial with black Roman numerals, and the thin blued hands.

summary:
[reference generation] The target video is a 5-second landscape clip in which <Subject 1>, seated at the workbench of <Subject 2>, gives a final turn to the crown of <Subject 3>. The watch starts ticking again, and she says one delighted line in German.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, freckles, copper-red curly bun, tortoiseshell glasses, and mustard-yellow knit sweater remain clearly recognizable throughout the shot.
<Subject 2> (appears in [Shot 1]): fully_preserved - the workbench, green brass lamp, wall clocks, tools, leaded window, and warm dusty sunbeams are retained as the complete environment.
<Subject 3> (appears in [Shot 1]): fully_preserved - the brass case, the engraved swallow on the lid, the enamel dial, the Roman numerals, and the blued hands remain intact and readable in close view.

detailed_description:
The target video is a 5-second single continuous landscape shot in cinematic photorealistic live action, with warm golden light from the window and the green lamp, dust glittering in the sunbeams, and a calm, intimate mood.
[Shot 1] A medium shot frames <Subject 1> seated at the workbench of <Subject 2>, the wall of antique clocks behind her and the green brass lamp lighting her hands. She holds <Subject 3> open in her left palm, the engraved swallow catching the light, and turns its crown slowly between thumb and forefinger. The camera pushes in gently toward her hands. With one last small turn the thin blued second hand jumps and starts sweeping around the white dial. She freezes, lifts the watch to her ear, and her eyes widen behind her glasses. She looks up at the camera with an amazed smile and (S1) says softly, almost laughing: <d>[German] Sie läuft wieder! Nach fünfzig Jahren.</d> Her mouth moves clearly with every word. She closes the lid with a soft click and holds the watch against her chest as the dust keeps drifting in the sunbeams.

overall_soundscape:
A quiet room full of slow overlapping clock ticks, the tiny ratchet clicks of the crown being wound, then one clear and fast tick from the pocket watch rising above the others. The lid closes with a soft metallic click. Faint street sounds come through the window.

non_diegetic_music:
A delicate celesta and soft pizzicato strings enter as the watch starts ticking, light and wondering, and settle on a warm held chord when she closes the lid.
```

</details>

### Nine pictures: the limit

| References | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-nine-inputs.jpg" alt="The nine reference pictures: woman, workshop, watch, old man, cat, teapot, parrot, cuckoo clock, painting" width="300"> | [![The woman hands the watch to an old man while the cuckoo clock strikes, the parrot squawks and the cat jumps](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-nine-pictures.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-nine-pictures.mp4) |

All nine in the gallery (txt2img), 141 frames, seed 719, **416 s**. Every subject is in the clip: the woman hands the repaired watch to the old man, who thanks her in French, the cuckoo clock strikes, the parrot squawks and the cat jumps onto the bench. The workshop, defined as the environment, is rebuilt from another angle around everyone.

<details>
<summary>Prompt</summary>

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her facial identity, light freckles, curly copper-red hair tied in a loose bun, round tortoiseshell glasses, and chunky mustard-yellow knit sweater.
<Subject 2> is the watchmaker's workshop from <Picture 2>, preserving the worn oak workbench, the green brass lamp, the antique wall clocks, the tiny tools, the small leaded window, and the warm late-afternoon light.
<Subject 3> is the antique brass pocket watch from <Picture 3>, preserving its brass case, the swallow engraved inside the lid, and the white enamel dial with black Roman numerals.
<Subject 4> is the old man from <Picture 4>, preserving his facial identity, neatly trimmed white beard, kind wrinkled eyes, brown tweed flat cap, brown tweed jacket, and cream shirt.
<Subject 5> is the gray Maine Coon cat from <Picture 5>, preserving its long fluffy gray fur, amber eyes, tufted ears, and large size.
<Subject 6> is the blue-and-white willow-pattern porcelain teapot from <Picture 6>, preserving its round shape, painted pattern, and bamboo handle.
<Subject 7> is the green Amazon parrot from <Picture 7>, preserving its bright green feathers, yellow forehead, and the red touch on its wings.
<Subject 8> is the carved Black Forest cuckoo clock from <Picture 8>, preserving its pitched roof, carved leaves, small deer on top, white dial, and pine-cone weights.
<Subject 9> is the framed oil painting from <Picture 9>, preserving the three-masted ship on a stormy sea at sunset and the thick ornate gold frame.

summary:
[reference generation] The target video is a 6-second landscape clip inside <Subject 2>. <Subject 1> hands the repaired <Subject 3> back to <Subject 4>, who thanks her in French; at that moment <Subject 8> strikes the hour, <Subject 7> squawks from its perch, and <Subject 5> jumps onto the workbench and nearly knocks over <Subject 6>, which <Subject 1> catches in time, under <Subject 9> hanging on the wall.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, freckles, copper-red bun, glasses, and mustard-yellow sweater remain recognizable.
<Subject 2> (appears in [Shot 1]): fully_preserved - the workshop, workbench, green lamp, wall clocks, and window light form the complete environment.
<Subject 3> (appears in [Shot 1]): fully_preserved - the brass pocket watch with the engraved swallow is clearly readable as it changes hands.
<Subject 4> (appears in [Shot 1]): fully_preserved - his face, white beard, tweed cap, and tweed jacket remain recognizable.
<Subject 5> (appears in [Shot 1]): fully_preserved - the large fluffy gray Maine Coon with amber eyes keeps its look while it jumps.
<Subject 6> (appears in [Shot 1]): fully_preserved - the willow-pattern teapot keeps its shape and pattern while it tips and is caught.
<Subject 7> (appears in [Shot 1]): fully_preserved - the green parrot with a yellow forehead sits on a wooden perch by the window.
<Subject 8> (appears in [Shot 1]): fully_preserved - the cuckoo clock hangs on the wall among the other clocks, and its little bird pops out.
<Subject 9> (appears in [Shot 1]): fully_preserved - the ship painting in its gold frame hangs on the wall behind the workbench.

detailed_description:
The target video is a 6-second single continuous landscape shot in cinematic photorealistic live action, with warm golden window light, a cozy and lightly comic tone, and all nine subjects readable within the frame.
[Shot 1] A medium-wide shot frames the workbench of <Subject 2>. <Subject 1> stands behind the bench, <Subject 4> stands in front of it on the right, <Subject 9> hangs on the wall behind them beside <Subject 8>, <Subject 7> sits on a wooden perch by the window on the left, and <Subject 6> stands on the bench near the edge. <Subject 1> places <Subject 3> in the open palm of <Subject 4>. He opens the lid, looks at the ticking dial, and (S2) says in a deep, moved voice: <d>[French] C'était la montre de mon père ! Merci infiniment.</d> His mouth moves clearly with every word. Right after his line the little bird of <Subject 8> pops out and calls, <Subject 7> flaps its wings and squawks, and <Subject 5> leaps from the floor onto the workbench, its tail brushing <Subject 6>, which tips toward the edge. <Subject 1> catches the teapot with both hands just before it falls and (S1) laughs: <d>[French] Oups, de justesse !</d> <Subject 4> chuckles as the cat sits down calmly on the bench. The camera holds a static shot.

overall_soundscape:
The ticking of many clocks, the pocket watch lid opening with a soft click, the cuckoo call of the cuckoo clock, the parrot's sharp squawk and flapping wings, the cat's soft thump onto the wooden bench, the porcelain lid rattling as the teapot tips, and warm laughter.

non_diegetic_music:
A light, playful accordion and plucked guitar waltz at a gentle tempo, quiet under the dialogue and lifting with a small flourish when the teapot is caught.
```

</details>

### Checkpoints, turbo and no pictures

[![The three-picture clip with and without the pictures](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-variants.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-variants.mp4)

The three-picture prompt and seed four ways. **The MP4 plays them one after another, each with its own sound.**

| Setup | Sampling | Result |
| --- | ---: | --- |
| W4A8 Ref2VA, 20 steps | 238 s | Reference |
| INT8 Ref2VA, 20 steps | 238 s | Practically the same as W4A8 |
| W4A8 + ref2v turbo LoRA, 4 steps, Shift 12 | 36 s | Picture holds up, **the sound is poor**: 4 steps are too few |
| W4A8, no pictures (prompt only) | 185 s | A plausible woman and workshop, but not the ones in the pictures |

## Cost

Each picture adds tokens to the prompt and to the sequence the model attends to:

| Pictures | Sampling, 960×544 | Against no pictures |
| ---: | ---: | ---: |
| 0 | 185 s | |
| 1 | 199 s | +8% |
| 3 | 238 s | +29% |
| 9 (141 frames) | 416 s | |

## Not yet supported

- **Reference videos and audio** (`<Video N>`, `<Audio N>`): Ref2VA also takes up to 3 video clips and 3 audio clips as references. Only pictures are supported for now; see the [roadmap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Roadmap).
- **Still image** output with reference pictures is accepted but has not been tested.
