# Reference videos and sound

New in **0.7.0**. Besides [pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures), H3 can take **videos** and **sounds** as references: a dance to copy, a voice to speak with, a place to show. Any H3 checkpoint can also follow a **guide**, a video or a voice anchored at one frame of the clip.

## Contents

- [Reference videos and audio clips (Ref2VA)](#reference-videos-and-audio-clips-ref2va)
- [Writing the prompt](#writing-the-prompt)
- [Guide](#guide)
- [Soundtrack](#soundtrack)
- [Example: a voice from another clip](#example-a-voice-from-another-clip)
- [Tips](#tips)

---

## Reference videos and audio clips (Ref2VA)

You need a **Ref2VA** checkpoint (with `ref2va` in its file name, for example `minimax_h3_ref2va_pruned_int8_convrot`). When one is selected, the **MiniMax H3** panel shows **Reference video and audio**:

| Control | What it does |
| --- | --- |
| **Reference videos and audio clips** | Drop up to **3 videos** and **3 audio clips** here, at most 12 reference files with the pictures |
| **Use each video's soundtrack** | On: each video's own sound is a reference too. Off: only the picture of the video |

The limits come from MiniMax:

- Each video and each audio clip lasts **at least 2 seconds**.
- Videos may last **15 seconds in all**. A longer video is **cut to its first seconds** (picture and sound together), and the console says so; with several videos, each one gets what is left of the 15 seconds.
- Audio clips may last 15 seconds in all; a longer clip is refused with a message.
- A video longer than the clip you generate keeps only its first part.

Videos keep their proportions and are never enlarged: a small video stays small, which makes the clip **faster and lighter on memory** (see [Tips](#tips)).

The pictures go in **ImageStitch Integrated**, as before; the files are numbered in this order: pictures `<Picture 1>`, `<Picture 2>`...; videos `<Video 1>`, `<Video 2>`... in upload order; sounds `<Audio 1>`, `<Audio 2>`..., counting the kept video soundtracks first, then the audio clips.

## Writing the prompt

Use MiniMax's [reference prompt format](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md), as for [pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures#writing-the-prompt), and say what each video or sound is for. For a video used for its motion only:

```text
<Video 1> is a short continuous motion reference showing a woman walking toward the camera down a wide stone ramp.
Use only her motion, timing, the ramp, the camera movement and the lighting; do not preserve the original woman or her dress.
```

For swapping a person in a video, see [Character Swap](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Character-Swap).

## Guide

**Guide** works with **any** H3 checkpoint, FL2VA or Ref2VA. It anchors a video, a sound or both at one frame of the clip:

| Control | What it does |
| --- | --- |
| **Guide video** | A video clip, cropped to the clip's size and cut to what fits after the guide frame |
| **Use the guide video's soundtrack** | Use the video's own sound as the guide sound |
| **Guide audio** | A sound to follow instead of the video's, for example a voice or a song |
| **Guide frame** | Where the guide starts; a negative number counts from the end |

Typical uses: a **voice** to speak with from frame 0, a **song** to move to, or the **last seconds of a previous clip** to continue it. The guide is not named in the prompt.

## Soundtrack

H3 always makes new sound, even when a guide or a reference video steers it. The **Soundtrack** list chooses what goes in the MP4:

| Soundtrack | The MP4's sound |
| --- | --- |
| **Generated** | H3's own audio (the default) |
| **Guide** | The original sound of the guide |
| **Control video** | The original sound of the control video ([Motion Control](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Motion-Control)) |
| **Reference video 1** | The original sound of the first reference video |

The original sound is copied as it is, in sync with the picture. Use it when the picture follows a source and its sound must stay exact, such as a song or a voice.

## Example: a voice from another clip

The voice of one clip (a potter speaking) as the **guide audio** at frame 0 of a new FL2VA clip, a florist at her stall, with **Soundtrack: Guide**. The florist speaks the same words with the same voice, and her lips follow it. With alibaba-pai's [Acc 8-Step LoRA](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#acc-8-step-loras) the same clip took about 40% less time.

[![The florist speaks with the guide voice: 20 steps on the left, the Acc LoRA at 8 steps on the right](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-acc-compare.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-voice-acc.mp4)

| Clip | Model | Size | Frames | Sampler | Steps | Seed | Time |
| --- | --- | --- | ---: | --- | ---: | ---: | ---: |
| [20 steps](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-voice-base.mp4) | FL2VA INT8, Sparse Attention 0.50 | 1344×768 | 124 | Res Multistep | 20 | 1104 | 526.4 s |
| [Acc LoRA](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/florist-voice-acc.mp4) | FL2VA INT8 + FL2VA Acc 8-Step | 1344×768 | 124 | Euler | 8 | 1104 | 318.6 s |

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium close-up frames a young woman in her mid-twenties with a long dark-brown braid over one shoulder, warm brown skin and small gold hoop earrings, wearing a rust-orange knitted cardigan, standing behind her flower stall at an outdoor market at dawn, buckets of sunflowers, white tulips and eucalyptus around her, soft golden sunrise light on her face, her face clearly visible and taking about a third of the frame. She ties a ribbon around a small bouquet, looks up into the camera with a quiet smile and says in a warm, low, unhurried voice: <d>[English] Every piece starts as a lump of nothing. That's the part I love most.</d>

overall_soundscape: A quiet market at dawn, distant footsteps on cobblestones, the rustle of paper wrapping and her voice close to the microphone.

non_diegetic_music: None.
```

The Acc version adds `<lora:MiniMax-H3-FL2VA-Acc-8Step_pruned_comfy:1>`.

</details>

## Tips

- **Small reference videos are enough.** H3 reads the motion well from a video at about **288×512** (0.15 megapixels). A reference video is part of the model's work at every step, so a full-size one nearly doubles the time; a small one costs little. A 15-second reference fits on a 48 GB card only when it is small.
- Say in the prompt what to keep from each video (the motion, the place, the camera) and what not (the person, the clothes).
- A reference video gives motion and scene, not exact timing: for something that must stay in sync, like a song, also keep its sound with **Soundtrack**.
- Reference videos make the text encoder read their frames too, two every second; a long, large video takes more memory there as well.
