# Roadmap and current limits

**Work in progress:** this is a working experimental preview, rather than complete support for every H3 model or Comfy workflow. The items below describe planned work; they are not implemented-feature promises or delivery dates.

## Verified now

- Text-to-video **with generated audio** through Forge's existing Generate action.
- Native model selectors, prompt, resolution, seed, CFG, Steps and result area, with a compact H3 panel.
- Separate **Frames** and **Steps** controls.
- Three real T2V/audio generations on an A40 with the documented standard INT8 components and original FL2VA VAEs.

## Next: finish the initial modes

First we need real generation checks for **image-to-video**, **Still image** and **export without audio**, alongside cancellation, model switching and recovery. Their controls already exist, but they should not be described as fully verified yet. Browser/player and full sound/motion review also remain on the validation list.

Automatic dependency setup was added after the recorded GPU runs. It is checked locally; a fresh normal Forge launch and short generation still need to be checked together on the next authorized GPU session.

Export without audio currently controls whether audio is included in the MP4. It does not disable the model's joint audio computation.

## Then: make iteration easier

Measure loading, prompt encoding, generation, decoding and export separately. Compare shorter previews and different Step counts under the same conditions. Record per-request system RAM usage and assess memory budgets and safe model reuse before promising speed or VRAM improvements.

## Expand compatible models

The goal is a growing list of **tested component combinations**, including community models when their architecture and format are supported. A Civitai title or filename alone cannot establish compatibility.

Possible additions include BF16, FP8 and NF4 paths; converted VAEs; FastH3/VSA acceleration; NVFP4/AWQ encoders; GGUF; sharded checkpoints; and LoRAs. Each needs appropriate loading support and its own validation. The current preview does not support all of these, and smaller-GPU requirements have not been established.

## Add more creative controls

After the baseline is secure, evaluate:

- First and last frames, multiple image references and ordered reference controls.
- Uploaded speech or music **conditioning generation**, rather than simply adding a soundtrack afterward.
- Still-image editing once Still image inference is validated.
- Recognized Comfy workflow recipes that fill Forge controls, with unsupported nodes/settings explained.

These remain future work. There is no general-purpose Comfy workflow importer in the preview.

## Keep the Forge experience

UI and public documentation stay in English. Features should fit the existing Forge controls and H3 panel; a new tab needs a concrete reason. Frames remains the length control, with Steps reserved for denoising. Unsupported combinations should be explained clearly.

The detailed [developer handover](https://github.com/eduardoabreu81/minimax-h3-forge-neo/blob/main/HANDOVER.md) contains the validation order and remaining technical work. The original test Pod has been deleted; further GPU tests require a new authorized session.
