# All generations

Every clip generated while building and testing this extension, from the first test to version 0.7.3: the good ones, the variants that compare formats, samplers and speed options, and the ones that went wrong. Each was made **inside Forge Neo** on RunPod and is the MP4 exactly as Forge saved it, with sound.

Click a thumbnail to open the **MP4 with sound**. The prompt of each scene is under the thumbnails. The captions say the checkpoint (with **TE INT4** when the INT4 text encoder was used instead of INT8), the steps and sampler, the size, the frames and the time of the whole request. The best clips, with their full settings and what we learned from them, are in [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples); what went wrong and how to avoid it is in [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers).

Every session ran on an NVIDIA A40 (48 GB) unless the scene says otherwise. CFG 1 and 24 FPS throughout.

## Scenes

- [A bird sings on a branch](#a-bird-sings-on-a-branch) (7)
- [The laundromat torrent](#the-laundromat-torrent) (21)
- [Motorcycle through a synthwave city](#motorcycle-through-a-synthwave-city) (7)
- [Neon alley and painted door, 15 s](#neon-alley-and-painted-door-15-s) (2)
- [A radio host](#a-radio-host) (15)
- [Bicycle in the park, first frame](#bicycle-in-the-park-first-frame) (7)
- [Night train, first frame](#night-train-first-frame) (4)
- [Cooking dinner](#cooking-dinner) (2)
- [Two friends in a cafe](#two-friends-in-a-cafe) (2)
- [A jogger in the park](#a-jogger-in-the-park) (1)
- [A parcel at the door](#a-parcel-at-the-door) (1)
- [Bus stop, music-video style, 15 s](#bus-stop-music-video-style-15-s) (3)
- [Skatepark 180](#skatepark-180) (5)
- [Golden retriever on the beach](#golden-retriever-on-the-beach) (2)
- [Fisherman on the pier](#fisherman-on-the-pier) (5)
- [Street drummer in the subway](#street-drummer-in-the-subway) (4)
- [Jiraikei fashion in Tokyo (by the author)](#jiraikei-fashion-in-tokyo-by-the-author) (2)
- [Red dress in a black-and-white city (by the author)](#red-dress-in-a-black-and-white-city-by-the-author) (1)
- [Digital Queens, 15 s (by the author)](#digital-queens-15-s-by-the-author) (1)
- [2D cartoon cat](#2d-cartoon-cat) (6)
- [Chef speaking Italian](#chef-speaking-italian) (6)
- [Holi colors](#holi-colors) (6)
- [Close-up portrait](#close-up-portrait) (6)
- [Neon alley in the rain, Tokyo](#neon-alley-in-the-rain-tokyo) (6)
- [Skateboard down a San Francisco street](#skateboard-down-a-san-francisco-street) (6)
- [Two friends in a boteco, in Portuguese](#two-friends-in-a-boteco-in-portuguese) (6)
- [Puppy and soap bubbles](#puppy-and-soap-bubbles) (4)
- [Village festival from a drone](#village-festival-from-a-drone) (4)
- [Reference pictures: a woman in a workshop](#reference-pictures-a-woman-in-a-workshop) (6)
- [Last frame with only 22 frames](#last-frame-with-only-22-frames) (1)
- [Claymation robot](#claymation-robot) (4)
- [Anime: a perfect test score](#anime-a-perfect-test-score) (4)
- [Fox dives into the snow](#fox-dives-into-the-snow) (5)
- [Tent by a mountain lake, first and last frame](#tent-by-a-mountain-lake-first-and-last-frame) (1)
- [Glassblower, last frame](#glassblower-last-frame) (2)
- [Lighthouse keeper, last frame](#lighthouse-keeper-last-frame) (2)
- [Spice stall in Marrakech](#spice-stall-in-marrakech) (2)
- [Banh xeo in Hanoi](#banh-xeo-in-hanoi) (1)
- [Beekeeper in Crete](#beekeeper-in-crete) (1)
- [Tea on a Bosphorus ferry](#tea-on-a-bosphorus-ferry) (2)
- [The wizard on 16 GB](#the-wizard-on-16-gb) (1)
- [A potter in a skin close-up](#a-potter-in-a-skin-close-up) (4)
- [A florist speaking with a guide voice](#a-florist-speaking-with-a-guide-voice) (3)
- [A walk down a ramp: control, inpainting, motion-only swap](#a-walk-down-a-ramp-control-inpainting-motion-only-swap) (3)
- [A K-pop dance with a new character](#a-k-pop-dance-with-a-new-character) (20)
- [Basketball dunks with a new character](#basketball-dunks-with-a-new-character) (4)
- [Spectrum Integrated: fisherman and ferry](#spectrum-integrated-fisherman-and-ferry) (3)

---

### A bird sings on a branch

Session 1, Session 4, Session 5 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started)

|   |   |   |
| :---: | :---: | :---: |
| [![bird-native-euler20](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-bird-native-euler20.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bird.mp4)<br><sub>INT8, 20 steps Euler<br>640×384, 22 frames, 54 s</sub> | [![m1-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m1-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m1-bird.mp4)<br><sub>INT8, 20 steps Euler<br>640×384, 22 frames, 96 s</sub> | [![q-int4-te4-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int4-te4-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-int4-te4-bird.mp4)<br><sub>INT4 ConvRot + TE INT4, 20 steps Res Multistep<br>640×384, 73 frames, 68 s</sub> |
| [![q-int4-te8-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int4-te8-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-bird.mp4)<br><sub>INT4 ConvRot, 20 steps Res Multistep<br>640×384, 73 frames, 78 s</sub> | [![q-int8-te4-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int8-te4-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-int8-te4-bird.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 73 frames, 76 s</sub> | [![q-int8-te8-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int8-te8-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int8-bird.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 73 frames, 129 s</sub> |
| [![q-w4a8-te8-bird](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-w4a8-te8-bird.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-w4a8-te8-bird.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 73 frames, 93 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
A small bird sings on a branch in a quiet garden, natural daylight, clear bird song, no subtitles.
```

</details>

---

### The laundromat torrent

Session 1, Session 2, Session 4, Session 5 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples), [First and Last Frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame)

|   |   |   |
| :---: | :---: | :---: |
| [![laundromat-native-euler32](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-laundromat-native-euler32.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session1-laundromat-native-euler32.mp4)<br><sub>INT8, 32 steps Euler<br>448×672, 158 frames, 245 s</sub> | [![laundromat-native-resms20](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-laundromat-native-resms20.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/laundromat.mp4)<br><sub>INT8, 20 steps Res Multistep<br>448×672, 158 frames, 197 s</sub> | [![laundromat-turbo8-resms](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-laundromat-turbo8-resms.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session1-laundromat-turbo8-resms.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep<br>448×672, 158 frames, 108 s</sub> |
| [![k0-ref](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k0-ref.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k0-ref.mp4)<br><sub>INT8, 20 steps Res Multistep<br>384×576, 73 frames, 60 s</sub> | [![k1-first](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k1-first.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k1-first.mp4)<br><sub>INT8, 20 steps Res Multistep, first frame<br>384×576, 73 frames, 69 s</sub> | [![k2-last](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k2-last.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k2-last.mp4)<br><sub>INT8, 20 steps Res Multistep, last frame<br>384×576, 73 frames, 68 s</sub> |
| [![k3-both](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k3-both.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.mp4)<br><sub>INT8, 20 steps Res Multistep, first + last frame<br>384×576, 73 frames, 72 s</sub> | [![k5-cfg3](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k5-cfg3.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k5-cfg3.mp4)<br><sub>INT8, 20 steps Res Multistep, first + last frame, CFG 3<br>384×576, 73 frames, 112 s</sub> | [![l1-turbo8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-l1-turbo8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-l1-turbo8.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep<br>384×576, 73 frames, 52 s</sub> |
| [![l5-turbo-both](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-l5-turbo-both.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-l5-turbo-both.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, first + last frame<br>384×576, 73 frames, 45 s</sub> | [![m1-laundromat](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m1-laundromat.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m1-laundromat.mp4)<br><sub>INT8, 20 steps Res Multistep<br>448×672, 158 frames, 177 s</sub> | [![m3-laundromat-sparse](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m3-laundromat-sparse.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m3-laundromat-sparse.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention<br>448×672, 158 frames, 151 s</sub> |
| [![m5-laundromat-fly](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m5-laundromat-fly.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m5-laundromat-fly.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA on the fly<br>448×672, 158 frames, 139 s</sub> | [![m5-laundromat-merged](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m5-laundromat-merged.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m5-laundromat-merged.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA merged<br>448×672, 158 frames, 112 s</sub> | [![m5-laundromat-nolora](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m5-laundromat-nolora.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m5-laundromat-nolora.mp4)<br><sub>INT8, 8 steps Res Multistep, no LoRA<br>448×672, 158 frames, 124 s</sub> |
| [![q-int4-te4-laundry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int4-te4-laundry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-int4-te4-laundry.mp4)<br><sub>INT4 ConvRot + TE INT4, 20 steps Res Multistep<br>640×384, 141 frames, 82 s</sub> | [![q-int4-te8-laundry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int4-te8-laundry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int4-laundromat.mp4)<br><sub>INT4 ConvRot, 20 steps Res Multistep<br>640×384, 141 frames, 86 s</sub> | [![q-int8-te4-laundry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int8-te4-laundry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-int8-te4-laundry.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 141 frames, 105 s</sub> |
| [![q-int8-te8-laundry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-int8-te8-laundry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-int8-laundromat.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 141 frames, 119 s</sub> | [![q-w4a8-te8-laundry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-q-w4a8-te8-laundry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-q-w4a8-te8-laundry.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 141 frames, 108 s</sub> | [![v12-v4turbo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-v12-v4turbo.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session1-v12-v4turbo.mp4)<br><sub>INT8, turbo LoRA v4, 8 steps Res Multistep<br>448×672, 158 frames</sub> |

<details>
<summary>Prompt: laundromat-native-euler32, laundromat-native-resms20, k0-ref, k1-first, k2-last, k3-both, m1-laundromat, m3-laundromat-sparse, m5-laundromat-nolora, q-int4-te4-laundry, q-int4-te8-laundry, q-int8-te4-laundry, q-int8-te8-laundry, q-w4a8-te8-laundry</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.

One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays.
```

</details>

<details>
<summary>Prompt: laundromat-turbo8-resms, l1-turbo8, l5-turbo-both, m5-laundromat-fly, m5-laundromat-merged</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.

One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: k5-cfg3</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.

One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays.
Negative prompt: blurry, distorted, static, subtitles, text
```

</details>

<details>
<summary>Prompt: v12-v4turbo</summary>

```text
A scene in a laundromat. One of the washing machines bursts open and an endless torrent gushes out of it. Along with the water come out clothes, then fish, then a swimming dog, and finally a seal.

One continuous shot with a steady wide view of the washing machine and the flooded laundromat floor. The absurd sequence is clearly visible in order: the machine bursts open, water and clothes gush out, then fish, then a dog swimming with its head above the water, and finally a seal. The seal is visible by 5.5 seconds; the torrent continues through the end. Realistic water splashes, wet textures, believable animal motion, cinematic lighting. Natural sound of the washing machine, the burst, rushing water and splashes. No dialogue, music, subtitles or text overlays. <lora:minimax_h3_turbo_v4_step600_ema_pruned_comfyui:1>
```

</details>

---

### Motorcycle through a synthwave city

Session 1, Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples), [Speed Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![moto-euler12](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-moto-euler12.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-8s.mp4)<br><sub>INT8, 12 steps Euler<br>1024×576, 192 frames, 381 s</sub> | [![m3-moto-sparse](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m3-moto-sparse.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m3-moto-sparse.mp4)<br><sub>INT8, 12 steps Euler, Sparse Attention<br>1024×576, 192 frames, 277 s</sub> | [![m4-fast-moto-dense](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m4-fast-moto-dense.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m4-fast-moto-dense.mp4)<br><sub>FastH3, 8 steps Res Multistep<br>1024×576, 192 frames, 295 s</sub> |
| [![m4-fast-moto-vsa](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m4-fast-moto-vsa.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m4-fast-moto-vsa.mp4)<br><sub>FastH3, 8 steps Res Multistep, FastH3 VSA<br>1024×576, 192 frames, 218 s</sub> | [![m8-moto-s30-x256](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m8-moto-s30-x256.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m8-moto-s30-x256.mp4)<br><sub>INT8, 12 steps Euler, Sparse Attention from 30%<br>1024×576, 192 frames, 296 s</sub> | [![m8-moto-s50-x256](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m8-moto-s50-x256.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m8-moto-s50-x256.mp4)<br><sub>INT8, 12 steps Euler, Sparse Attention from 50%<br>1024×576, 192 frames, 312 s</sub> |
| [![y19-sparse-moto](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-y19-sparse-moto.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/motorcycle-sparse-attention.mp4)<br><sub>INT8, 12 steps Euler, Sparse Attention<br>1024×576, 192 frames</sub> |   |   |

<details>
<summary>Prompt: moto-euler12, y19-sparse-moto</summary>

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

<details>
<summary>Prompt: m3-moto-sparse, m4-fast-moto-dense, m4-fast-moto-vsa, m8-moto-s30-x256, m8-moto-s50-x256</summary>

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

### Neon alley and painted door, 15 s

Session 1 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![neon-turbo12-resms](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-neon-turbo12-resms.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session1-neon-turbo12-resms.mp4)<br><sub>INT8, turbo LoRA, 12 steps Res Multistep<br>576×1024, 362 frames, 1073 s</sub> | [![w15-neon-base20](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session1-w15-neon-base20.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/neon-door-15s.mp4)<br><sub>INT8, 20 steps Res Multistep<br>576×1024, 362 frames, 1628 s</sub> |   |

<details>
<summary>Prompt: neon-turbo12-resms</summary>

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


Fifteen-second vertical 9:16 film. Keep the same woman, hairstyle, clothes and bag throughout. Narrative pacing: seconds 0-3, the neon alley chase; 3-4, she reaches the dead-end wall and glances back; 4-8, she retrieves the spray can and rapidly draws the full-size door; 8-10, the glowing painted door becomes solid and opens onto the giant dark flowers; 10-12, she gives her knowing smile and steps through; 12-15, the door closes, becomes flat paint again, and the pursuers stop in disbelief. The final image clearly shows the pursuers facing the flat painted door. Synchronized natural sound: boots splashing in puddles, urgent footsteps, controlled hard breathing, spray-can rattle and hiss, a subtle magical shimmering whoosh, cool wind rustling giant flower petals, and a final door slam. No dialogue, subtitles, text overlays or music. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: w15-neon-base20</summary>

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

---

### A radio host

Session 2, Session 3, Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![c2-base-544](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-c2-base-544.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-c2-base-544.mp4)<br><sub>INT8, 20 steps Res Multistep<br>960×544, 73 frames</sub> | [![c3-turbo-544-auto](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-c3-turbo-544-auto.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-c3-turbo-544-auto.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep<br>960×544, 73 frames</sub> | [![c5-turbo-544-fly-euler](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-c5-turbo-544-fly-euler.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-c5-turbo-544-fly-euler.mp4)<br><sub>INT8, turbo LoRA, 8 steps Euler, LoRA on the fly<br>960×544, 73 frames</sub> |
| [![d1-fly-544](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-d1-fly-544.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-d1-fly-544.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA on the fly<br>960×544, 73 frames</sub> | [![d2-fly-544-euler](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-d2-fly-544-euler.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-d2-fly-544-euler.mp4)<br><sub>INT8, turbo LoRA, 8 steps Euler, LoRA on the fly<br>960×544, 73 frames</sub> | [![d3-fly-544-12](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-d3-fly-544-12.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-d3-fly-544-12.mp4)<br><sub>INT8, turbo LoRA, 12 steps Res Multistep, LoRA on the fly<br>960×544, 73 frames</sub> |
| [![s0-speech20](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-s0-speech20.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-s0-speech20.mp4)<br><sub>INT8, 20 steps Res Multistep<br>576×384, 73 frames, 57 s</sub> | [![s1-speech8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-s1-speech8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-s1-speech8.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep<br>576×384, 73 frames, 48 s</sub> | [![s2-speech12](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-s2-speech12.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-s2-speech12.mp4)<br><sub>INT8, turbo LoRA, 12 steps Res Multistep<br>576×384, 73 frames, 41 s</sub> |
| [![f1-fast-speech-544](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-f1-fast-speech-544.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/radio-host-fasth3.mp4)<br><sub>FastH3, 8 steps Res Multistep<br>960×544, 73 frames</sub> | [![g1-eros8-speech](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g1-eros8-speech.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g1-eros8-speech.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>960×544, 73 frames</sub> | [![g4-eros8-speech-lcm](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g4-eros8-speech-lcm.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g4-eros8-speech-lcm.mp4)<br><sub>Eros Max INT8, 8 steps LCM, LCM sampler test<br>960×544, 73 frames</sub> |
| [![g5-erosw4-speech](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g5-erosw4-speech.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g5-erosw4-speech.mp4)<br><sub>Eros Max FP8, 8 steps Res Multistep<br>960×544, 73 frames</sub> | [![m2-speech-a6](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m2-speech-a6.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m2-speech-a6.mp4)<br><sub>INT8, 20 steps Res Multistep, audio shift 6<br>960×544, 73 frames, 121 s</sub> | [![m4-fast-speech-vsa](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-m4-fast-speech-vsa.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-m4-fast-speech-vsa.mp4)<br><sub>FastH3, 8 steps Res Multistep, FastH3 VSA<br>960×544, 73 frames, 61 s</sub> |

<details>
<summary>Prompt: c2-base-544, s0-speech20, f1-fast-speech-544, g1-eros8-speech, g4-eros8-speech-lcm, g5-erosw4-speech, m2-speech-a6, m4-fast-speech-vsa</summary>

```text
A middle-aged radio host sits in a warm, dimly lit studio, leans toward the microphone and says clearly: "Good evening, and welcome to the late show." He smiles. Close-up, soft studio light. Only his voice and the quiet hum of the room. No music, no subtitles.
```

</details>

<details>
<summary>Prompt: c3-turbo-544-auto, c5-turbo-544-fly-euler, d1-fly-544, d2-fly-544-euler, d3-fly-544-12, s1-speech8, s2-speech12</summary>

```text
A middle-aged radio host sits in a warm, dimly lit studio, leans toward the microphone and says clearly: "Good evening, and welcome to the late show." He smiles. Close-up, soft studio light. Only his voice and the quiet hum of the room. No music, no subtitles. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Bicycle in the park, first frame

Session 2, Session 3, Session 14 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples), [Speed Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![gg-bike](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session14-gg-bike.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session14-gg-bike.mp4)<br><sub>INT8 + TE GGUF Q2_K_M, 20 steps Res Multistep, first frame<br>768×1152, 73 frames, 238 s</sub> | [![k4-bike](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k4-bike.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k4-bike.mp4)<br><sub>INT8, 20 steps Res Multistep, first frame<br>384×576, 73 frames, 68 s</sub> | [![e1-bike-768](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-e1-bike-768.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame.mp4)<br><sub>INT8, 20 steps Res Multistep, first frame<br>768×1152, 73 frames</sub> |
| [![e3-bike-768-turbo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-e3-bike-768-turbo.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bike-first-frame-turbo.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, first frame<br>768×1152, 73 frames</sub> | [![f2-fast-bike-768](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-f2-fast-bike-768.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-f2-fast-bike-768.mp4)<br><sub>FastH3, 8 steps Res Multistep, first frame<br>768×1152, 73 frames</sub> | [![g2-eros8-bike](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g2-eros8-bike.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g2-eros8-bike.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep, first frame<br>768×1152, 73 frames</sub> |
| [![g6-erosw4-bike](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g6-erosw4-bike.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g6-erosw4-bike.mp4)<br><sub>Eros Max FP8, 8 steps Res Multistep, first frame<br>768×1152, 73 frames</sub> |   |   |

<details>
<summary>Prompt: gg-bike, k4-bike, e1-bike-768, f2-fast-bike-768, g2-eros8-bike, g6-erosw4-bike</summary>

```text
A young woman rides her bicycle along a sunlit park path toward the camera, her hair moving in the wind and the flowers in the basket swaying. The camera slowly moves back in front of her. Sound of the bicycle chain, birds singing, a light breeze and her soft laugh. No music, no subtitles.
```

</details>

<details>
<summary>Prompt: e3-bike-768-turbo</summary>

```text
A young woman rides her bicycle along a sunlit park path toward the camera, her hair moving in the wind and the flowers in the basket swaying. The camera slowly moves back in front of her. Sound of the bicycle chain, birds singing, a light breeze and her soft laugh. No music, no subtitles. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Night train, first frame

Session 2, Session 3 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples), [Speed Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![k4b-train](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session2-k4b-train.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session2-k4b-train.mp4)<br><sub>INT8, 20 steps Res Multistep, first frame<br>576×384, 73 frames, 66 s</sub> | [![e2-train-768](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-e2-train-768.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.mp4)<br><sub>INT8, 20 steps Res Multistep, first frame<br>1152×768, 73 frames</sub> | [![e4-train-768-turbo](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-e4-train-768-turbo.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame-turbo.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, first frame<br>1152×768, 73 frames</sub> |
| [![g3-eros8-train](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-g3-eros8-train.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session3-g3-eros8-train.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep, first frame<br>1152×768, 73 frames</sub> |   |   |

<details>
<summary>Prompt: k4b-train, e2-train-768, g3-eros8-train</summary>

```text
A young woman sits by the window of a train at night as rain streaks down the glass and city lights slide past outside. She slowly lifts her head and looks out of the window. Sound of the train on the rails, rain against the window and a muffled station announcement. No music, no subtitles.
```

</details>

<details>
<summary>Prompt: e4-train-768-turbo</summary>

```text
A young woman sits by the window of a train at night as rain streaks down the glass and city lights slide past outside. She slowly lifts her head and looks out of the window. Sound of the train on the rails, rain against the window and a muffled station announcement. No music, no subtitles. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Cooking dinner

Session 3 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h1-eros-kitchen](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h1-eros-kitchen.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-kitchen.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>1152×768, 73 frames</sub> | [![h5-std-kitchen](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h5-std-kitchen.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/kitchen-speech.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1152×768, 73 frames</sub> |   |

<details>
<summary>Prompt</summary>

```text
A woman in her thirties cooks dinner in a small, warm home kitchen in the evening. She chops carrots on a wooden board, tastes the sauce from a wooden spoon, turns to someone off camera and says with a smile: "This needs a little more salt." Sound of the knife on the board, the pan sizzling and the extractor fan humming. Natural light from the window, handheld camera. No music, no subtitles.
```

</details>

---

### Two friends in a cafe

Session 3 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h2-eros-cafe](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h2-eros-cafe.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-cafe.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>1152×768, 73 frames</sub> | [![h6-std-cafe](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h6-std-cafe.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/cafe-dialogue.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1152×768, 73 frames</sub> |   |

<details>
<summary>Prompt</summary>

```text
Two women friends in their twenties sit at a small table in a busy neighborhood cafe. One leans forward, excited, and says: "You won't believe what happened today." The other laughs and covers her mouth. Sound of cups and saucers, the espresso machine and quiet chatter around them. Soft daylight, medium shot. No music, no subtitles.
```

</details>

---

### A jogger in the park

Session 3 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h3-eros-park](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h3-eros-park.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-park.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>1152×768, 73 frames</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
Early morning in a city park. A man in his forties jogs along a gravel path toward the camera, breathing steadily, wearing a gray hoodie. Mist over the grass, low sun behind the trees. Sound of his footsteps on the gravel, his breathing, birds and a dog barking in the distance. Tracking shot. No music, no subtitles.
```

</details>

---

### A parcel at the door

Session 3 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h4-eros-door](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-h4-eros-door.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-door.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>1152×768, 73 frames</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
A delivery driver in a brown uniform walks up to the front door of a suburban house holding a cardboard box, rings the doorbell, smiles when the door opens and says: "Package for you!" Sound of the doorbell, a car passing on the street and birds. Afternoon light, eye-level shot. No music, no subtitles.
```

</details>

---

### Bus stop, music-video style, 15 s

Session 3, Session 12 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![i2-bus-eros](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-i2-bus-eros.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/eros-bus-stop-15s.mp4)<br><sub>Eros Max INT8, 8 steps Res Multistep<br>576×1024, 362 frames</sub> | [![i3-bus-std-turbo-fly](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session3-i3-bus-std-turbo-fly.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/bus-stop-15s.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA on the fly<br>576×1024, 362 frames</sub> | [![new-bus](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session12-new-bus.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session12-new-bus.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep<br>576×1024, 362 frames, 655 s</sub> |

<details>
<summary>Prompt: i2-bus-eros</summary>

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
A hyper-fast, aggressive electronic or breakbeat track with a heavy, distorted bassline drives the editing. The beat drops and snare hits are perfectly synchronized with the whip pans, crash zooms, and radial blur transitions, amplifying the chaotic, high-energy visual rhythm.
```

</details>

<details>
<summary>Prompt: i3-bus-std-turbo-fly, new-bus</summary>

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
A hyper-fast, aggressive electronic or breakbeat track with a heavy, distorted bassline drives the editing. The beat drops and snare hits are perfectly synchronized with the whip pans, crash zooms, and radial blur transitions, amplifying the chaotic, high-energy visual rhythm. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Skatepark 180

Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![n1-skate-dense](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n1-skate-dense.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/skatepark-180.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1024×576, 124 frames, 325 s</sub> | [![n1-skate-s30](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n1-skate-s30.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n1-skate-s30.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention from 30%<br>1024×576, 124 frames, 219 s</sub> | [![n1-skate-sparse](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n1-skate-sparse.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n1-skate-sparse.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention<br>1024×576, 124 frames, 215 s</sub> |
| [![n5-skate-s50](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n5-skate-s50.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n5-skate-s50.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention from 50%<br>1024×576, 124 frames, 286 s</sub> | [![n5-skate-tau08](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n5-skate-tau08.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n5-skate-tau08.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention, tau 0.8<br>1024×576, 124 frames, 236 s</sub> |   |

<details>
<summary>Prompt</summary>

```text
A young skateboarder rolls across a sunny concrete skatepark toward a low ramp, pops an ollie and spins a full 180 degrees in the air, landing backwards and rolling away from the camera. The camera tracks him at waist height. Sound of the urethane wheels on concrete, the snap of the tail, the landing clack and a light echo off the bowl. No music, no subtitles.
```

</details>

---

### Golden retriever on the beach

Session 4 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers)

|   |   |   |
| :---: | :---: | :---: |
| [![n2-dog-dense](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n2-dog-dense.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dog.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1024×576, 124 frames, 303 s</sub> | [![n2-dog-s30](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n2-dog-s30.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n2-dog-s30.mp4)<br><sub>INT8, 20 steps Res Multistep, Sparse Attention from 30%<br>1024×576, 124 frames, 218 s</sub> |   |

<details>
<summary>Prompt</summary>

```text
A golden retriever runs along the edge of the surf on a wide beach at sunset, splashing through shallow water, then turns around in a wide arc and races back toward the camera with its ears flapping. Low tracking shot. Sound of the waves, paws splashing, panting and one happy bark. No music, no subtitles.
```

</details>

---

### Fisherman on the pier

Session 4, Session 12, Session 14 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![gg-fisher-upscaled](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session14-gg-fisher-upscaled.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session14-gg-fisher-upscaled.mp4)<br><sub>INT8 + TE GGUF Q2_K_M, 20 steps Res Multistep, upscaled 2x with ESRGAN<br>2304×1536, 73 frames</sub> | [![gg-fisher](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session14-gg-fisher.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session14-gg-fisher.mp4)<br><sub>INT8 + TE GGUF Q2_K_M, 20 steps Res Multistep<br>1152×768, 73 frames, 587 s</sub> | [![n3-fisher-fast-vsa](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n3-fisher-fast-vsa.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/fisherman-fasth3.mp4)<br><sub>FastH3, 8 steps Res Multistep, FastH3 VSA<br>1152×768, 73 frames, 147 s</sub> |
| [![n3-fisher-std](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n3-fisher-std.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/fisherman-standard.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1152×768, 73 frames, 257 s</sub> | [![new-warmup](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session12-new-warmup.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session12-new-warmup.mp4)<br><sub>INT8, 4 steps Res Multistep<br>448×256, 22 frames, 15 s</sub> |   |

<details>
<summary>Prompt</summary>

```text
An old fisherman with a white beard sits on a weathered wooden pier mending a fishing net. He looks up toward the camera, smiles and says in a gravelly voice: "The sea always gives back what it takes." Seagulls cry overhead, the wood creaks and small waves lap against the posts. Golden afternoon light, close-up. No music, no subtitles.
```

</details>

---

### Street drummer in the subway

Session 4 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![n4-drum-fly-forge](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n4-drum-fly-forge.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n4-drum-fly-forge.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA on the fly (Forge's path)<br>960×544, 124 frames, 186 s</sub> | [![n4-drum-fly](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n4-drum-fly.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n4-drum-fly.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA on the fly<br>960×544, 124 frames, 176 s</sub> | [![n4-drum-merged](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n4-drum-merged.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n4-drum-merged.mp4)<br><sub>INT8, turbo LoRA, 8 steps Res Multistep, LoRA merged<br>960×544, 124 frames, 169 s</sub> |
| [![n6-drum-std-train](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-n6-drum-std-train.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session4-n6-drum-std-train.mp4)<br><sub>INT8, 20 steps Res Multistep, train arriving<br>960×544, 124 frames, 274 s</sub> |   |   |

<details>
<summary>Prompt: n4-drum-fly-forge, n4-drum-fly, n4-drum-merged</summary>

```text
A street drummer sits on an upturned bucket in a tiled subway station and plays a fast, upbeat rhythm on plastic buckets and a cymbal, twirling one drumstick between beats while commuters walk past. Medium shot, warm fluorescent light. Sound of the drumming with a strong echo off the tiles, footsteps and a train arriving in the background. No subtitles. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: n6-drum-std-train</summary>

```text
A street drummer sits on an upturned bucket in a tiled subway station and plays a fast, upbeat rhythm on plastic buckets and a cymbal, twirling one drumstick between beats while commuters walk past. Medium shot, warm fluorescent light. Sound of the drumming with a strong echo off the tiles and footsteps on the platform. At 3 seconds a subway train pulls into the station right behind him with a loud, long screech of brakes and a rush of wind, its headlights sweeping across the platform, and the drummer keeps playing over the noise. No subtitles.
```

</details>

---

### Jiraikei fashion in Tokyo (by the author)

Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h3-2146798990-502dd6772935](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-h3-2146798990-502dd6772935.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-5s.mp4)<br><sub>FastH3, 20 steps Res Multistep<br>576×768, 124 frames</sub> | [![h3-3088296760-6263f9cfa33a](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-h3-3088296760-6263f9cfa33a.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/jiraikei-tokyo-9s.mp4)<br><sub>FastH3, 20 steps Res Multistep<br>640×832, 226 frames</sub> |   |

<details>
<summary>Prompt</summary>

```text
a quarter view of a full body shot of a cute Japanese woman of her 21s, she is wearing a pink tight puff short sleeve Jiraikei shirt, the shirt is decorated with rich and varied black frills, black pleated layered ultra-mini suspender skirt decorated with pink frill borders, black over knee socks, black platform shoes, fancy cross body bag, she has detailed face, beautiful eyes, detail eyes, long eyelashes, double eyelids, beautiful pink lips, heavy makeup, porcelain skin, short and thick legs, black long hair, earrings, necklace, skinny body, large , she is standing back against a low stone wall at the edge of a crowded sidewalk surrounding a park in the bustling heart of Tokyo at night, she is watching her mobile with a gloomy face, the background consists of a stone wall stretching behind her and a row of 5 women in various cute fashions standing at the same intervals along the wall next to her while watching their mobiles, moody lighting, cinematic lighting, cinematic composition, masterpiece, photo realistic,8k,ultra-detailed, quarter view from above
```

</details>

---

### Red dress in a black-and-white city (by the author)

Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![h3-2818957432-1cdf7f53b380](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-h3-2818957432-1cdf7f53b380.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/red-dress-9s.mp4)<br><sub>Eros Max, 20 steps Res Multistep<br>576×832, 209 frames</sub> |   |   |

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

### Digital Queens, 15 s (by the author)

Session 4 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![p2-idols](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session4-p2-idols.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/digital-queens-15s.mp4)<br><sub>INT8, 20 steps Res Multistep, first + last frame<br>576×768, 362 frames, 1086 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
One continuous shot with no cuts, on a single stage at night: two South Korean female pop artists of the group Digital Queens stand side by side in front of the same warm city lights blurred into bokeh, under the same soft cinematic stage lighting, ultra realistic.
A hard-hitting K-pop trap beat at 160 BPM with a heavy, booming 808 bass and crisp hi-hats starts at the very first second and plays continuously for the whole 15 seconds, mixed just below the voices so every word stays clear.
0-6 seconds: Close on the first artist, long straight black hair, sparkling pink sequined dress and a small silver necklace, elegant and warm. She looks into the camera, smiles and introduces the group and herself in Korean in a soft, polite voice: "안녕하세요, 저희는 디지털 퀸즈예요! 저는 김서연입니다." She makes a small finger-heart gesture near her face.
6-8 seconds: Without cutting, the camera slides sideways along the same stage; for a moment both artists are in the frame together, side by side under the same lights, then the camera settles on the second artist.
8-15 seconds: The second artist, short messy platinum blonde hair, smoky eye makeup, black leather jacket off the shoulders, straps, a studded choker and silver chains, rebellious and defiant, looks up at the camera with a smirk and says in Korean in a confident, casual voice: "그리고 난 박민지. 디지털 퀸즈, 잘 부탁해!" She ends with a playful defiant gesture and sticks out her tongue.
No subtitles, no text.
```

</details>

---

### 2D cartoon cat

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-cartoon-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>640×384, 124 frames, 93 s</sub> | [![r-cartoon-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 87 s</sub> | [![r-cartoon-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 124 frames, 103 s</sub> |
| [![r-cartoon-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 87 s</sub> | [![r-cartoon-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 124 frames, 90 s</sub> | [![r-cartoon-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-cartoon-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-cartoon-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 87 s</sub> |

<details>
<summary>Prompt</summary>

```text
A 2D hand-drawn cartoon in a bright, flat style: a round orange cat chases a paper airplane across a rooftop, trips, rolls into a flower pot and pops out wearing it as a hat, looking proud. Bold black outlines, simple shapes, playful pizzicato music and cartoon sound effects. No text.
```

</details>

---

### Chef speaking Italian

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-chef-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>576×768, 124 frames, 235 s</sub> | [![r-chef-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 217 s</sub> | [![r-chef-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>576×768, 124 frames, 240 s</sub> |
| [![r-chef-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 216 s</sub> | [![r-chef-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>576×768, 124 frames, 226 s</sub> | [![r-chef-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-chef-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-chef-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 212 s</sub> |

<details>
<summary>Prompt</summary>

```text
A middle-aged Italian chef with flour on his apron stands in a busy restaurant kitchen, looks into the camera and says in Italian with a warm, slightly hoarse voice: "Il segreto è la pazienza, e un po' di burro." He laughs and tosses a handful of fresh basil into a sizzling pan. Steam, clattering pans and kitchen chatter in the background. Handheld documentary look, no music, no subtitles.
```

</details>

---

### Holi colors

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-festival-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>640×384, 124 frames, 94 s</sub> | [![r-festival-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 89 s</sub> | [![r-festival-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 124 frames, 105 s</sub> |
| [![r-festival-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 88 s</sub> | [![r-festival-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 124 frames, 91 s</sub> | [![r-festival-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-festival-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-festival-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 88 s</sub> |

<details>
<summary>Prompt</summary>

```text
Holi festival in India: a crowd throws clouds of vivid magenta, yellow, cyan and green powder into the air, everyone laughing and dancing, colors drifting slowly across the frame in the sunlight. Very saturated colors, slow-motion feeling, joyful shouting and drums. No subtitles.
```

</details>

---

### Close-up portrait

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-portrait-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>576×768, 124 frames, 197 s</sub> | [![r-portrait-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 188 s</sub> | [![r-portrait-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>576×768, 124 frames, 205 s</sub> |
| [![r-portrait-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 189 s</sub> | [![r-portrait-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>576×768, 124 frames, 195 s</sub> | [![r-portrait-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-portrait-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-portrait-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>576×768, 124 frames, 188 s</sub> |

<details>
<summary>Prompt</summary>

```text
Extreme close-up portrait of an elderly woman with deep wrinkles and freckles, silver hair moving in a light breeze, golden hour sunlight on her skin. She slowly turns her head toward the camera, blinks and gives a small, knowing smile. Shallow depth of field, fine skin texture, soft wind and distant birds. No music, no subtitles.
```

</details>

---

### Neon alley in the rain, Tokyo

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-rain-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>640×384, 124 frames, 93 s</sub> | [![r-rain-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 87 s</sub> | [![r-rain-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 124 frames, 104 s</sub> |
| [![r-rain-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 86 s</sub> | [![r-rain-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 124 frames, 90 s</sub> | [![r-rain-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-rain-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-rain-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 86 s</sub> |

<details>
<summary>Prompt</summary>

```text
Night in a narrow Tokyo alley in heavy rain: neon signs in pink and blue reflect on the wet pavement, a woman with a transparent umbrella walks away from the camera and stops under a flickering sign. Low light, film grain, raindrops hitting the umbrella and puddles, a distant train. No music, no subtitles.
```

</details>

---

### Skateboard down a San Francisco street

Session 5 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![r-skate-bq](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-bq.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-bq.mp4)<br><sub>INT4BQ, 20 steps Res Multistep<br>640×384, 124 frames, 95 s</sub> | [![r-skate-bqte4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-bqte4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-bqte4.mp4)<br><sub>INT4BQ + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 88 s</sub> | [![r-skate-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-int8.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 124 frames, 106 s</sub> |
| [![r-skate-int8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-int8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-int8te4.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 88 s</sub> | [![r-skate-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-w4a8.mp4)<br><sub>W4A8, 20 steps Res Multistep<br>640×384, 124 frames, 91 s</sub> | [![r-skate-w4a8te4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session5-r-skate-w4a8te4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session5-r-skate-w4a8te4.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 87 s</sub> |

<details>
<summary>Prompt</summary>

```text
A skateboarder in a red hoodie races down a steep San Francisco street, carves between parked cars and lands a kickflip over a manhole cover, the camera tracking alongside at speed. Bright midday sun, hard shadows, wheels roaring on asphalt, a passer-by shouts "whoa!". No music, no subtitles.
```

</details>

---

### Two friends in a boteco, in Portuguese

Session 6 · RTX 4090 (24 GB) · Shown on [Format Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Format-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![v-boteco-eco](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco-eco.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-boteco-eco.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>576×768, 243 frames, 334 s</sub> | [![v-boteco-full](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco-full.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-boteco-full.mp4)<br><sub>INT8, 20 steps Res Multistep<br>576×768, 243 frames, 408 s</sub> | [![v-boteco-gguf](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco-gguf.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-boteco-gguf.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep<br>576×768, 243 frames, 443 s</sub> |
| [![v-boteco-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-boteco-int8.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>576×768, 243 frames, 419 s</sub> | [![v-boteco2-eco](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco2-eco.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-boteco.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>576×768, 243 frames, 364 s</sub> | [![v-boteco2-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-boteco2-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-boteco2-int8.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>576×768, 243 frames, 380 s</sub> |

<details>
<summary>Prompt: v-boteco-eco, v-boteco-int8</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames two Brazilian women in their thirties at a small table in a busy boteco in Rio de Janeiro at night, cold beer glasses between them and a football match playing on a TV behind them. The woman with curly hair in a red and black Flamengo shirt, with a warm, lively voice (S1), leans forward laughing and says: <d>[Portuguese] Não acredito que você ainda torce pro Fluminense!</d> The camera pushes in with small amplitude at slow speed as the woman with straight black hair, with a low, teasing voice (S2), raises her glass with a smirk and answers: <d>[Portuguese] Pelo menos o meu time sabe jogar bola.</d> Both burst out laughing and clink their glasses.

overall_soundscape: Crowd chatter and clinking glasses fill the bar while the football commentary from the TV plays underneath. The two women laugh loudly and their glasses clink together at the end.

non_diegetic_music: N/A
```

</details>

<details>
<summary>Prompt: v-boteco-full, v-boteco-gguf, v-boteco2-eco, v-boteco2-int8</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames two Brazilian women in their thirties at a small table in a busy boteco in Rio de Janeiro at night, cold beer glasses between them and a football match playing on a TV behind them. The woman with curly hair in a red and black Flamengo shirt, with a warm, lively voice (S1), leans forward laughing and says: <d>[Portuguese] Não acredito que você ainda torce pro Fluminense!</d> The camera pushes in with small amplitude at slow speed as the woman with straight black hair in a maroon, green and white Fluminense shirt, with a low, teasing voice (S2), raises her glass with a smirk and answers: <d>[Portuguese] Pelo menos o meu time sabe jogar bola.</d> Both burst out laughing and clink their glasses.

overall_soundscape: Crowd chatter and clinking glasses fill the bar while the football commentary from the TV plays underneath. The two women laugh loudly and their glasses clink together at the end.

non_diegetic_music: N/A
```

</details>

---

### Puppy and soap bubbles

Session 6 · RTX 4090 (24 GB) · Shown on [Format Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Format-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![v-dog-eco](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-dog-eco.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-puppy.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 84 s</sub> | [![v-dog-full](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-dog-full.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-dog-full.mp4)<br><sub>INT8, 20 steps Res Multistep<br>640×384, 124 frames, 116 s</sub> | [![v-dog-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-dog-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-dog-int8.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 120 s</sub> |
| [![v-dog2-gguf](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-dog2-gguf.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-dog2-gguf.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 121 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a low tracking shot at a puppy's height frames a golden retriever puppy on a sunny backyard lawn as soap bubbles drift past. The camera tracks the puppy at fast speed as it leaps, snaps at the bubbles and spins around, while two children in the background blow more bubbles and laugh.

overall_soundscape: The children laugh and the puppy barks excitedly over a light breeze and birdsong. Its paws thump and rustle across the grass.

non_diegetic_music: N/A
```

</details>

---

### Village festival from a drone

Session 6 · RTX 4090 (24 GB) · Shown on [Format Comparisons](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Format-Comparisons)

|   |   |   |
| :---: | :---: | :---: |
| [![v-festa-eco](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-festa-eco.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx4090-festival.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>960×544, 243 frames, 427 s</sub> | [![v-festa-full](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-festa-full.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-festa-full.mp4)<br><sub>INT8, 20 steps Res Multistep<br>960×544, 243 frames, 524 s</sub> | [![v-festa-gguf](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-festa-gguf.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-festa-gguf.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep<br>960×544, 243 frames, 558 s</sub> |
| [![v-festa-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session6-v-festa-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session6-v-festa-int8.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep<br>960×544, 243 frames, 525 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, an aerial drone shot glides slowly over a small coastal fishing village during a festival at dusk, colorful boats rocking in the harbor and strings of lights over the narrow streets. The camera trucks right with large amplitude at slow speed, revealing a crowd dancing in the main square while a brass band plays festive music on a small stage. Fireworks then burst over the sea in red, gold and green, reflected in the dark water, as the camera tilts up with small amplitude.

overall_soundscape: The crowd cheers and chatters in the square, waves lap against the moored boats, and fireworks boom and crackle over the sea.

non_diegetic_music: N/A
```

</details>

---

### Reference pictures: a woman in a workshop

Session 7 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Reference Pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures)

|   |   |   |
| :---: | :---: | :---: |
| [![r1-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r1-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-one-picture.mp4)<br><sub>Ref2VA W4A8 + TE INT4, 20 steps Res Multistep, 1 pictures<br>960×544, 124 frames, 312 s</sub> | [![r3-int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r3-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-r3-int8.mp4)<br><sub>Ref2VA INT8 + TE INT4, 20 steps Res Multistep, 3 pictures<br>960×544, 124 frames, 355 s</sub> | [![r3-norefs](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r3-norefs.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-r3-norefs.mp4)<br><sub>Ref2VA W4A8 + TE INT4, 20 steps Res Multistep, no pictures<br>960×544, 124 frames, 252 s</sub> |
| [![r3-turbo4](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r3-turbo4.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-ref2va-turbo4.mp4)<br><sub>Ref2VA W4A8 + TE INT4, ref2v turbo LoRA, 4 steps Res Multistep, 3 pictures<br>960×544, 124 frames, 143 s</sub> | [![r3-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r3-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-three-pictures.mp4)<br><sub>Ref2VA W4A8 + TE INT4, 20 steps Res Multistep, 3 pictures<br>960×544, 124 frames, 298 s</sub> | [![r9-w4a8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-r9-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/ref2va-nine-pictures.mp4)<br><sub>Ref2VA W4A8 + TE INT4, 20 steps Res Multistep, 9 pictures<br>960×544, 141 frames, 539 s</sub> |

<details>
<summary>Prompt: r1-w4a8</summary>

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

<details>
<summary>Prompt: r3-int8, r3-norefs, r3-w4a8</summary>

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

<details>
<summary>Prompt: r3-turbo4</summary>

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
A delicate celesta and soft pizzicato strings enter as the watch starts ticking, light and wondering, and settle on a warm held chord when she closes the lid. <lora:minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: r9-w4a8</summary>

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

---

### Last frame with only 22 frames

Session 7 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers)

|   |   |   |
| :---: | :---: | :---: |
| [![e-fl2va-gallery](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-e-fl2va-gallery.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-22-frames.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, last frame<br>640×384, 22 frames, 50 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
A slow push-in through a cozy watchmaker's workshop, clocks ticking.
```

</details>

---

### Claymation robot

Session 7 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![s7-claybot-base](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-claybot-base.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-claybot-base.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>640×384, 124 frames, 89 s</sub> | [![s7-claybot-ck](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-claybot-ck.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-claybot-ck.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, ck attention<br>640×384, 124 frames, 87 s</sub> | [![s7-claybot-turbo-ersde9](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-claybot-turbo-ersde9.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-claybot-turbo-ersde9.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 9 steps ER SDE<br>640×384, 124 frames, 50 s</sub> |
| [![s7-claybot-turbo-rms8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-claybot-turbo-rms8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-claybot-turbo-rms8.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 8 steps Res Multistep<br>640×384, 124 frames, 46 s</sub> |   |   |

<details>
<summary>Prompt: s7-claybot-base, s7-claybot-ck</summary>

```text
integrated_multimodal_description: [Shot 1] Claymation, stop-motion, a static shot frames a small round clay robot with a dented tin-colored body and one big glowing eye on a windowsill, beside a clay flower pot with a tiny wilted sprout. The robot lifts a miniature watering can and pours a thin stream of water onto the soil; the sprout straightens, grows two leaves and opens a bright orange flower. The robot tilts its head, its eye blinks twice, and it does a small happy hop that makes the watering can rattle. Visible fingerprints on the clay and slightly choppy stop-motion movement.

overall_soundscape: Small mechanical whirs and clicks follow each robot movement, water trickles onto the soil and the flower opens with a soft pop. A clock ticks quietly in the room.

non_diegetic_music: A light pizzicato string melody at a moderate tempo, joined by a glockenspiel when the flower opens.
```

</details>

<details>
<summary>Prompt: s7-claybot-turbo-ersde9, s7-claybot-turbo-rms8</summary>

```text
integrated_multimodal_description: [Shot 1] Claymation, stop-motion, a static shot frames a small round clay robot with a dented tin-colored body and one big glowing eye on a windowsill, beside a clay flower pot with a tiny wilted sprout. The robot lifts a miniature watering can and pours a thin stream of water onto the soil; the sprout straightens, grows two leaves and opens a bright orange flower. The robot tilts its head, its eye blinks twice, and it does a small happy hop that makes the watering can rattle. Visible fingerprints on the clay and slightly choppy stop-motion movement.

overall_soundscape: Small mechanical whirs and clicks follow each robot movement, water trickles onto the soil and the flower opens with a soft pop. A clock ticks quietly in the room.

non_diegetic_music: A light pizzicato string melody at a moderate tempo, joined by a glockenspiel when the flower opens. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Anime: a perfect test score

Session 7 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![s7-eeh-base](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-eeh-base.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-eeh-base.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>576×768, 141 frames, 280 s</sub> | [![s7-eeh-ck](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-eeh-ck.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-eeh-ck.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, ck attention<br>576×768, 141 frames, 204 s</sub> | [![s7-eeh-turbo-ersde9](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-eeh-turbo-ersde9.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-eeh-turbo-ersde9.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 9 steps ER SDE<br>576×768, 141 frames, 120 s</sub> |
| [![s7-eeh-turbo-rms8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-eeh-turbo-rms8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-eeh-turbo-rms8.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 8 steps Res Multistep<br>576×768, 141 frames, 150 s</sub> |   |   |

<details>
<summary>Prompt: s7-eeh-base, s7-eeh-ck</summary>

```text
integrated_multimodal_description: [Shot 1] 2D-animated, anime style, a medium shot frames two high school girls in navy sailor uniforms by the window of a sunny classroom after school. The girl with a short black bob and a calm, deadpan voice (S2) holds up a test paper marked with a big red 100 and says: <d>[Japanese] 満点取っちゃった。</d> The girl with long pink twin tails and a high, bright voice (S1) freezes; her eyes go huge and round, her jaw drops wide open and she lets out a long, held cry of surprise, holding the note: <d>[Japanese] えええええええーーーっ？！</d> The camera pushes in with large amplitude at fast speed on her shocked face as comic sweat drops fly off her head, then she snatches the paper with both hands and shouts: <d>[Japanese] うそでしょ？！マジで？！</d>

overall_soundscape: Cicadas buzz outside the open window over quiet after-school classroom ambience. A chair scrapes when the girl jumps and the test paper rustles as she grabs it.

non_diegetic_music: A short comedic brass sting hits on the shout, followed by a light, bouncy xylophone pattern at a fast tempo.
```

</details>

<details>
<summary>Prompt: s7-eeh-turbo-ersde9, s7-eeh-turbo-rms8</summary>

```text
integrated_multimodal_description: [Shot 1] 2D-animated, anime style, a medium shot frames two high school girls in navy sailor uniforms by the window of a sunny classroom after school. The girl with a short black bob and a calm, deadpan voice (S2) holds up a test paper marked with a big red 100 and says: <d>[Japanese] 満点取っちゃった。</d> The girl with long pink twin tails and a high, bright voice (S1) freezes; her eyes go huge and round, her jaw drops wide open and she lets out a long, held cry of surprise, holding the note: <d>[Japanese] えええええええーーーっ？！</d> The camera pushes in with large amplitude at fast speed on her shocked face as comic sweat drops fly off her head, then she snatches the paper with both hands and shouts: <d>[Japanese] うそでしょ？！マジで？！</d>

overall_soundscape: Cicadas buzz outside the open window over quiet after-school classroom ambience. A chair scrapes when the girl jumps and the test paper rustles as she grabs it.

non_diegetic_music: A short comedic brass sting hits on the shout, followed by a light, bouncy xylophone pattern at a fast tempo. <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Fox dives into the snow

Session 7 · A40 (48 GB)

|   |   |   |
| :---: | :---: | :---: |
| [![s7-fox-base](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-fox-base.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-fox-base.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep<br>960×544, 124 frames, 233 s</sub> | [![s7-fox-ck-sparse](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-fox-ck-sparse.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-fox-ck-sparse.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, Sparse Attention, ck attention<br>960×544, 124 frames, 199 s</sub> | [![s7-fox-ck](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-fox-ck.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-fox-ck.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, ck attention<br>960×544, 124 frames, 239 s</sub> |
| [![s7-fox-turbo-ersde9](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-fox-turbo-ersde9.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-fox-turbo-ersde9.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 9 steps ER SDE<br>960×544, 124 frames, 129 s</sub> | [![s7-fox-turbo-rms8](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session7-s7-fox-turbo-rms8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session7-s7-fox-turbo-rms8.mp4)<br><sub>W4A8 + TE INT4, turbo LoRA, 8 steps Res Multistep<br>960×544, 124 frames, 119 s</sub> |   |

<details>
<summary>Prompt: s7-fox-base, s7-fox-ck-sparse, s7-fox-ck</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wildlife-documentary telephoto shot frames a red fox standing still in a vast snowy meadow at dawn, its ears turning toward a sound under the snow. The camera holds a static shot as the fox crouches and leaps high into the air. As it dives headfirst into the deep snow, the camera zooms in quickly on the spot where it lands, the fox's body vanishing up to the hind legs, then the fox pulls back out shaking powdery snow from its fur. Low golden sunlight, breath steaming in the cold air, fine snow crystals glittering.

overall_soundscape: A gentle wind hisses over the snow and distant crows call. The fox's paws crunch softly, followed by a muffled thump and a spray of powder snow as it lands.

non_diegetic_music: N/A
```

</details>

<details>
<summary>Prompt: s7-fox-turbo-ersde9, s7-fox-turbo-rms8</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wildlife-documentary telephoto shot frames a red fox standing still in a vast snowy meadow at dawn, its ears turning toward a sound under the snow. The camera holds a static shot as the fox crouches and leaps high into the air. As it dives headfirst into the deep snow, the camera zooms in quickly on the spot where it lands, the fox's body vanishing up to the hind legs, then the fox pulls back out shaking powdery snow from its fur. Low golden sunlight, breath steaming in the cold air, fine snow crystals glittering.

overall_soundscape: A gentle wind hisses over the snow and distant crows call. The fox's paws crunch softly, followed by a muffled thump and a spray of powder snow as it lands.

non_diegetic_music: N/A <lora:minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16:1>
```

</details>

---

### Tent by a mountain lake, first and last frame

Session 8 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers)

|   |   |   |
| :---: | :---: | :---: |
| [![fl-camp-line](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-fl-camp-line.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-tent.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, first + last frame, with the instruction line<br>960×544, 124 frames, 322 s</sub> |   |   |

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

### Glassblower, last frame

Session 8 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers)

|   |   |   |
| :---: | :---: | :---: |
| [![lf-glass-line](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-lf-glass-line.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session8-lf-glass-line.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, last frame, with the instruction line<br>960×544, 124 frames, 319 s</sub> | [![lf-glass-plain](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-lf-glass-plain.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-glass.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, last frame, without the instruction line<br>960×544, 124 frames, 258 s</sub> |   |

<details>
<summary>Prompt: lf-glass-line</summary>

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot 1]) aligns with the 5.17-second mark of the target video.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a glassblower in a dim workshop in front of a roaring furnace: a woman in her forties with short gray hair, a brown leather apron and heat-resistant gloves turns a glowing blob of molten glass on the end of a long steel blowpipe. She blows gently into the pipe and the blob swells; she rolls it on a steel table and shapes its neck with wooden jacks, and the camera pushes in with small amplitude at slow speed as the glass grows into a tall, narrow amber vase. At the end she lifts the finished vase, still glowing orange, up in front of the open furnace mouth, looks at it with satisfaction and (S1) says in a warm, low voice: <d>[Spanish] Ya está, perfecta.</d> The shot ends on the glowing vase held up in front of the furnace, her face lit orange beside it.

overall_soundscape: The deep roar of the furnace, the hiss of hot glass touching the wet wooden jacks, the clink of the steel pipe on the table rails and her steady breath into the pipe.

non_diegetic_music: N/A
```

</details>

<details>
<summary>Prompt: lf-glass-plain</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a glassblower in a dim workshop in front of a roaring furnace: a woman in her forties with short gray hair, a brown leather apron and heat-resistant gloves turns a glowing blob of molten glass on the end of a long steel blowpipe. She blows gently into the pipe and the blob swells; she rolls it on a steel table and shapes its neck with wooden jacks, and the camera pushes in with small amplitude at slow speed as the glass grows into a tall, narrow amber vase. At the end she lifts the finished vase, still glowing orange, up in front of the open furnace mouth, looks at it with satisfaction and (S1) says in a warm, low voice: <d>[Spanish] Ya está, perfecta.</d> The shot ends on the glowing vase held up in front of the furnace, her face lit orange beside it.

overall_soundscape: The deep roar of the furnace, the hiss of hot glass touching the wet wooden jacks, the clink of the steel pipe on the table rails and her steady breath into the pipe.

non_diegetic_music: N/A
```

</details>

---

### Lighthouse keeper, last frame

Session 8 · A40 (48 GB) · Shown on [First and Last Frame](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/First-and-Last-Frame)

|   |   |   |
| :---: | :---: | :---: |
| [![lf-lighthouse-line](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-lf-lighthouse-line.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session8-lf-lighthouse-line.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, last frame, with the instruction line<br>960×544, 124 frames, 261 s</sub> | [![lf-lighthouse-plain](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-lf-lighthouse-plain.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/lighthouse-last-frame.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, last frame, without the instruction line<br>960×544, 124 frames, 260 s</sub> |   |

<details>
<summary>Prompt: lf-lighthouse-line</summary>

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot 1]) aligns with the 5.17-second mark of the target video.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot frames a white-and-red striped lighthouse on a rocky point at dusk, waves breaking white against the rocks under a stormy violet sky. An old lighthouse keeper in a yellow oilskin coat climbs the last steps to the outside gallery, holding the rail against the wind. The camera trucks left with small amplitude at slow speed as he opens the lantern-room door; a moment later the great lamp flares on and a bright white beam sweeps out across the sea. He steps back onto the gallery, raises a hand toward the passing beam and (S1) calls out in a rough, cheerful voice: <d>[Norwegian] Der lyser hun! Trygg reise hjem!</d> The shot ends with the lamp blazing, its beam crossing the dark water, and the small figure in yellow on the gallery with one hand raised.

overall_soundscape: Howling wind, waves crashing on the rocks, the creak of the metal door and the rising hum of the lamp; gulls cry in the distance.

non_diegetic_music: A low, swelling string chord rises when the lamp comes on.
```

</details>

<details>
<summary>Prompt: lf-lighthouse-plain</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot frames a white-and-red striped lighthouse on a rocky point at dusk, waves breaking white against the rocks under a stormy violet sky. An old lighthouse keeper in a yellow oilskin coat climbs the last steps to the outside gallery, holding the rail against the wind. The camera trucks left with small amplitude at slow speed as he opens the lantern-room door; a moment later the great lamp flares on and a bright white beam sweeps out across the sea. He steps back onto the gallery, raises a hand toward the passing beam and (S1) calls out in a rough, cheerful voice: <d>[Norwegian] Der lyser hun! Trygg reise hjem!</d> The shot ends with the lamp blazing, its beam crossing the dark water, and the small figure in yellow on the gallery with one hand raised.

overall_soundscape: Howling wind, waves crashing on the rocks, the creak of the metal door and the rising hum of the lamp; gulls cry in the distance.

non_diegetic_music: A low, swelling string chord rises when the lamp comes on.
```

</details>

---

### Spice stall in Marrakech

Session 8 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![s8-souk-int8-ck](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-s8-souk-int8-ck.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/souk-marrakech.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep, ck attention<br>960×544, 124 frames, 254 s</sub> | [![s8-souk-int8-sdpa](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session8-s8-souk-int8-sdpa.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session8-s8-souk-int8-sdpa.mp4)<br><sub>INT8 + TE INT4, 20 steps Res Multistep, SDPA attention<br>960×544, 124 frames, 293 s</sub> |   |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a spice stall in a crowded souk in Marrakech in the late afternoon, pyramids of red paprika, yellow turmeric and green henna powder under hanging brass lanterns. The spice seller, a man in his fifties with a short white beard and a striped djellaba, with a deep, friendly voice (S1), scoops saffron threads into a small paper cone, holds it up to the camera and says: <d>[Arabic] هذا أحسن زعفران في السوق كله!</d> The camera pushes in with small amplitude at slow speed as he laughs and pours the saffron into a customer's open hands, and a gust of wind lifts a puff of red powder that drifts through the slanting sunlight.

overall_soundscape: Busy market chatter, a donkey cart rattling past on the cobbles, the rustle of the paper cone and the distant calls of other sellers.

non_diegetic_music: N/A
```

</details>

---

### Banh xeo in Hanoi

Session 9 · RTX 2000 Ada (16 GB) · Shown on [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)

|   |   |   |
| :---: | :---: | :---: |
| [![s9-banhxeo-w4a8-cudamalloc-noom](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session9-s9-banhxeo-w4a8-cudamalloc-noom.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-hanoi.mp4)<br><sub>W4A8 + TE INT4, 20 steps Res Multistep, Never OOM, --cuda-malloc<br>640×384, 73 frames, 161 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium close-up frames a street food vendor in Hanoi at night, a woman in her fifties in a conical straw hat crouching over a small charcoal stove on the sidewalk, scooters streaming past behind her under strings of lights. She pours yellow turmeric batter into a sizzling black pan, scatters shrimp and bean sprouts on it, folds the crispy pancake in half with one flick of her spatula, looks up at the camera with a proud grin and (S1) says in a quick, cheerful voice: <d>[Vietnamese] Bánh xèo nóng giòn đây, ngon lắm!</d> The camera pushes in with small amplitude at slow speed as steam rises from the pan.

overall_soundscape: The loud sizzle of batter in hot oil, the scrape of the metal spatula, scooter engines and horns passing by and street chatter.

non_diegetic_music: N/A
```

</details>

---

### Beekeeper in Crete

Session 9 · RTX 2000 Ada (16 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![s9-bees-gguf-noom](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session9-s9-bees-gguf-noom.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/beekeeper-crete.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep, Never OOM<br>640×384, 73 frames, 272 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium close-up frames an old beekeeper in a white veil and gloves among wooden hives on a sunny hillside of wild thyme in Crete. He lifts a frame heavy with golden honeycomb out of the hive, bees swirling around it in the warm light, tilts it toward the camera and (S1) says proudly in a calm, gravelly voice: <d>[Greek] Κοίτα, καθαρό μέλι θυμαριού!</d> The camera pushes in with small amplitude at slow speed as a drop of honey slides down the comb.

overall_soundscape: A dense, steady hum of bees, cicadas in the dry grass and the wooden creak of the frame lifting out of the hive.

non_diegetic_music: N/A
```

</details>

---

### Tea on a Bosphorus ferry

Session 9, Session 12 · A40 (48 GB), RTX 2000 Ada (16 GB) · Shown on [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)

|   |   |   |
| :---: | :---: | :---: |
| [![s9-ferry-gguf-noom](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session9-s9-ferry-gguf-noom.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/rtx16gb-ferry.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep, Never OOM<br>960×544, 124 frames, 881 s</sub> | [![sp-ferry-5s](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session12-sp-ferry-5s.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session12-sp-ferry-5s.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1344×768, 124 frames, 668 s</sub> |   |

<details>
<summary>Prompt: s9-ferry-gguf-noom</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a tea seller on the open deck of a ferry crossing the Bosphorus at sunset, the domes and minarets of Istanbul glowing behind him and seagulls gliding alongside. He balances a round brass tray of tulip-shaped tea glasses, pours dark tea from a tall double teapot into a glass in one long, steady stream, hands it to a passenger and (S1) says in a warm, booming voice: <d>[Turkish] Buyurun, taze çay, afiyet olsun!</d> The camera trucks right with small amplitude at slow speed, following the tray as the ferry gently rocks.

overall_soundscape: The throb of the ferry engine, waves slapping the hull, seagulls crying overhead, the clink of glasses on the brass tray and the pour of the tea.

non_diegetic_music: N/A
```

</details>

<details>
<summary>Prompt: sp-ferry-5s</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a tea seller on the open deck of a ferry crossing the Bosphorus at sunset, the domes and minarets of Istanbul glowing behind him and seagulls gliding alongside. He balances a round brass tray of tulip-shaped tea glasses, pours dark tea from a tall double teapot into a glass in one long, steady stream, hands it to a passenger and (S1) says in a warm, booming voice: <d>[Turkish] Buyurun, taze çay, afiyet olsun!</d> The camera trucks right with small amplitude at slow speed, following the tray as the ferry gently rocks.\n\noverall_soundscape: The throb of the ferry engine, waves slapping the hull, seagulls crying overhead, the clink of glasses on the brass tray and the pour of the tea.\n\nnon_diegetic_music: N/A
```

</details>

---

### The wizard on 16 GB

Session 9 · RTX 2000 Ada (16 GB) · Shown on [16 GB Cards](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/16-GB-Cards)

|   |   |   |
| :---: | :---: | :---: |
| [![s9-wizard](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session9-s9-wizard.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/gandalf-16gb.mp4)<br><sub>GGUF Q4_K + TE INT4, 20 steps Res Multistep, first frame<br>960×544, 192 frames, 1608 s</sub> |   |   |

<details>
<summary>Prompt</summary>

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, epic fantasy, a low-angle medium shot frames the old grey wizard with the long white beard, pointed grey hat and grey robes on the narrow stone bridge inside the dark mountain hall, fire and smoke rising on both sides and embers drifting in the air. In the first two seconds he slowly raises his gnarled wooden staff high above his head with both hands, his eyes fixed on the camera, as the camera pushes in with small amplitude at slow speed. Then, with the staff held high, he (S1) roars in a deep, thundering, old voice that echoes through the hall, with long dramatic pauses: <d>[English] You shall run... on sixteen gigabytes of VRAM... on Forge Neo!</d> At six seconds, right after the last word, he slams the foot of the staff down onto the stone bridge: a blinding white explosion of light bursts from the staff, a shockwave blasts the smoke and the embers outward and the white light floods the whole frame until the end of the clip.

overall_soundscape: A deep rumble shakes the cavern and fire roars on both sides of the bridge; his voice echoes off the stone walls; at the end the staff cracks against the stone like a thunderclap and a huge, booming explosion fills the hall.

non_diegetic_music: A dramatic orchestral score with a deep male choir builds slowly under his words and hits its peak on the explosion, with booming timpani and crashing cymbals.
```

</details>

---

### A potter in a skin close-up

Session 11 · A40 (48 GB) · Shown on [Examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples)

|   |   |   |
| :---: | :---: | :---: |
| [![s11-t3-skin](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t3-skin.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/potter-turbo-people.mp4)<br><sub>Ref2VA INT8, ref2v turbo LoRA 8-step, People LoRA, 8 steps Res Multistep, 1 pictures<br>1472×832, 124 frames, 383 s</sub> | [![s11-t5-skin-nopeople](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t5-skin-nopeople.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/potter-base.mp4)<br><sub>Ref2VA INT8, ref2v turbo LoRA 8-step, 8 steps Res Multistep, 1 pictures<br>1472×832, 124 frames, 395 s</sub> | [![s11-t6-skin-singularity](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t6-skin-singularity.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/potter-singularity.mp4)<br><sub>Singularity v1.3, ref2v turbo LoRA 8-step, People LoRA, 8 steps Res Multistep, 1 pictures<br>1472×832, 124 frames, 431 s</sub> |
| [![s11-t9-pdd-ref2va](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t9-pdd-ref2va.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/potter-acc.mp4)<br><sub>Ref2VA INT8, Acc LoRA, People LoRA, 8 steps Euler, 1 pictures<br>1472×832, 124 frames, 409 s</sub> |   |   |

<details>
<summary>Prompt: s11-t3-skin, s11-t6-skin-singularity</summary>

```text
r34l1sm

subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her short silver-grey hair, hazel eyes, light freckles, laugh lines, clay-stained denim apron and cream linen shirt.

summary:
[reference generation] The target video is a 5-second widescreen head-and-shoulders close-up of <Subject 1> in her pottery studio, speaking two warm sentences straight to the camera while holding a freshly thrown clay bowl.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - same face, hair, freckles and clothes throughout; only her head, eyes, mouth and hands move.
<Subject 1>'s skin: fully_preserved - real unretouched skin with a dry natural matte surface and visible pores for the whole video.

detailed_description:
The target video is a 5-second single continuous widescreen shot in cinematic photorealistic live action, calm and warm.
[Shot 1] A head-and-shoulders close-up frames <Subject 1>, her face taking about a third of the frame width, eye-level camera on a locked tripod, shallow depth of field; behind her, wooden shelves of unglazed bowls stay softly blurred. A large frontal wrap-around softbox just above the camera lights her face evenly, with a ring-shaped catchlight in her eyes. Her skin is the star of the shot: real unretouched skin with a dry natural matte surface, visible fine pores, fine peach fuzz catching the light, faint freckles and slight natural unevenness; her forehead, nose bridge, cheeks and chin are matte like powder-fresh bare skin. She lifts the wet grey clay bowl slightly into view at chest height, glances down at it with a small smile, then looks back into the lens and (S1) says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d> She speaks only these lines, with accurate lip sync, and holds a gentle smile to the last frame, blinking naturally.

overall_soundscape: Quiet studio room tone, a faint creak of the wooden stool, her voice close to the microphone, warm and clear.

non_diegetic_music: None.
<lora:minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16:1> <lora:h3-realism-people-t2v-i2v-r2v:1>
```

</details>

<details>
<summary>Prompt: s11-t5-skin-nopeople</summary>

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her short silver-grey hair, hazel eyes, light freckles, laugh lines, clay-stained denim apron and cream linen shirt.

summary:
[reference generation] The target video is a 5-second widescreen head-and-shoulders close-up of <Subject 1> in her pottery studio, speaking two warm sentences straight to the camera while holding a freshly thrown clay bowl.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - same face, hair, freckles and clothes throughout; only her head, eyes, mouth and hands move.
<Subject 1>'s skin: fully_preserved - real unretouched skin with a dry natural matte surface and visible pores for the whole video.

detailed_description:
The target video is a 5-second single continuous widescreen shot in cinematic photorealistic live action, calm and warm.
[Shot 1] A head-and-shoulders close-up frames <Subject 1>, her face taking about a third of the frame width, eye-level camera on a locked tripod, shallow depth of field; behind her, wooden shelves of unglazed bowls stay softly blurred. A large frontal wrap-around softbox just above the camera lights her face evenly, with a ring-shaped catchlight in her eyes. Her skin is the star of the shot: real unretouched skin with a dry natural matte surface, visible fine pores, fine peach fuzz catching the light, faint freckles and slight natural unevenness; her forehead, nose bridge, cheeks and chin are matte like powder-fresh bare skin. She lifts the wet grey clay bowl slightly into view at chest height, glances down at it with a small smile, then looks back into the lens and (S1) says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d> She speaks only these lines, with accurate lip sync, and holds a gentle smile to the last frame, blinking naturally.

overall_soundscape: Quiet studio room tone, a faint creak of the wooden stool, her voice close to the microphone, warm and clear.

non_diegetic_music: None.
<lora:minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: s11-t9-pdd-ref2va</summary>

```text
r34l1sm

subject_definitions:
<Subject 1> is the woman from <Picture 1>, preserving her short silver-grey hair, hazel eyes, light freckles, laugh lines, clay-stained denim apron and cream linen shirt.

summary:
[reference generation] The target video is a 5-second widescreen head-and-shoulders close-up of <Subject 1> in her pottery studio, speaking two warm sentences straight to the camera while holding a freshly thrown clay bowl.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - same face, hair, freckles and clothes throughout; only her head, eyes, mouth and hands move.
<Subject 1>'s skin: fully_preserved - real unretouched skin with a dry natural matte surface and visible pores for the whole video.

detailed_description:
The target video is a 5-second single continuous widescreen shot in cinematic photorealistic live action, calm and warm.
[Shot 1] A head-and-shoulders close-up frames <Subject 1>, her face taking about a third of the frame width, eye-level camera on a locked tripod, shallow depth of field; behind her, wooden shelves of unglazed bowls stay softly blurred. A large frontal wrap-around softbox just above the camera lights her face evenly, with a ring-shaped catchlight in her eyes. Her skin is the star of the shot: real unretouched skin with a dry natural matte surface, visible fine pores, fine peach fuzz catching the light, faint freckles and slight natural unevenness; her forehead, nose bridge, cheeks and chin are matte like powder-fresh bare skin. She lifts the wet grey clay bowl slightly into view at chest height, glances down at it with a small smile, then looks back into the lens and (S1) says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d> She speaks only these lines, with accurate lip sync, and holds a gentle smile to the last frame, blinking naturally.

overall_soundscape: Quiet studio room tone, a faint creak of the wooden stool, her voice close to the microphone, warm and clear.

non_diegetic_music: None.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1> <lora:h3-realism-people-t2v-i2v-r2v:1>
```

</details>

---

### A florist speaking with a guide voice

Session 11 · A40 (48 GB) · Shown on [Reference Videos and Sound](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Videos-and-Sound)

|   |   |   |
| :---: | :---: | :---: |
| [![s11-t3b-lipsync](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t3b-lipsync.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-voice-base.mp4)<br><sub>INT8, 20 steps Res Multistep<br>1344×768, 124 frames, 526 s</sub> | [![s11-t8-pdd-fl2va](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t8-pdd-fl2va.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-voice-acc.mp4)<br><sub>INT8, Acc LoRA, 8 steps Euler<br>1344×768, 124 frames, 319 s</sub> | [![s11-t8b-pdd-fl2va-fly](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t8b-pdd-fl2va-fly.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t8b-pdd-fl2va-fly.mp4)<br><sub>INT8, Acc LoRA, 8 steps Euler, LoRA on the fly<br>1344×768, 124 frames, 331 s</sub> |

<details>
<summary>Prompt: s11-t3b-lipsync</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium close-up frames a young woman in her mid-twenties with a long dark-brown braid over one shoulder, warm brown skin and small gold hoop earrings, wearing a rust-orange knitted cardigan, standing behind her flower stall at an outdoor market at dawn, buckets of sunflowers, white tulips and eucalyptus around her, soft golden sunrise light on her face, her face clearly visible and taking about a third of the frame. She ties a ribbon around a small bouquet, looks up into the camera with a quiet smile and says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d> She speaks only these lines with accurate lip sync, then holds the bouquet up slightly and smiles to the last frame. The camera stays fixed at eye level. No subtitles, no text overlays.

overall_soundscape: A quiet market at dawn, distant footsteps on cobblestones, the rustle of paper wrapping and her voice close to the microphone.

non_diegetic_music: None.
```

</details>

<details>
<summary>Prompt: s11-t8-pdd-fl2va, s11-t8b-pdd-fl2va-fly</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium close-up frames a young woman in her mid-twenties with a long dark-brown braid over one shoulder, warm brown skin and small gold hoop earrings, wearing a rust-orange knitted cardigan, standing behind her flower stall at an outdoor market at dawn, buckets of sunflowers, white tulips and eucalyptus around her, soft golden sunrise light on her face, her face clearly visible and taking about a third of the frame. She ties a ribbon around a small bouquet, looks up into the camera with a quiet smile and says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d> She speaks only these lines with accurate lip sync, then holds the bouquet up slightly and smiles to the last frame. The camera stays fixed at eye level. No subtitles, no text overlays.

overall_soundscape: A quiet market at dawn, distant footsteps on cobblestones, the rustle of paper wrapping and her voice close to the microphone.

non_diegetic_music: None.
<lora:MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy:1>
```

</details>

---

### A walk down a ramp: control, inpainting, motion-only swap

Session 11 · A40 (48 GB) · Shown on [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap), [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control)

|   |   |   |
| :---: | :---: | :---: |
| [![s11-t13-inpaint](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t13-inpaint.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-inpaint.mp4)<br><sub>INT8, Acc LoRA, 8 steps Euler<br>1344×768, 124 frames, 416 s</sub> | [![s11-t18-walk-negative](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t18-walk-negative.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-motion-only.mp4)<br><sub>Ref2VA INT8, 20 steps Res Multistep, 1 pictures<br>1344×768, 124 frames, 795 s</sub> | [![s11-t4-canny](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t4-canny.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/walk-canny.mp4)<br><sub>INT8, 40 steps Res Multistep<br>1344×768, 124 frames, 1115 s</sub> |

<details>
<summary>Prompt: s11-t13-inpaint</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a full-body shot of a young woman with deep brown skin and a patterned dark headwrap, wearing a long olive-green belted shirt dress, walking toward the camera down a wide stone ramp beside a grand old granite building on a spring afternoon, a black metal handrail along the ramp, ornate iron lamp posts, and on the right side of the ramp a row of cherry trees in full pink bloom lining the street, pink petals drifting through the air and scattered on the pavement. She walks at an easy, relaxed pace and smiles, her dress swinging with each step. The camera moves backward smoothly at chest height, keeping her centered in the frame. No subtitles, no text overlays.

overall_soundscape: Her shoes on the stone, light city traffic in the distance and a soft breeze through the blossoms.

non_diegetic_music: None.
<lora:MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t18-walk-negative</summary>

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

<details>
<summary>Prompt: s11-t4-canny</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a full-body shot of a young woman in her late twenties with deep brown skin and an emerald-green silk headwrap, wearing a long crimson wool coat cinched at the waist with a belt and black ankle boots, walking toward the camera down a wide stone ramp beside a grand old granite building on an autumn evening, a black metal handrail along the ramp, ornate iron lamp posts glowing warm amber, the pavement wet and reflecting the lamplight after the rain, orange and golden leaves on the trees. She walks at an easy, relaxed pace, glances at the building beside her, then looks ahead with a calm smile, her coat swinging with each step. The camera moves backward smoothly at chest height, keeping her centered in the frame. No subtitles, no text overlays.

overall_soundscape: Her boots clicking on the wet stone, light city traffic in the distance and a soft breeze through the leaves.

non_diegetic_music: A mellow, slow jazz piano.
```

</details>

---

### A K-pop dance with a new character

Session 11 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap), [Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control)

|   |   |   |
| :---: | :---: | :---: |
| [![s11-t1-swap](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t1-swap.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-base.mp4)<br><sub>Ref2VA INT8, Character Swap LoRA, 20 steps Res Multistep, 1 pictures<br>768×1344, 124 frames, 1940 s</sub> | [![s11-t10a-acc-front](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10a-acc-front.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-leg-lift.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 530 s</sub> | [![s11-t10b-acc-front-sparse](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10b-acc-front-sparse.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t10b-acc-front-sparse.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures, Sparse Attention<br>768×1344, 124 frames, 479 s</sub> |
| [![s11-t10c-acc-sheet](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10c-acc-sheet.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-pose-sheet.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 513 s</sub> | [![s11-t10d-acc-views](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10d-acc-views.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-pose-views.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 3 pictures<br>768×1344, 124 frames, 519 s</sub> | [![s11-t10e-acc-front-pose-depth](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10e-acc-front-pose-depth.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t10e-acc-front-pose-depth.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 696 s</sub> |
| [![s11-t10f-swap-short](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10f-swap-short.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-short-caption.mp4)<br><sub>Ref2VA INT8, ref2v turbo LoRA 8-step, Character Swap LoRA, 8 steps Res Multistep, 1 pictures<br>768×1344, 124 frames, 864 s</sub> | [![s11-t10g-swap-identity](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10g-swap-identity.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-nerd.mp4)<br><sub>Ref2VA INT8, ref2v turbo LoRA 8-step, Character Swap LoRA, 8 steps Res Multistep, 1 pictures<br>768×1344, 124 frames, 1284 s</sub> | [![s11-t10h-negative](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t10h-negative.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-motion-only.mp4)<br><sub>Ref2VA INT8, 20 steps Res Multistep, 1 pictures<br>768×1344, 124 frames, 770 s</sub> |
| [![s11-t11a-side-front](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t11a-side-front.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-side-profile.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 506 s</sub> | [![s11-t11b-side-sheet](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t11b-side-sheet.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t11b-side-sheet.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 510 s</sub> | [![s11-t11c-side-views](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t11c-side-views.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t11c-side-views.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 3 pictures<br>768×1344, 124 frames, 524 s</sub> |
| [![s11-t12a-miku-sheet](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t12a-miku-sheet.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t12a-miku-sheet.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 533 s</sub> | [![s11-t12b-miku-views](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t12b-miku-views.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t12b-miku-views.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 3 pictures<br>768×1344, 124 frames, 528 s</sub> | [![s11-t12c-miku-swap](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t12c-miku-swap.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-miku-side.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 876 s</sub> |
| [![s11-t12d-miku-side](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t12d-miku-side.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t12d-miku-side.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 863 s</sub> | [![s11-t12e-miku-front](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t12e-miku-front.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dance-swap-miku.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 1076 s</sub> | [![s11-t14-acc-front-end06](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t14-acc-front-end06.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session11-s11-t14-acc-front-end06.mp4)<br><sub>Ref2VA INT8, Acc LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 532 s</sub> |
| [![s11-t17b-miku-15s](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t17b-miku-15s.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-swap-15s.mp4)<br><sub>Ref2VA W4A8 + TE INT4, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 362 frames, 1869 s</sub> | [![s11-t7-long](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t7-long.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dance-15s-pose.mp4)<br><sub>Ref2VA INT8, 40 steps Res Multistep, 1 pictures<br>768×1344, 362 frames, 6242 s</sub> |   |

<details>
<summary>Prompt: s11-t1-swap</summary>

```text
Replace only the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected woman's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1>
```

</details>

<details>
<summary>Prompt: s11-t10a-acc-front, s11-t10b-acc-front-sparse, s11-t10e-acc-front-pose-depth, s11-t14-acc-front-end06</summary>

```text
subject_definitions:
<Subject 1> is the young woman from <Picture 1>, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop glowing coral pink, a pale pink floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She hits every move on the beat: wide stance, arm swings, shoulder pops, quick turns to the side and sharp footwork, her bob swinging with each move. Her face reacts to the music the whole time: a confident smirk, a quick open grin, eyebrows lifting on the accents, looking into the camera whenever she faces it. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t10c-acc-sheet</summary>

```text
subject_definitions:
<Subject 1> is the young woman shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers. The sheet only shows her appearance; it does not appear in the video.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop glowing coral pink, a pale pink floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She hits every move on the beat: wide stance, arm swings, shoulder pops, quick turns to the side and sharp footwork, her bob swinging with each move. Her face reacts to the music the whole time: a confident smirk, a quick open grin, eyebrows lifting on the accents, looking into the camera whenever she faces it. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t10d-acc-views</summary>

```text
subject_definitions:
<Subject 1> is the young woman shown in <Picture 1> from the front, in <Picture 2> in side profile and in <Picture 3> from the back, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop glowing coral pink, a pale pink floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She hits every move on the beat: wide stance, arm swings, shoulder pops, quick turns to the side and sharp footwork, her bob swinging with each move. Her face reacts to the music the whole time: a confident smirk, a quick open grin, eyebrows lifting on the accents, looking into the camera whenever she faces it. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t10f-swap-short</summary>

```text
Swap the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. <lora:h3_character_swap_pro4500_1000:1> <lora:minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: s11-t10g-swap-identity</summary>

```text
Swap the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. She keeps the face, short black inverted bob with bangs, round glasses and lavender track jacket of <Picture 1>. <lora:h3_character_swap_pro4500_1000:1> <lora:minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16:1>
```

</details>

<details>
<summary>Prompt: s11-t10h-negative</summary>

```text
subject_definitions:
<Subject 1> is the fictional young adult Korean woman shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back: a black inverted bob with bangs, round gold-rimmed glasses, a fit athletic build, a lavender track jacket, black leggings and white sneakers. The sheet only shows her appearance; it does not appear in the video.
<Video 1> is a short continuous motion reference showing a female dancer performing a K-pop routine in a coral-pink dance studio. Use only its motion, timing, studio, camera and lighting; do not preserve the dancer, her long red hair or her black leather outfit.
<Audio 1> is the source soundtrack; preserve its timing and music.

summary:
[complete character replacement from frame one] Beginning on the very first frame, replace the dancer in <Video 1> completely with <Subject 1>. The same recognizable woman from <Picture 1> performs every move of the routine for the entire clip.

retention_analysis:
<Subject 1>: attribute_transfer - transfer her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings, white sneakers and body proportions consistently to every frame.
<Video 1>: partially_preserved - preserve only the dance moves and their timing, the coral-pink studio, the ceiling spotlights, the camera framing and the lighting.
<Audio 1>: preserve - preserve the source music and its timing.

replacement_constraints:
The opening frame must already show <Subject 1>; there must be no reveal, morph, transition or delayed replacement. Remove every trace of the original dancer's long red hair and black leather outfit. Never show or blend the original dancer at any moment. Maintain one stable identity and the same lavender outfit from the first frame to the last.

detailed_description:
Photorealistic continuous vertical full-body shot from a fixed camera. <Subject 1>, already fully transformed in the opening frame, dances the exact routine of <Video 1> on the beat: a hand to her chest, a wide bent-knee stance with her arms swinging out, a hair flip, hands on her hips, one arm thrown overhead, then she leans forward and kicks one leg high up behind her before stepping back into a wide stance. Every move, its direction and its timing match <Video 1>. Stable face, glasses, bob, outfit and limbs; no cuts, no identity drift, no wardrobe changes, no duplicated limbs.

overall_soundscape:
Preserve the source music and the sneakers on the studio floor. No dialogue or invented speech.

non_diegetic_music:
The source K-pop track from <Audio 1>.
```

</details>

<details>
<summary>Prompt: s11-t11a-side-front</summary>

```text
subject_definitions:
<Subject 1> is the young woman from <Picture 1>, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in side profile with chest isolations in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop in a soft lavender-to-sky-blue gradient, a pale floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She stands in right side profile to the camera and isolates her chest on the beat, popping it forward and back in sharp accents while her hips and legs stay still, one hand resting at her waist and the other arm bent in front of her, her bob bouncing with each pop. Then she turns toward the camera, steps into a wide low stance and leans into it. Her face stays focused and confident, with a small smirk on the accents. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t11b-side-sheet</summary>

```text
subject_definitions:
<Subject 1> is the young woman shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers. The sheet only shows her appearance; it does not appear in the video.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in side profile with chest isolations in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop in a soft lavender-to-sky-blue gradient, a pale floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She stands in right side profile to the camera and isolates her chest on the beat, popping it forward and back in sharp accents while her hips and legs stay still, one hand resting at her waist and the other arm bent in front of her, her bob bouncing with each pop. Then she turns toward the camera, steps into a wide low stance and leans into it. Her face stays focused and confident, with a small smirk on the accents. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t11c-side-views</summary>

```text
subject_definitions:
<Subject 1> is the young woman shown in <Picture 1> from the front, in <Picture 2> in side profile and in <Picture 3> from the back, preserving her black inverted bob with bangs, round gold-rimmed glasses, fit athletic build, lavender track jacket, black leggings and white sneakers.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in side profile with chest isolations in a bright dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings and white sneakers remain clearly recognizable from every angle.

detailed_description:
The target video is a 5-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop in a soft lavender-to-sky-blue gradient, a pale floor and a row of small white spotlights on a ceiling track, her whole body visible from head to sneakers. She stands in right side profile to the camera and isolates her chest on the beat, popping it forward and back in sharp accents while her hips and legs stay still, one hand resting at her waist and the other arm bent in front of her, her bob bouncing with each pop. Then she turns toward the camera, steps into a wide low stance and leans into it. Her face stays focused and confident, with a small smirk on the accents. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her track jacket with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t12a-miku-sheet</summary>

```text
subject_definitions:
<Subject 1> is Hatsune Miku shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back, preserving her turquoise twin tails, turquoise eyes, grey sleeveless top with turquoise tie, black detached sleeves, black pleated skirt and thigh-high boots, and her 2D anime art style. The sheet only shows her appearance; it does not appear in the video.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in side profile with chest isolations in a bright anime dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, turquoise twin tails, grey top with turquoise tie, black sleeves, pleated skirt and thigh-high boots remain clearly recognizable from every angle, in the same anime art style.

detailed_description:
The target video is a 5-second single continuous vertical shot in 2D anime style with clean line art, flat cel shading and vibrant colors, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop in a soft lavender-to-sky-blue gradient, a pale floor and a row of small white spotlights on a ceiling track, her whole body visible from the top of her twin tails to her boots. She stands in right side profile to the camera and isolates her chest on the beat, popping it forward and back in sharp accents while her hips and legs stay still, one hand resting at her waist and the other arm bent in front of her, her twin tails swinging with each pop. Then she turns toward the camera, steps into a wide low stance and leans into it. Her face stays focused and confident, with a small smirk on the accents. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her skirt with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t12b-miku-views</summary>

```text
subject_definitions:
<Subject 1> is Hatsune Miku shown in <Picture 1> from the front, in <Picture 2> in side profile and in <Picture 3> from the back, preserving her turquoise twin tails, turquoise eyes, grey sleeveless top with turquoise tie, black detached sleeves, black pleated skirt and thigh-high boots, and her 2D anime art style.

summary:
[reference generation] The target video is a 5-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in side profile with chest isolations in a bright anime dance studio, her face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - her face, turquoise twin tails, grey top with turquoise tie, black sleeves, pleated skirt and thigh-high boots remain clearly recognizable from every angle, in the same anime art style.

detailed_description:
The target video is a 5-second single continuous vertical shot in 2D anime style with clean line art, flat cel shading and vibrant colors, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop in a soft lavender-to-sky-blue gradient, a pale floor and a row of small white spotlights on a ceiling track, her whole body visible from the top of her twin tails to her boots. She stands in right side profile to the camera and isolates her chest on the beat, popping it forward and back in sharp accents while her hips and legs stay still, one hand resting at her waist and the other arm bent in front of her, her twin tails swinging with each pop. Then she turns toward the camera, steps into a wide low stance and leans into it. Her face stays focused and confident, with a small smirk on the accents. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of her skirt with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
<lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t12c-miku-swap</summary>

```text
Replace only the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected woman's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t12d-miku-side, s11-t12e-miku-front</summary>

```text
Replace only the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, and objects. Match the selected woman's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t17b-miku-15s</summary>

```text
Replace only the woman with long red hair and the black leather outfit in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected woman's position, scale, pose, and movement throughout the clip. Keep her body movement, posture and dance moves from <Video 1>. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t7-long</summary>

```text
subject_definitions:
<Subject 1> is the young man from <Picture 1>, preserving his short curly bleached-blond hair, round silver-rimmed glasses, oversized mustard-yellow tracksuit with white side stripes and chunky white sneakers.

summary:
[reference generation] The target video is a 15-second vertical full-body clip in which <Subject 1> dances a sharp K-pop routine in a bright dance studio, his face lively and expressive from start to finish.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - his face, glasses, curly blond hair, yellow tracksuit and white sneakers remain clearly recognizable.

detailed_description:
The target video is a 15-second single continuous vertical shot in cinematic photorealistic live action, bright and energetic.
[Shot 1] A full-body shot frames <Subject 1> in a dance studio with a smooth seamless backdrop glowing coral pink, a pale pink floor and a row of small white spotlights on a ceiling track, his whole body visible from head to sneakers. He hits every move on the beat: wide stance, arm swings, shoulder pops, a quick hair flick and sharp footwork, the tracksuit fabric swinging with each move. His face reacts to the music the whole time: a confident smirk, a quick open grin, eyebrows lifting on the accents, mouthing the beat between moves, looking straight into the camera. The camera stays fixed on a tripod at chest height.

overall_soundscape: Sneakers squeaking and tapping on the studio floor and the swish of his tracksuit with every move.

non_diegetic_music: A high-energy K-pop dance track with a punchy bass and crisp snares, from the first second to the last.
```

</details>

---

### Basketball dunks with a new character

Session 11 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap)

|   |   |   |
| :---: | :---: | :---: |
| [![s11-t15-dunk-top-miku](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t15-dunk-top-miku.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-miku.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 865 s</sub> | [![s11-t15b-dunk-top-nerd](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t15b-dunk-top-nerd.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-top-nerd.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 876 s</sub> | [![s11-t15d-dunk-negative](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t15d-dunk-negative.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-dunk-mask.mp4)<br><sub>Ref2VA INT8, 20 steps Res Multistep, 1 pictures<br>768×1344, 124 frames, 778 s</sub> |
| [![s11-t16-dunk-low-nerd](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session11-s11-t16-dunk-low-nerd.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/dunk-low-nerd.mp4)<br><sub>Ref2VA INT8, Acc LoRA, Character Swap LoRA, 8 steps Euler, 1 pictures<br>768×1344, 124 frames, 853 s</sub> |   |   |

<details>
<summary>Prompt: s11-t15-dunk-top-miku</summary>

```text
Replace only the basketball player in the white jersey and black shorts in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected player's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t15b-dunk-top-nerd</summary>

```text
Replace only the basketball player in the white jersey and black shorts in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, and objects. Match the selected player's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

<details>
<summary>Prompt: s11-t15d-dunk-negative</summary>

```text
subject_definitions:
<Subject 1> is the fictional young adult Korean woman shown in <Picture 1>, a character sheet of her from the front, in side profile and from the back: a black inverted bob with bangs, round gold-rimmed glasses, a fit athletic build, a lavender track jacket, black leggings and white sneakers. The sheet only shows her appearance; it does not appear in the video.
<Video 1> is a short continuous motion reference filmed straight down from a drone over an outdoor basketball court, showing a player jumping and dunking the ball through the hoop. Use only the player's motion and timing, the court, the hoop, the ball, the camera and the lighting; do not preserve the original player, his white jersey or his black shorts.
<Audio 1> is the source soundtrack; preserve its timing and ambience.

summary:
[complete character replacement from frame one] Beginning on the very first frame, replace the player in <Video 1> completely with <Subject 1>. The same recognizable woman from <Picture 1> makes the whole dunk for the entire clip.

retention_analysis:
<Subject 1>: attribute_transfer - transfer her face, round glasses, black inverted bob with bangs, lavender track jacket, black leggings, white sneakers and body proportions consistently to every frame.
<Video 1>: partially_preserved - preserve only the jump and the dunk with their timing, her hands on the ball and gripping the rim, the court, the hoop and net, the ball, the top-down camera and the lighting.
<Audio 1>: preserve - preserve the source ambience and its timing.

replacement_constraints:
The opening frame must already show <Subject 1>; there must be no reveal, morph, transition or delayed replacement. Remove every trace of the original player's white jersey and black shorts. Never show or blend the original player at any moment. Maintain one stable identity and the same lavender outfit from the first frame to the last.

detailed_description:
Photorealistic continuous top-down shot from a drone. <Subject 1>, already fully transformed in the opening frame, leaps toward the hoop and dunks the ball through it with one hand while her other hand grips the rim, her legs spread in the air, then drops back to the court, exactly as in <Video 1>. Every move, its direction and its timing match <Video 1>. Stable face, glasses, bob, outfit, hands and limbs; no cuts, no identity drift, no wardrobe changes, no duplicated limbs.

overall_soundscape:
Preserve the source sounds of the ball, the rim and the net. No dialogue or invented speech.

non_diegetic_music:
None.
```

</details>

<details>
<summary>Prompt: s11-t16-dunk-low-nerd</summary>

```text
Replace only the shirtless basketball player with long dreadlocks and grey shorts in <Video 1> with the character in <Picture 1>. Keep the replacement character's identity, outfit, and art style from <Picture 1>. Preserve the source video's camera, framing, background, lighting, objects, and all other people. Match the selected player's position, scale, pose, and movement throughout the clip. Do not show the reference sheet or its background. <lora:h3_character_swap_pro4500_1000:1> <lora:MiniMax-H3-Ref2VA-Acc-8Step_pruned_comfy:1>
```

</details>

---

### Spectrum Integrated: fisherman and ferry

Session 13 · A40 (48 GB) · Shown on [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers), [Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options)

|   |   |   |
| :---: | :---: | :---: |
| [![spec-ferry](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session13-spec-ferry.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/session13-spec-ferry.mp4)<br><sub>INT8, 20 steps Res Multistep, Spectrum, defaults<br>1344×768, 124 frames, 501 s</sub> | [![spec-fisher-w3](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session13-spec-fisher-w3.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/blooper-spectrum-window3.mp4)<br><sub>INT8, 20 steps Res Multistep, Spectrum, Cache Window 3<br>1152×768, 73 frames, 118 s</sub> | [![spec-fisher](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/all/thumbs/session13-spec-fisher.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/spectrum-fisher.mp4)<br><sub>INT8, 20 steps Res Multistep, Spectrum, defaults<br>1152×768, 73 frames, 171 s</sub> |

<details>
<summary>Prompt: spec-ferry</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames a tea seller on the open deck of a ferry crossing the Bosphorus at sunset, the domes and minarets of Istanbul glowing behind him and seagulls gliding alongside. He balances a round brass tray of tulip-shaped tea glasses, pours dark tea from a tall double teapot into a glass in one long, steady stream, hands it to a passenger and (S1) says in a warm, booming voice: <d>[Turkish] Buyurun, taze çay, afiyet olsun!</d> The camera trucks right with small amplitude at slow speed, following the tray as the ferry gently rocks.\n\noverall_soundscape: The throb of the ferry engine, waves slapping the hull, seagulls crying overhead, the clink of glasses on the brass tray and the pour of the tea.\n\nnon_diegetic_music: N/A
```

</details>

<details>
<summary>Prompt: spec-fisher-w3, spec-fisher</summary>

```text
An old fisherman with a white beard sits on a weathered wooden pier mending a fishing net. He looks up toward the camera, smiles and says in a gravelly voice: "The sea always gives back what it takes." Seagulls cry overhead, the wood creaks and small waves lap against the posts. Golden afternoon light, close-up. No music, no subtitles.
```

</details>

---

Commercial use of H3 outputs needs a commercial license from MiniMax; check the model's license before using clips like these.
