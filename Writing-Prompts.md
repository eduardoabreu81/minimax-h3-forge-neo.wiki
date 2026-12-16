# Writing prompts

H3 reads plain natural language through a large vision-language text encoder, and it was trained on long, detailed descriptions in a few fixed layouts. Plain prose works, and every tip on this page applies to it; the model's own layouts work best. The extension passes the prompt to the model as you wrote it; with a first or last frame it puts MiniMax's instruction line in front, unless you turn that off.

## The model's layouts

MiniMax publishes the layouts H3 was trained with in two guides: the [video prompt guide](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) (text, first frame, last frame) and the [reference prompt guide](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) (Ref2VA).

| You make | Layout |
| --- | --- |
| A video from text | The three fields |
| A video from a first frame (img2img) | Instruction line A, then the three fields |
| A video from a first and a last frame | Instruction line B, then the three fields |
| A video that ends on a picture | Instruction line C, then the three fields |
| A video from [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures) | Six sections, starting with `subject_definitions:` |

From 0.16.0 the extension adds the right instruction line by itself on Forge Neo, with the shot and the length filled in (**Add MiniMax's frame instruction to the prompt**, in the MiniMax H3 panel). Write it yourself only through the API, or on reForge. The lines, exactly as the guide gives them:

```text
A: For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

B: How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.

C: How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
```

Leave out the letter. In tests at 124 frames the clip landed on the last picture with or without the line; the line follows the trained format and does no harm. `N` is the number of the last shot and `S.SS` the length of the clip with two decimals (124 frames: `5.17`). The instruction line comes first, then a blank line, then the fields.

### The three fields

- `integrated_multimodal_description` - picture, actions, camera and dialogue along the timeline, starting with `[Shot 1]` and the style (`Live-action, cinematic, ...` or `2D-animated, anime style, ...`).
- `overall_soundscape` - ambience and physical sounds over the whole clip.
- `non_diegetic_music` - music only the audience hears, or `N/A`.

Each speaker gets an ID and each spoken line goes in `<d>[Language] ...</d>`:

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium shot frames two Brazilian women in their thirties at a small table in a busy boteco in Rio de Janeiro at night [...] The woman with curly hair in a red and black Flamengo shirt, with a warm, lively voice (S1), leans forward laughing and says: <d>[Portuguese] Não acredito que você ainda torce pro Fluminense!</d> The camera pushes in with small amplitude at slow speed as the woman with straight black hair in a maroon, green and white Fluminense shirt, with a low, teasing voice (S2), raises her glass with a smirk and answers: <d>[Portuguese] Pelo menos o meu time sabe jogar bola.</d> Both burst out laughing and clink their glasses.

overall_soundscape: Crowd chatter and clinking glasses fill the bar while the football commentary from the TV plays underneath. The two women laugh loudly and their glasses clink together at the end.

non_diegetic_music: N/A
```

Lines in Portuguese, Italian, German, French and Japanese were all spoken with lip sync in the tests.

### Pictures in the prompt

Pictures are numbered as the model expects: `<Picture 1>`, `<Picture 2>` and so on, in the order they are given (img2img first, then the ImageStitch Integrated gallery). Write the labels exactly; the extension does not translate other names into them.

- **First frame:** describe what happens next, not what the picture already shows. The guide's order is first-frame anchor, action onset, continuous development, result.
- **First and last frame:** describe the path between them, preferably in one continuous shot, and let the final shot land on the last frame.
- **Last frame only:** describe a plausible earlier state and how the scene converges on the picture at the end.

## Letting a language model write it

[Prompt Refiner](https://github.com/eduardoabreu81/sd-webui-prompt-refiner), another Forge Neo extension, turns a short idea into these layouts with a text encoder you already have (P-H3-Image's 4B, or Comfy-Org's Qwen 3.5 9B): its **MiniMax H3 video** preset writes the three fields with shots, speakers and `<d>[Language] ...</d>` lines, and its **Auto** preset picks the MiniMax one when an H3 checkpoint is selected. Read the result before generating.

## Tips

**Describe every person.** A detail given to one person may be copied to the others: when only the first woman's Flamengo shirt was described, both came out in Flamengo shirts. Give each one their own clothes and hair.

**Describe the sound.** H3 generates sound from the prompt. Name what we should hear: "the knife on the board, the pan sizzling and the extractor fan humming". Say whether there is music, and of what kind, or write "No music".

**Keep lines short.** A 3-second clip holds one short sentence. Speech is where steps matter most: use 20 steps, or at least 12 with a turbo LoRA.

**Say what to avoid in the prompt itself.** At CFG 1 the negative prompt is not used. Ending with "No music, no subtitles." or "No dialogue, subtitles, text overlays or music." works well.

**Give background sounds a moment.** A sound mentioned in passing ("a train arriving in the background") may be left out. Give it a time and some weight - "At 3 seconds a subway train pulls into the station behind him with a loud, long screech of brakes" - and it is there. Background sounds also need steps: with a turbo LoRA at 8 steps the train was missing, at 20 steps it came.

**Put the music first and say when it starts.** In a 15-second music clip the beat only came in halfway until the music was described before the scenes and said to start "from the very first second and continue without a break"; then it held for the whole clip.

**Describe music like a producer.** Genre, tempo, instruments and where it sits in the mix: "a K-pop trap beat at 160 BPM with a heavy, booming 808 bass and crisp hi-hats, mixed just below the voices".

**Ask for one shot when you want one.** "A single continuous shot, the same stage throughout" kept a two-person clip in one place; without it the halves looked like two different sets. To move from one person to another, ask for both in frame during the move (a pan that passes from one to the other).

**Order events in time.** H3 follows a sequence: "the machine bursts open, water and clothes gush out, then fish, then a dog swimming, and finally a seal". For longer clips, give timings ("0-3 seconds: ...", "At 00:04.500, ...") and leave time for the last event.

**Camera and style.** Describe the shot ("one continuous shot", "handheld", "close-up, soft studio light", "tracking shot") with motion type, amplitude and speed ("the camera pushes in with small amplitude at slow speed"), and the look ("cel shaded", "subtle film grain").

**Fast camera moves are not guaranteed.** "The camera zooms in quickly" on a diving fox came out only in the turbo LoRA clips at 8 steps (with a softer picture); the 20-step clips kept a steadier shot. If a move matters, describe it plainly and try more than one seed.

**Structured prompts.** Long, structured prompts with subject definitions, a summary, a shot list and a soundscape section work too; the [bus stop example](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#bus-stop-music-video-style) uses one with about thirty timed shots.
