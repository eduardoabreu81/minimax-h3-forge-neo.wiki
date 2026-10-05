# Examples

Every clip on this page was generated **inside Forge Neo** by this extension (native backend, versions 0.3.0 to 0.5.0), with picture and sound made together. Nothing was upscaled, retimed or edited afterwards: these are the MP4 files exactly as Forge saved them.

Click a preview to download the **MP4 with sound**. The previews are silent GIFs at a lower frame rate; the sound is a big part of these clips, so listen to the MP4.

**Common setup:** unless a section says otherwise, one NVIDIA A40 (48 GB) with about 50 GB of system RAM on RunPod, Forge Neo `neo-2.29.2`, 24 FPS, CFG 1, Simple schedule, seed fixed. Unless a clip says otherwise, the model set is the standard one from [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started#download-the-model-files): the Comfy-Org pruned INT8 checkpoint, the INT8 text encoder, the fp16 video VAE and the fp32 audio VAE. Times are the full request, as measured through Forge's API; when the model was not loaded yet, loading is included. A dash means the time was not recorded.

## Contents

- [Long clips (15 seconds)](#long-clips-15-seconds)
- [Starting from a picture](#starting-from-a-picture)
- [People and speech](#people-and-speech)
- [Turbo and FastH3](#turbo-and-fasth3)
- [Feature checks](#feature-checks)
- [Community checkpoint: H3 Eros Max](#community-checkpoint-h3-eros-max)
- [More from the author](#more-from-the-author)
- [On a 24 GB card (RTX 4090)](#on-a-24-gb-card-rtx-4090)
- [Same scene, six formats](#same-scene-six-formats)
- [All clips at a glance](#all-clips-at-a-glance)

---

## Long clips (15 seconds)

### Bus stop, music-video style

[![A young woman poses at a bus stop, cut like a music video](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bus-stop-15s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bus-stop-15s.mp4)

A 15-second vertical clip in a frantic music-video style: about thirty shots with whip pans, crash zooms, flash transitions and a breakbeat track. The prompt is a structured shot list with timings. Made with the **turbo LoRA at 8 steps**, applied on the fly (see the memory note below).

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard + Comfy-Org turbo LoRA (weight 1) | 576×1024 | 362 (15.08 s) | Res Multistep | 8 | 6 | 864569260196868 | 840.8 s (14 min) |

> [!NOTE]
> At 15 seconds the system RAM peaked at 46.3 GiB of the 46.6 available. With the turbo LoRA in Forge's default mode the process ran out of RAM; setting **Diffusion in Low Bits** to **Automatic (fp16 LoRA)** applies the LoRA on the fly instead of keeping a second copy of the weights, and the clip finished.

<details>
<summary>Prompt</summary>

```text
subject_definitions:
<Subject 1> is a beautiful young Japanese woman with long, straight dark hair and fair skin, wearing a trendy street-style outfit consisting of a beige oversized blazer, a white crop top, and a pleated skirt. She is seated or standing at a modern urban bus stop.

summary:
[reference generation] The target video features <Subject 1> performing a series of cool and cute poses at a bus stop. The video strictly adopts the hyper-kinetic, disorienting editing style, utilizing extremely rapid cuts, aggressive motion-blurred transitions, extreme low angles, and frantic handheld camera movements to create a high-energy, music-video-like atmosphere.

detailed_description:
The target video utilizes a hyper-kinetic, "action cam" aesthetic with frantic handheld shaking, extreme Dutch angles, and aggressive motion-blurred transitions with chaotic editing rhythm.
[Shot 1] The video opens with a violent radial blur explosion, instantly snapping into focus on <Subject 1> sitting at the bus stop. The camera is positioned at an extreme low angle, tilted heavily to the right (Dutch angle).
[Shot 2] At 00:00.500, a fast whip-pan transition blurs the screen. The shot cuts to an extreme low-angle fisheye close-up of <Subject 1>'s white sneakers tapping on the pavement. The camera rapidly pushes in.
[Shot 3] At 00:01.000, a rapid upward whip-pan cuts to a tight close-up of <Subject 1>'s face. The camera is tilted 45 degrees. She flips her hair gracefully, looking away with a cool, aloof expression.
[Shot 4] At 00:01.500, a pure white overexposure flash transition wipes the screen.
[Shot 5] At 00:02.000, the camera performs a frantic handheld orbit around <Subject 1>. She rests her chin on her hand, looking bored. The background street traffic is blurred into light streaks due to the motion.
[Shot 6] At 00:02.500, a crash zoom aggressively pushes into her eyes. She suddenly blinks and breaks into a bright, cute smile.
[Shot 7] At 00:03.000, a rapid tilt-down shot focuses on her fingers tapping a rhythm on her pleated skirt.
[Shot 8] At 00:03.500, a heavy motion-blur lateral pan transitions to a side medium shot.
[Shot 9] At 00:04.000, an extreme low-angle shot looks up at <Subject 1>. She tilts her head down to look at the lens, her dark hair falling forward playfully.
[Shot 10] At 00:04.500, a rapid zoom-out reveals the full bus stop. <Subject 1> stands up, one hand in her pocket, striking a confident, cool pose.
[Shot 11] At 00:05.000, the camera shakes violently as if running, cutting to her back. She turns her head to look over her shoulder.
[Shot 12] At 00:05.500, a whip-pan snaps back to the front. <Subject 1> suddenly leans extremely close to the lens, making a cute "peace" sign.
[Shot 13] At 00:06.000, a radial blur transition spins the frame.
[Shot 14] At 00:06.500, a close-up of her profile. The wind blows her hair. The footage suddenly drops into slow-motion, then instantly speed-ramps back to hyper-speed.
[Shot 15] At 00:07.000, an extreme low-angle shot glides rapidly along the ground. <Subject 1> lifts her foot and taps the ground.
[Shot 16] At 00:07.500, a crash zoom pushes into a macro shot of her silver necklace and blazer collar.
[Shot 17] At 00:08.000, a Dutch-angled handheld shot orbits halfway around her. She spins, her skirt flaring out.
[Shot 18] At 00:08.500, a motion-blur transition cuts to a wide shot. A bus arrives in the background. <Subject 1> stands by the stop sign.
[Shot 19] At 00:09.000, an extreme low-angle wide-angle shot. She stands with hands on her hips, looking confidently into the distance.
[Shot 20] At 00:09.500, a rapid whip-pan to the bus window, briefly capturing her reflection.
[Shot 21] At 00:10.000, a radial blur explosion cuts back to her sitting on the bench, facing forward.
[Shot 22] At 00:10.500, a crash zoom pushes into her lips. She gently bites her lower lip, giving a charming gaze.
[Shot 23] At 00:11.000, a rapid zoom-out shows her stretching her arms above her head, showing a cute, relaxed side.
[Shot 24] At 00:11.500, the camera shakes violently, cutting to a close-up of her shoes scuffing the pavement.
[Shot 25] At 00:12.000, a whip-pan upward reveals her making a finger-heart gesture directly at the camera.
[Shot 26] At 00:12.500, a pure white overexposure flash transition.
[Shot 27] At 00:13.000, an extreme low-angle shot. She squats down, bringing her face extremely close to the lens, making a playful, funny face.
[Shot 28] At 00:13.500, a rapid zoom-out as she stands up and adjusts her oversized blazer.
[Shot 29] At 00:14.000, a handheld camera rapidly pulls backward. <Subject 1> stands under the bus stop sign, waving goodbye.
[Shot 30] At 00:14.500, a final radial blur contracts the image, snapping to black.

overall_soundscape:
Ambient city traffic noise, distant sirens, and the sound of wind are present but heavily chopped and mixed low to match the frantic cuts. Accentuated sound effects of footsteps, clothing rustles, and camera "whooshes" are synchronized with every whip-pan and crash zoom.

non_diegetic_music:
A hyper-fast, aggressive electronic or breakbeat track with a heavy, distorted bassline drives the editing. The beat drops and snare hits are perfectly synchronized with the whip pans, crash zooms, and radial blur transitions, amplifying the chaotic, high-energy visual rhythm. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1> <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

### Neon alley and painted door

[![A woman paints a door on a wall and steps into a field of giant flowers](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/neon-door-15s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/neon-door-15s.mp4)

A dark urban fantasy story in one continuous shot: a chase through a neon alley, a door spray-painted on a dead-end wall that becomes real, a field of giant flowers behind it, and the pursuers left in front of a flat painting. The 20-step clip keeps the whole story; a 12-step turbo version of the same prompt came out grainy and lost part of it.

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 576×1024 | 362 (15.08 s) | Res Multistep | 20 | 12 | 20261002 | 1628.1 s (27 min) |

<details>
<summary>Prompt</summary>

```text
Single continuous cinematic shot with coherent character identity throughout the entire video.

A dark, stylish urban fantasy chase scene at night. A beautiful 25-year-old adult woman with a fashionable punk style runs through a narrow back alley in the city, chased by several strange and threatening figures. She has short layered black hair with subtle crimson and violet streaks, pale skin, sharp eyes, and a cool, fearless expression. She wears a fitted black leather jacket with metal studs and zippers, a dark top, slim black pants, heavy boots, layered silver accessories, and a small crossbody bag. Her look is fashionable, rebellious, elegant, and effortlessly cool.

The alley is moody and atmospheric, filled with concrete block walls, graffiti, pipes, fire escapes, dumpsters, puddles, drifting steam, and flickering neon signs. The wet pavement reflects red, violet, and cyan neon light. The lighting is low-key, contrasty, and cinematic, with glossy reflections and deep shadows. The air feels tense, dangerous, and stylish.

The camera moves dynamically in a sleek handheld cinematic style, tracking closely behind her, flowing down to low side angles and close views of her boots splashing through puddles, then smoothly arcing upward to her face and an over-the-shoulder view of the pursuers, all within one unbroken tracking shot. Her motion is fast, agile, and realistic. The people chasing her are unsettling and vaguely menacing, moving aggressively but still human, dressed in dark streetwear, partially obscured by shadow and steam.

She turns sharply into a dead-end alley and suddenly stops in front of a plain concrete block wall. For one tense second, she appears cornered. Her breathing is hard, but her expression stays controlled. She glances back and notices the pursuers hesitate for a split second as they enter the alley.

She calmly pulls a spray paint can from her bag. With precise, practiced movements, she rapidly paints the outline of a full-size door onto the bare concrete wall. The graffiti is elegant, clean, and visually striking, with smooth curves and sharp lines. Fresh paint gleams under the neon glow. As she completes the final stroke, the painted lines begin to emit a faint supernatural glow. The flat graffiti door slowly transforms into a real three-dimensional door embedded in the wall, while traces of wet spray paint remain visible around the edges.

She grabs the handle and pulls the door open.

Beyond the doorway is a completely different world: an enormous surreal flower field under a strange dark luminous sky. The flower field is vast and dreamlike, filled with gigantic flowers taller than a person, some towering like trees. Their petals are deep crimson, black-violet, midnight blue, and pale silver, with subtle glowing edges. The atmosphere is mysterious and elegant rather than cheerful. Mist hangs low over the ground. Tiny glowing particles drift in the air like pollen or ash. A cool wind moves through the giant flowers in slow waves. Soft shafts of otherworldly light break through the dark sky, creating a surreal contrast with the grim alley behind her.

She turns her head back one last time and gives the pursuers a small, confident, knowing smile. Then she steps through the doorway into the giant flower field and disappears into the other world.

The door swings shut behind her.

As the pursuers rush forward, the real door instantly collapses back into a flat spray-painted image on the wall. The alley is once again only a dead end. The strange pursuers stop abruptly, stunned and confused, staring at the painted door in disbelief.

Stylish dark fantasy, urban punk aesthetic, sleek cinematic pacing, realistic body motion, dramatic contrast between gritty neon alley and surreal flower world, seamless magical transformation, high detail, moody atmosphere, glossy wet textures, deep shadows, subtle film grain, shallow depth of field, high-end movie cinematography, visually coherent, elegant and cool.





Fifteen-second vertical 9:16 film. Keep the same woman, hairstyle, clothes and bag throughout. Narrative pacing: seconds 0-3, the neon alley chase; 3-4, she reaches the dead-end wall and glances back; 4-8, she retrieves the spray can and rapidly draws the full-size door; 8-10, the glowing painted door becomes solid and opens onto the giant dark flowers; 10-12, she gives her knowing smile and steps through; 12-15, the door closes, becomes flat paint again, and the pursuers stop in disbelief. The final image clearly shows the pursuers facing the flat painted door. Synchronized natural sound: boots splashing in puddles, urgent footsteps, controlled hard breathing, spray-can rattle and hiss, a subtle magical shimmering whoosh, cool wind rustling giant flower petals, and a final door slam. No dialogue, subtitles, text overlays or music.
```

</details>

### Motorcycle through a synthwave city

[![A motorcycle rider in a cel-shaded synthwave city at sunset](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-8s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-8s.mp4)

Eight seconds, landscape, a cel-shaded style with a synthwave soundtrack and engine sound. The prompt describes the clip second by second.

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 1024×576 | 192 (8 s) | Euler | 12 | 12 | 479172522044947 | 380.6 s |

<details>
<summary>Prompt</summary>

```text
0–1 second: A motorcycle rider speeds into view through a cel shaded cyberpunk city with strong ta86_inkriot energy and a synthwave sunset palette of neon pink, purple, orange and cyan. The camera tracks alongside the bike at a slight low angle, with the buildings and glowing signs already sliding smoothly through the background.
1–2 seconds: The rider accelerates down the street in a clean, controlled motion. The camera keeps pace while the environment moves with clear parallax, cel shaded buildings, power lines, glowing windows and streetlights drifting past without becoming chaotic.
2–3 seconds: The camera shifts slightly toward a three quarter rear angle, showing more of the road ahead. The sunset sky burns in warm orange and magenta tones while reflections and neon accents streak gently across the bike and the pavement.
3–4 seconds: The rider leans into a smooth turn through the city block. Background buildings, roadside barriers and signs move dynamically with the turn, giving a strong sense of speed while keeping the motion readable and stylish.
4–5 seconds: The bike comes out of the turn and charges down a longer stretch of road. The camera pulls back slightly, revealing more of the surrounding city in bold cel shaded shapes, with synthwave colors glowing across rooftops and windows.
5–6 seconds: A subtle camera drift to the side adds more motion as the rider passes another row of stylized buildings and neon storefronts. The sunset light mixes with the electric city glow, keeping the inkriot and synthwave mood strong.
6–7 seconds: The rider pushes forward at high speed, body steady and confident. The road markings, nearby walls and street objects slide by faster, while the far background continues moving in a smooth layered way.
7–8 seconds: The camera eases into a slightly wider tracking shot as the motorcycle continues racing into the glowing city. The scene ends with the rider still in motion, framed by the sunset sky and the cel shaded cyberpunk skyline.
Audio: A steady synthwave beat throughout, energetic but clean, paired with clearly audible motorcycle engine sound, tire noise on the street, light wind rush, and subtle city ambience. No dialogue.
```

</details>

---

## Starting from a picture

These use **img2img**: the input picture is the first frame of the video. The pictures are not from H3: they come from the test set of the Qwen-Image 2.1 extension, resized to the video size. See [First and Last Frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame) for how to set it up.

### Bicycle in the park

| Input picture | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-input.jpg" alt="Input: a woman on a bicycle with flowers in the basket" width="260"> | [![The woman rides toward the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame.mp4) |

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 768×1152 | 73 (3.04 s) | Res Multistep | 20 | 12 | 7 | 349.8 s |

<details>
<summary>Prompt</summary>

```text
A young woman rides her bicycle along a sunlit park path toward the camera, her hair moving in the wind and the flowers in the basket swaying. The camera slowly moves back in front of her. Sound of the bicycle chain, birds singing, a light breeze and her soft laugh. No music, no subtitles.
```

</details>

### Night train

| Input picture | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-input.jpg" alt="Input: a woman by a train window at night" width="380"> | [![She lifts her head and looks out of the window](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.mp4) |

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 1152×768 | 73 (3.04 s) | Res Multistep | 20 | 12 | 7 | 292.4 s |

<details>
<summary>Prompt</summary>

```text
A young woman sits by the window of a train at night as rain streaks down the glass and city lights slide past outside. She slowly lifts her head and looks out of the window. Sound of the train on the rails, rain against the window and a muffled station announcement. No music, no subtitles.
```

</details>

> [!TIP]
> Use the model's native size for pictures: **768 pixels on the short side** (768×1152, 1152×768). The same pictures at 384×576 came out distorted, especially with the turbo LoRA.

---

## People and speech

### Cooking dinner

[![A woman cooks in a home kitchen and talks to someone off camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/kitchen-speech.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/kitchen-speech.mp4)

A short line of dialogue with kitchen sounds around it: the knife on the board, the pan, the extractor fan.

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 1152×768 | 73 (3.04 s) | Res Multistep | 20 | 12 | 101 | - |

<details>
<summary>Prompt</summary>

```text
A woman in her thirties cooks dinner in a small, warm home kitchen in the evening. She chops carrots on a wooden board, tastes the sauce from a wooden spoon, turns to someone off camera and says with a smile: "This needs a little more salt." Sound of the knife on the board, the pan sizzling and the extractor fan humming. Natural light from the window, handheld camera. No music, no subtitles.
```

</details>

### Two friends in a cafe

[![Two friends talk and laugh at a cafe table](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/cafe-dialogue.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/cafe-dialogue.mp4)

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 1152×768 | 73 (3.04 s) | Res Multistep | 20 | 12 | 102 | - |

<details>
<summary>Prompt</summary>

```text
Two women friends in their twenties sit at a small table in a busy neighborhood cafe. One leans forward, excited, and says: "You won't believe what happened today." The other laughs and covers her mouth. Sound of cups and saucers, the espresso machine and quiet chatter around them. Soft daylight, medium shot. No music, no subtitles.
```

</details>

### The laundromat torrent

[![A washing machine bursts and a dog swims out with the water](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/laundromat.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/laundromat.mp4)

An absurd sequence in order: water and clothes, then fish, then a swimming dog and a seal. A good test of ordering events in time.

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Standard | 448×672 | 158 (6.58 s) | Res Multistep | 20 | 12 | 20261003 | 196.9 s |

<details>
<summary>Prompt</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.



One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays.
```

</details>

---

## Turbo and FastH3

Faster settings, with the trade-offs described in [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options).

### Turbo LoRA from a picture

The bicycle and train pictures again, with the Comfy-Org turbo LoRA at 8 steps and Shift 6, about half the time of the 20-step clips above.

| Bicycle, turbo | Night train, turbo |
| --- | --- |
| [![Bicycle, turbo LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame-turbo.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame-turbo.mp4) | [![Night train, turbo LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame-turbo.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame-turbo.mp4) |
| 768×1152, 73 frames, 8 steps, Shift 6, seed 7: **170.7 s** | 1152×768, 73 frames, 8 steps, Shift 6, seed 7: **155.7 s** |

Both use Res Multistep and add `<lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>` to the prompts above.

### FastH3: a radio host

[![A radio host greets the listeners at the microphone](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/radio-host-fasth3.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/radio-host-fasth3.mp4)

The FastH3 8-step V2 checkpoint, a distilled H3 by FastVideo, with the same text encoder and VAEs. Sampling took about 31 seconds (3.9 s per step); the whole request was not timed.

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| FastH3 8-step V2 (INT8) | 960×544 | 73 (3.04 s) | Res Multistep | 8 | 10 | 11 | - |

<details>
<summary>Prompt</summary>

```text
A middle-aged radio host sits in a warm, dimly lit studio, leans toward the microphone and says clearly: "Good evening, and welcome to the late show." He smiles. Close-up, soft studio light. Only his voice and the quiet hum of the room. No music, no subtitles.
```

</details>

---

## Feature checks

Short clips that show a feature working rather than a showcase.

### First and last frame together

| First frame | Last frame | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-first.jpg" alt="First frame" width="160"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-last.jpg" alt="Last frame" width="160"> | [![The clip runs from one picture to the other](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.mp4) |

Both pictures were taken from a laundromat clip generated first in txt2img, so the result can be compared with a clip whose ends are known. The first picture went to img2img, the last to **ImageStitch Integrated**. The video starts and ends on them. 384×576, 73 frames, Res Multistep, 20 steps, seed 20261003: **72.4 s** (59.9 s for the same clip without pictures). The prompt is the laundromat one above.

### Sparse Attention Integrated

[![The motorcycle clip with Sparse Attention](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-sparse-attention.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-sparse-attention.mp4)

The motorcycle clip with Forge's **Sparse Attention Integrated** turned on: **293.7 s** instead of 380.6 s, with a similar picture and sound. Same prompt, size and seed as the [motorcycle clip](#motorcycle-through-a-synthwave-city).

### First test: a bird

[![A small bird sings on a branch](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bird.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bird.mp4)

The quick setup check from [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started#make-your-first-video): 640×384, 22 frames (under a second), Euler, 20 steps, seed 123, **53.5 s** with the model loading.

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

---

## Community checkpoint: H3 Eros Max

**H3 Eros Max beta5** is a community fine-tune of H3 published on Civitai, with the turbo distillation already merged in: it is meant for 8 steps without a LoRA. It is an **adult-oriented model**; it was tested here only with ordinary scenes, and these clips are all it shows on this page. Two of its files load in Forge Neo as they are, with the standard text encoder and VAEs: the **INT8** file (Star Converter format) and the 13 GiB file labelled fp8, which is actually a W4A8 format. See [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#community-checkpoints).

All five use the INT8 file, Res Multistep, 8 steps, Shift 12. The first four are 1152×768 with 73 frames and took about **140 s** each; the prompts are the [kitchen](#cooking-dinner) and [cafe](#two-friends-in-a-cafe) ones above and two more below.

| Kitchen (seed 101) | Cafe (seed 102) |
| --- | --- |
| [![Eros Max, kitchen](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-kitchen.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-kitchen.mp4) | [![Eros Max, cafe](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-cafe.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-cafe.mp4) |
| **Morning jog (seed 103)** | **Delivery (seed 104)** |
| [![Eros Max, a man jogs in a park](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-park.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-park.mp4) | [![Eros Max, a delivery driver at a front door](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-door.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-door.mp4) |

<details>
<summary>Prompts: morning jog and delivery</summary>

```text
Early morning in a city park. A man in his forties jogs along a gravel path toward the camera, breathing steadily, wearing a gray hoodie. Mist over the grass, low sun behind the trees. Sound of his footsteps on the gravel, his breathing, birds and a dog barking in the distance. Tracking shot. No music, no subtitles.
```

```text
A delivery driver in a brown uniform walks up to the front door of a suburban house holding a cardboard box, rings the doorbell, smiles when the door opens and says: "Package for you!" Sound of the doorbell, a car passing on the street and birds. Afternoon light, eye-level shot. No music, no subtitles.
```

</details>

### Bus stop with Eros Max

[![Eros Max, the bus stop clip](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-bus-stop-15s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-bus-stop-15s.mp4)

The [bus stop prompt](#bus-stop-music-video-style) without a LoRA: 576×1024, 362 frames, 8 steps, Shift 12, same seed, **777 s** (13 min). The RAM peak was the same 46.3 GiB.

---

## More from the author

Clips the author generated in the Forge Neo WebUI on the test machine, with the author's own prompts, kept as Forge saved them. FastH3 and H3 Eros Max were run here at 20 steps instead of their usual 8.

### Jiraikei fashion in Tokyo at night

| 5 seconds | 9.4 seconds |
| --- | --- |
| [![A young woman in Jiraikei fashion checks her phone by a stone wall in Tokyo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-5s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-5s.mp4) | [![The same scene, longer and wider](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-9s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-9s.mp4) |
| 576×768, 124 frames, seed 2146798990 | 640×832, 226 frames, seed 3088296760 |

FastH3 8-step V2, Res Multistep, Simple, **20 steps**, CFG 1, Shift 12.

<details>
<summary>Prompt</summary>

```text
a quarter view of a full body shot of a cute Japanese woman of her 21s, she is wearing a pink tight puff short sleeve Jiraikei shirt, the shirt is decorated with rich and varied black frills, black pleated layered ultra-mini suspender skirt decorated with pink frill borders, black over knee socks, black platform shoes, fancy cross body bag, she has detailed face, beautiful eyes, detail eyes, long eyelashes, double eyelids, beautiful pink lips, heavy makeup, porcelain skin, short and thick legs, black long hair, earrings, necklace, skinny body, large , she is standing back against a low stone wall at the edge of a crowded sidewalk surrounding a park in the bustling heart of Tokyo at night, she is watching her mobile with a gloomy face, the background consists of a stone wall stretching behind her and a row of 5 women in various cute fashions standing at the same intervals along the wall next to her while watching their mobiles, moody lighting, cinematic lighting, cinematic composition, masterpiece, photo realistic,8k,ultra-detailed, quarter view from above
```

</details>

### Red dress in a black-and-white city

[![A woman in a red dress walks through a monochrome crowd](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/red-dress-9s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/red-dress-9s.mp4)

One continuous tracking shot where only the woman and her dress keep their colour. H3 Eros Max beta5 (INT8), 576×832, 209 frames (8.7 s), Res Multistep, Simple, **20 steps**, CFG 1, Shift 12, seed 2818957432.

<details>
<summary>Prompt</summary>

```text
A beautiful woman walks confidently toward the camera on a busy city sidewalk during a bright sunny day. She wears stylish sunglasses and a flowing vivid red dress that moves naturally with every step.

She is the only person in color.

Everyone else around her, men and women walking in both directions, wears formal black suits and appears completely monochrome, black and white, including their skin, clothes and accessories. The surrounding city environment is also black and white.

The woman remains vivid and colorful, with the red dress strongly contrasting against the monochrome world.

The camera smoothly tracks backward in front of her at walking speed. Natural body movement, realistic fabric physics, subtle wind moving her dress and hair, pedestrians naturally passing beside her, realistic sunlight and shadows, cinematic shallow depth of field, high contrast, photorealistic.

No slow motion. No camera cuts. One continuous shot.
```

</details>

---

## On a 24 GB card (RTX 4090)

Made with the [smaller set for 24 GB cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#smaller-set-for-24-gb-cards) - Kijai's W4A8 checkpoint and the INT4 text encoder - on one RTX 4090 with version 0.5.0, h3 preset (Res Multistep, Simple, 20 steps, CFG 1, Shift 12), no Never OOM. The prompts follow [MiniMax's prompt format](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md). The same scenes with other files are compared in [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory#rtx-4090-24-gb).

### Puppy and soap bubbles

[![A golden retriever puppy chases soap bubbles in a backyard](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-puppy.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-puppy.mp4)

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 640×384 | 124 (5.17 s) | Res Multistep | 20 | 12 | 101 | 84.3 s |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a low tracking shot at a puppy's height frames a golden retriever puppy on a sunny backyard lawn as soap bubbles drift past. The camera tracks the puppy at fast speed as it leaps, snaps at the bubbles and spins around, while two children in the background blow more bubbles and laugh.\n\noverall_soundscape: The children laugh and the puppy barks excitedly over a light breeze and birdsong. Its paws thump and rustle across the grass.\n\nnon_diegetic_music: N/A
```

</details>

### Two friends in a boteco, in Portuguese

[![Two friends in Flamengo and Fluminense shirts laugh and clink beer glasses in a Rio bar](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-boteco.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-boteco.mp4)

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 576×768 | 243 (10.13 s) | Res Multistep | 20 | 12 | 202 | 363.5 s |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames two Brazilian women in their thirties at a small table in a busy boteco in Rio de Janeiro at night, cold beer glasses between them and a football match playing on a TV behind them. The woman with curly hair in a red and black Flamengo shirt, with a warm, lively voice (S1), leans forward laughing and says: <d>[Portuguese] Não acredito que você ainda torce pro Fluminense!</d> The camera pushes in with small amplitude at slow speed as the woman with straight black hair in a maroon, green and white Fluminense shirt, with a low, teasing voice (S2), raises her glass with a smirk and answers: <d>[Portuguese] Pelo menos o meu time sabe jogar bola.</d> Both burst out laughing and clink their glasses.\n\noverall_soundscape: Crowd chatter and clinking glasses fill the bar while the football commentary from the TV plays underneath. The two women laugh loudly and their glasses clink together at the end.\n\nnon_diegetic_music: N/A
```

</details>

### Village festival from a drone

[![A drone glides over a fishing village festival as fireworks burst over the sea](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-festival.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-festival.mp4)

| Model | Size | Frames | Sampler | Steps | Shift | Seed | Time |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| W4A8 + INT4 text encoder | 960×544 | 243 (10.13 s) | Res Multistep | 20 | 12 | 303 | 427.1 s |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, an aerial drone shot glides slowly over a small coastal fishing village during a festival at dusk, colorful boats rocking in the harbor and strings of lights over the narrow streets. The camera trucks right with large amplitude at slow speed, revealing a crowd dancing in the main square while a brass band plays festive music on a small stage. Fireworks then burst over the sea in red, gold and green, reflected in the dark water, as the camera tilts up with small amplitude.\n\noverall_soundscape: The crowd cheers and chatters in the square, waves lap against the moored boats, and fireworks boom and crackle over the sea.\n\nnon_diegetic_music: N/A
```

</details>

### The same scenes in every format

The three scenes above were also generated with the other tested files, same seed, on the same RTX 4090. **Each MP4 plays every format one after another, with its own sound** and its name in the corner. Times, memory and speed per format are in [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory#rtx-4090-24-gb).

| Scene | Preview | Formats in the MP4 |
| :---: | :---: | :--- |
| Puppy | [![The puppy clip with the smallest and the largest file set, stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-puppy.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-puppy.mp4) | W4A8 + INT4 text encoder (top), INT8 + INT4, INT8 + INT8 (bottom), GGUF Q4_K + INT4 |
| Two friends in a boteco | [![The bar scene with the first and the corrected prompt, side by side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-boteco.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-boteco.mp4) | First prompt: W4A8 + INT4 (left), INT8 + INT4. Corrected prompt: W4A8 + INT4 (right), INT8 + INT4, INT8 + INT8, GGUF Q4_K + INT4 |
| Village festival | [![The festival clip with the smallest and the largest file set, stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-festival.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-formats-festival.mp4) | W4A8 + INT4 text encoder (top), INT8 + INT4, INT8 + INT8 (bottom), GGUF Q4_K + INT4 |

- Changing the **checkpoint** (W4A8, INT8, GGUF) changes the clip the most; changing only the **text encoder** (INT8 + INT4 against INT8 + INT8) gives nearly the same picture.
- **The bar scene shows why every person needs their own description.** The first prompt gave the Flamengo shirt to the first woman and only a hairstyle to the second: both came out in Flamengo shirts, with the same curly hair. The corrected prompt, below, gives the second woman "a maroon, green and white Fluminense shirt", and every format then drew the two shirts.

<details>
<summary>The first bar prompt (both women in Flamengo shirts)</summary>

The same as the corrected prompt above, with the second woman described only as "the woman with straight black hair, with a low, teasing voice (S2)".

</details>

## Same scene, six formats

Six prompts, each generated with the same seed in six checkpoint and text encoder combinations, on one NVIDIA A40 with version 0.5.0, h3 preset (Res Multistep, Simple, 20 steps, CFG 1, Shift 12), 124 frames (5.17 s). The preview puts the INT8 checkpoint (left or top) and the W4A8 one (right or bottom) together; **the MP4 plays all six formats one after another, each with its own sound**, with its name in the corner:

1. INT8 checkpoint + INT8 text encoder (the reference)
2. W4A8 (Kijai) + INT8
3. INT4BQ (tsolful) + INT8
4. INT8 + INT4 text encoder (Merserk)
5. INT4BQ + INT4
6. W4A8 + INT4

The verdict per format and the time per step are in [Models](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Models#checkpoints) and [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory#4-bit-formats-on-the-a40). In short: W4A8 matches INT8, the INT4 text encoder is close to lossless, and INT4BQ follows the actions in the prompt less precisely.

### Chef speaking Italian

[![A chef talks in Italian and tosses basil into a pan, the same scene in two formats side by side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-chef.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-chef.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 576×768 | 124 (5.17 s) | Res Multistep | 20 | 12 | 11 |

Speech, steam, a busy kitchen. The INT8 and W4A8 clips came out nearly in sync with each other, and INT4BQ kept good lip sync while changing the shot slightly.

<details>
<summary>Prompt</summary>

```text
A middle-aged Italian chef with flour on his apron stands in a busy restaurant kitchen, looks into the camera and says in Italian with a warm, slightly hoarse voice: "Il segreto è la pazienza, e un po' di burro." He laughs and tosses a handful of fresh basil into a sizzling pan. Steam, clattering pans and kitchen chatter in the background. Handheld documentary look, no music, no subtitles.
```

</details>

### Close-up portrait

[![An elderly woman turns toward the camera and smiles, the same scene in two formats side by side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-portrait.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-portrait.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 576×768 | 124 (5.17 s) | Res Multistep | 20 | 12 | 22 |

Skin, wrinkles, freckles and hair in golden light. Acceptable in every format.

<details>
<summary>Prompt</summary>

```text
Extreme close-up portrait of an elderly woman with deep wrinkles and freckles, silver hair moving in a light breeze, golden hour sunlight on her skin. She slowly turns her head toward the camera, blinks and gives a small, knowing smile. Shallow depth of field, fine skin texture, soft wind and distant birds. No music, no subtitles.
```

</details>

### Skateboard trick

[![A skateboarder in a red hoodie rides down a San Francisco street and lands a kickflip, two formats stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-skate.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-skate.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 640×384 | 124 (5.17 s) | Res Multistep | 20 | 12 | 33 |

Fast motion and a tracking camera. INT4BQ with the INT8 text encoder made him ride toward the camera instead of being tracked; INT4BQ with the INT4 text encoder added a body turn the prompt did not ask for, and still landed it.

<details>
<summary>Prompt</summary>

```text
A skateboarder in a red hoodie races down a steep San Francisco street, carves between parked cars and lands a kickflip over a manhole cover, the camera tracking alongside at speed. Bright midday sun, hard shadows, wheels roaring on asphalt, a passer-by shouts "whoa!". No music, no subtitles.
```

</details>

### Holi colors

[![A crowd throws clouds of colored powder at a Holi festival, two formats stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-festival.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-festival.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 640×384 | 124 (5.17 s) | Res Multistep | 20 | 12 | 44 |

Very saturated colors. INT4BQ with the INT8 text encoder did not throw the powder up. The W4A8 soundtracks came out about 6 LU quieter than INT8.

<details>
<summary>Prompt</summary>

```text
Holi festival in India: a crowd throws clouds of vivid magenta, yellow, cyan and green powder into the air, everyone laughing and dancing, colors drifting slowly across the frame in the sunlight. Very saturated colors, slow-motion feeling, joyful shouting and drums. No subtitles.
```

</details>

### Neon alley at night

[![A woman with a transparent umbrella walks down a rainy Tokyo alley lit by neon signs, two formats stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-rain.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-rain.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 640×384 | 124 (5.17 s) | Res Multistep | 20 | 12 | 55 |

Low light, neon reflections and rain. Acceptable in every format.

<details>
<summary>Prompt</summary>

```text
Night in a narrow Tokyo alley in heavy rain: neon signs in pink and blue reflect on the wet pavement, a woman with a transparent umbrella walks away from the camera and stops under a flickering sign. Low light, film grain, raindrops hitting the umbrella and puddles, a distant train. No music, no subtitles.
```

</details>

### 2D cartoon cat

[![A hand-drawn orange cat chases a paper airplane and ends up wearing a flower pot, two formats stacked](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-cartoon.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/formats-cartoon.mp4)

| Size | Frames | Sampler | Steps | Shift | Seed |
| --- | ---: | --- | ---: | ---: | ---: |
| 640×384 | 124 (5.17 s) | Res Multistep | 20 | 12 | 66 |

A chain of four actions, the hardest prompt of the set. INT4BQ with the INT8 text encoder ended with the cat inside the pot; INT8 with the INT4 text encoder dropped it in the pot and put a second pot on its head; INT4BQ with the INT4 text encoder showed the pot above the cat and lost it; W4A8 with the INT4 text encoder wore the pot as a hat.

<details>
<summary>Prompt</summary>

```text
A 2D hand-drawn cartoon in a bright, flat style: a round orange cat chases a paper airplane across a rooftop, trips, rolls into a flower pot and pops out wearing it as a hat, looking proud. Bold black outlines, simple shapes, playful pizzicato music and cartoon sound effects. No text.
```

</details>

## All clips at a glance

| Clip | Model | Size | Frames | Steps | Time |
| --- | --- | --- | ---: | ---: | ---: |
| [Bus stop](#bus-stop-music-video-style) | Standard + turbo LoRA | 576×1024 | 362 | 8 | 840.8 s |
| [Neon door](#neon-alley-and-painted-door) | Standard | 576×1024 | 362 | 20 | 1628.1 s |
| [Motorcycle](#motorcycle-through-a-synthwave-city) | Standard | 1024×576 | 192 | 12 | 380.6 s |
| [Motorcycle, Sparse Attention](#sparse-attention-integrated) | Standard | 1024×576 | 192 | 12 | 293.7 s |
| [Bicycle, first frame](#bicycle-in-the-park) | Standard | 768×1152 | 73 | 20 | 349.8 s |
| [Bicycle, first frame, turbo](#turbo-lora-from-a-picture) | Standard + turbo LoRA | 768×1152 | 73 | 8 | 170.7 s |
| [Night train, first frame](#night-train) | Standard | 1152×768 | 73 | 20 | 292.4 s |
| [Night train, first frame, turbo](#turbo-lora-from-a-picture) | Standard + turbo LoRA | 1152×768 | 73 | 8 | 155.7 s |
| [Kitchen](#cooking-dinner) | Standard | 1152×768 | 73 | 20 | - |
| [Cafe](#two-friends-in-a-cafe) | Standard | 1152×768 | 73 | 20 | - |
| [Laundromat](#the-laundromat-torrent) | Standard | 448×672 | 158 | 20 | 196.9 s |
| [Radio host](#fasth3-a-radio-host) | FastH3 | 960×544 | 73 | 8 | - |
| [First and last frame](#first-and-last-frame-together) | Standard | 384×576 | 73 | 20 | 72.4 s |
| [Bird](#first-test-a-bird) | Standard | 640×384 | 22 | 20 | 53.5 s |
| [Eros Max, four scenes](#community-checkpoint-h3-eros-max) | Eros Max INT8 | 1152×768 | 73 | 8 | about 140 s each |
| [Eros Max, bus stop](#bus-stop-with-eros-max) | Eros Max INT8 | 576×1024 | 362 | 8 | 777 s |
| [Puppy, RTX 4090](#puppy-and-soap-bubbles) | W4A8 + INT4 text encoder | 640×384 | 124 | 20 | 84.3 s |
| [Boteco, RTX 4090](#two-friends-in-a-boteco-in-portuguese) | W4A8 + INT4 text encoder | 576×768 | 243 | 20 | 363.5 s |
| [Festival, RTX 4090](#village-festival-from-a-drone) | W4A8 + INT4 text encoder | 960×544 | 243 | 20 | 427.1 s |
| [Six scenes, six formats](#same-scene-six-formats) | INT8, W4A8, INT4BQ, INT4 text encoder | 576×768, 640×384 | 124 | 20 | 87-240 s each |

More measurements, including memory, are in [Performance and Memory](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Performance-and-Memory).

Commercial use of H3 outputs needs a commercial license from MiniMax; check the model's license before using clips like these.
