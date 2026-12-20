# Changelog

See also the [releases](https://github.com/eduardoabreu81/minimax-h3-forge-neo/releases).

## v0.17.2 - Switching Presets Away From H3

- **Switching away from MiniMax H3 keeps the new preset's settings** - picking another UI preset while an H3 checkpoint is selected now shows that preset's sampler, schedule, CFG and Batch Size, instead of the values you had before entering H3; Batch Count comes back as it was ([#18](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/18), thanks to [@AMGarkin](https://github.com/AMGarkin))

## v0.17.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.17.0 - pi-H3 In 4 Or 2 Steps And Better Sound

- **pi-H3 in 4 or 2 steps** - Lakonik's [pi-H3](https://huggingface.co/Lakonik/pi-H3) adapters load like a LoRA: add `<lora:pi_h3_1_5_4step_adapter:1>`, pick Euler and 4 steps, and the extension samples on the adapter's own schedule. It works from text, from a first frame and with Ref2VA reference pictures, with the pruned checkpoints, on Forge Neo and reForge
- **Better sound** - a new box in the MiniMax H3 panel, off by default: with a speed LoRA or pi-H3, H3 redoes the sound without the LoRAs after the clip is made, while it watches the clip. The picture does not change
- **Turbo LoRA settings** - the recommendation is now Euler, 8 steps, Shift 12: at 1344x768 Shift 6 left the picture blocky
- **No more out-of-memory with a turbo LoRA on large clips** - LoRAs applied on the fly (Diffusion in Low Bits on Automatic (fp16 LoRA)) now keep their extra memory small and reserved; a turbo LoRA used to run a 48 GB card out of memory at 1344x768, 124 frames

## v0.16.1 - Tabs Extension And The img2img Panel

- **Works with Tabs Extension again** - with MiniMax H3 and [Tabs Extension](https://github.com/Haoming02/sd-webui-tabs-extension) both enabled, Tabs Extension stopped with an error while setting up txt2img and img2img. It sets up normally now ([#17](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/17)), thanks to [@AMGarkin](https://github.com/AMGarkin) for finding the cause and the fix
- **The panel shows up in img2img on reForge** - on reForge (Gradio 6), choosing an H3 checkpoint before opening the img2img tab left the MiniMax H3 panel hidden there. It now appears as soon as the tab opens

## v0.16.0 - reForge And A Clearer Panel

- **Works on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), which runs MiniMax H3 itself, the extension adds what reForge lacks: editing with MiniMax-H3-Image, P-H3-Image, motion control and inpainting, a guide voice or video, pDMD, Regenerate 2K Detail and Wan2GP's files. See [reForge](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/reForge)
- **Edits with the seed that made the picture** - editing a picture with the same seed that generated it came out with harsh contrast and burned colours, with both image models. Any seed now gives a clean edit. **An edit made with an older version and repeated with the same settings comes out different**; pictures and videos from text stay exactly the same
- **The panel says what you are about to make** - a line at the top, such as *Mode: First and last frame, 5.17 s*, follows the checkpoint, the pictures and the Frames slider
- **Last frame field** - the last picture of the video has its own place in the MiniMax H3 panel, in txt2img and img2img. ImageStitch Integrated still works
- **MiniMax's instruction line is added for you** - with a first or last frame, the model reads the line it was trained with before your prompt, which stays as you wrote it. A clip made with an older version comes out a little different with the line; a checkbox turns it off, and the infotext records it
- **Progress inside each step** - long steps show how far they are, as *Step 3/20, block 24/50*, with no loss of speed
- **No more out of memory on the second clip** - on a 48 GB card, a second first-and-last-frame clip in a row could stop with an out-of-memory error. The extension now keeps enough VRAM free for the pictures the text encoder reads, also with reference pictures and edits

## v0.15.2 - Clearer Messages

- **Error messages say what to do, without promises** - Batch Count above 1, a mask in img2img and the NVFP4 AWQ text encoder now get a plain message with the fix ("H3 makes one video per run: set Batch Count to 1", "H3 does not inpaint: remove the mask..."), instead of "currently", "not implemented" or "yet"

## v0.15.1 - Ready For Forge Neo's Own MiniMax-H3

- **Ready for Forge Neo's own MiniMax-H3 support** - Forge Neo is getting built-in MiniMax-H3 support ([#1715](https://github.com/Haoming02/sd-webui-forge-classic/pull/1715)). Once it lands, your H3, P-H3-Image and MiniMax-H3-Image checkpoints keep loading through the extension, so I2V, FL2V, Ref2VA, Fun Control, the alternative formats and every other extension option stay available instead of the checkpoint failing to load or silently losing them

## v0.15.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The presets are now called **MiniMax H3**, **P-H3-Image** and **MiniMax-H3-Image**, and show in Forge's **Preset Editor** (Settings > System), where you can change them
- **Your own H3 presets count** - a preset you save in the Preset Editor for one of these models, such as *MiniMax H3 Turbo*, is recognized as MiniMax H3: its sampler, schedule, CFG and Shift are used when you pick an H3 checkpoint, and by API requests that leave the Shift out
- **Frames slider on leaving H3** - switching from an H3 checkpoint back to another model restores that preset's Frames or Batch Size slider on the new Forge Neo too
- **Suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, the README's recommended setups are suggested: the Turbo LoRA (8 steps, and 12 for speech), FastH3, the Acc 8-step LoRA and pDMD in 4 and 2 steps

## v0.14.2 - Direct Download Links

- **Download links save the model, not a web page** - the model links in the README opened the Hugging Face page of each file, so "Save link as" stored that page under the model's name and loading failed with "header too large"; they now download the file itself ([#16](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/16), thanks to [@Island-of-Yiaros](https://github.com/Island-of-Yiaros))
- **Clearer error for a broken download** - when a model file is a saved web page or a damaged file, the message now names the file and says to download it again

## v0.14.1 - Wan2GP's Image VAE and Quanto Text Encoder

- **Wan2GP's MiniMax-H3-Image VAE loads** - its `minimax_h3_image_vae_fp16` stopped with `size mismatch for video.post_quant_conv.weight`: Wan2GP stores one 1x1 convolution of the decoder in 3D, where Comfy-Org's file of the same name stores it in 2D. The extension now reshapes it when it loads the file, and it gives the same picture ([#15](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/15), thanks to [@Legija-Riff](https://github.com/Legija-Riff))
- **Wan2GP's int8 32B text encoder loads** - `Qwen3-VL-32B-Instruct-layer50_quanto_bf16_int8` is saved in optimum-quanto's format, which Forge Neo could not read: Forge closed without a message. The extension now converts it on load to the int8 layout Forge already runs, with no extra RAM ([#15](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/15))
- **Checked on a GPU** (A40, 48 GB): Wan2GP's pruned MiniMax-H3-Image checkpoint and VAE, with the quanto 32B and with P-H3-Image's 4B text encoder, 2048x2048 stills without errors

## v0.14.0 - Wan2GP Files, pDMD and Regenerate 2K Detail

- **Wan2GP's MiniMax-H3-Image files load** - the checkpoints from [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) stopped with `KeyError: 'model.diffusion_model.final_layer.video_out.weight'`: Wan2GP stores the model's six output heads in a layout of its own. The extension now turns it into the official one when it loads the file, exactly, so the pruned and the full files work as they are. With Euler and the same seed, Wan2GP's pruned file gives practically the same picture as Comfy-Org's ([Haoming02/sd-webui-forge-classic#1632](https://github.com/Haoming02/sd-webui-forge-classic/issues/1632#issuecomment-7567797029), thanks to [@Legija-Riff](https://github.com/Legija-Riff))
- **Wan2GP's other H3 files** - its bf16 checkpoints (attention stored in another order) and its `qkv_split` VAEs are reordered on load; the `qkv_split` VAEs give the same picture as the regular ones, pixel for pixel. Before, they would have loaded without an error and given a wrong result
- **pDMD: 2 or 4 steps** for MiniMax-H3-Image and P-H3-Image - add `<lora:minimax_h3_pdmd_2nfe_bf16:1>` and pick Euler with 2 or 4 steps; the steps follow the schedule the LoRA was trained on, and the infotext says so
- **Regenerate 2K Detail through Hires. fix** - with P-H3-Image (and MiniMax-H3-Image, experimental), turn on Forge's Hires. fix with Upscale by 2 and a Latent upscaler: the picture is made at half the size, enlarged by the MiniMax H3 latent upscaler (downloaded by itself on first use) and finished in 3 detail steps with the Open-H3 Regenerate 2K LoRA, found by itself in your LoRA folder. Faces can change; a lower Denoising strength keeps them closer
- **MiniMax-H3-Image below 4 MP** - a smaller picture is now generated at 4 MP with the same proportions and scaled down with an exact area filter, as Wan2GP does: small text and fine detail come out much cleaner. **Settings → MiniMax H3 → [H3] MiniMax-H3-Image below 4 MP** switches back to the size asked, and the infotext records the size generated
- **Other video decoders (experimental)** - Wan2GP's **Sol VAE**, a distilled decoder that works on whole frames (about four times faster than the full VAE in Wan2GP's measurements), and the lighter **LightVAE lite** work in place of the video VAE
- **P-H3-Image's text encoder in front of H3 video (experimental)** - the 4B encoder (about 5 GB) can take the place of the 32B with the video checkpoints, as Wan2GP offers
- **LoRAs across the full and pruned builds** - a LoRA made for the full checkpoint works on the pruned one, and the other way round, when a checkpoint of the other build is in your checkpoints folder; without it, the layers that do not fit are left out with one clear message instead of an error for each
- **Prompts written for you** - [Prompt Refiner](https://github.com/eduardoabreu81/sd-webui-prompt-refiner) now has MiniMax H3 presets that turn a short idea into the long description these models want, using a text encoder you already have
- **Checked on a GPU** (A40, 48 GB): 34 generations covering each item above. Not yet on a GPU: Wan2GP's bf16 checkpoints (40 GB and more each) and the LoRA conversion with both builds present, checked on the CPU only

## v0.13.0 - LCM Noise Settings and Snapback

- **LCM noise settings** - **Settings → MiniMax H3 → [H3] LCM noise, first step** and **last step** (1.10 and 0.90 by default, 0.5 to 2.0) set how much fresh noise the H3-Image LCM sampler adds between steps: higher adds fine texture, lower smooths. The infotext records values other than the defaults, and pasting it sets them back
- **The LCM noise now reaches its last value** - the scale used to stop short of it (0.94 instead of 0.90 at 6 steps), so pictures made with H3-Image LCM change slightly, even at the defaults
- **Snapback** - with the stand-alone [Snapback](https://github.com/aoleg/sd-forge-neo-Snapback) extension installed, a Still image edited in img2img gets the parts the edit did not change put back from the original, pixel for pixel, so a chain of edits does not drift. It applies when the input image has the proportions of the output, with MiniMax-H3-Image and P-H3-Image
- **Large stills keep more of the model on the GPU** - a still holds back less VRAM during sampling, sized from a measured run, so at 16 MP on a 32 GB card the whole model can stay loaded; edits with many reference pictures are sized better too
- Ported from [aoleg's fork](https://github.com/aoleg/pruna-P-H3-Image-forge-neo), thanks to [@aoleg](https://github.com/aoleg). Checked on the CPU; not yet on a GPU with this extension

## v0.12.0 - Blank Reference for MiniMax-H3-Image

- **Blank reference (experimental)** - a new **Blank reference** section in the MiniMax H3 panel, for MiniMax-H3-Image in text to image: the model gets a black picture as if for an edit, without editing anything. **From** and **to** set the part of the denoising that sees it, in percent; each sixth is one of the model's six steps
- **The default, 33 to 100,** keeps the composition of the plain prompt and gave about 12% less pixel-level grit and a little more colour at 16 MP; **0 to 100** gives denser colour and deeper shadows, but changes the composition as another seed would
- **The infotext records the range** (or "off"), and pasting it sets the panel back; pictures made before this version leave the panel as it is
- An edit keeps its own pictures and does not use it. Ported from [aoleg's fork](https://github.com/aoleg/pruna-P-H3-Image-forge-neo), whose tests the numbers above come from - thanks to [@aoleg](https://github.com/aoleg). Checked on the CPU; not yet on a GPU with this extension

## v0.11.1 - Midpoint Samplers Fix

- **DPM2, DPM++ 2S a and DPM++ SDE use the right output heads** - these samplers also call the model halfway through a step. With MiniMax-H3-Image, and with H3 and an Acc LoRA, a call past the middle of a step took the output heads of the following step as well; it now takes its own step's. Pictures and clips made with these samplers change; Euler, LCM, Heun and the other samplers give the same results as before. Thanks to [@aoleg](https://github.com/aoleg), whose fork found the problem

## v0.11.0 - Videos Saved Like Forge Neo's

- **Videos in Forge Neo's video folder** - H3 videos now go to the Output directory for videos (or the single Output directory, when Settings sets one), no longer to the image folder. With Save Images to Subdirectory on, they follow the same folder pattern as your images, by date for example ([#14](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/14), thanks to [@AMGarkin](https://github.com/AMGarkin))
- **File names that sort** - videos are named like your images, `<counter>-<filename pattern>.mp4` (by default `00042-123456789.mp4`), so the newest one sorts last; the settings `.json` and the `-upscaled` / `-control` copies keep the same name ([#14](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/14))
- **No more aborted runs from a leftover Refiner** - an H3 generation ignores a Refiner that another preset (Wan) left on, and says so in the console ([#14](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/14))

## v0.10.0 - Smaller Text Encoders and Cleaner Still Images

- **Smaller text encoders (experimental):** a **Qwen 3.5** (2B, 4B or 9B) or **Qwen 3.8 27B** with its **Plato's Key** can take the place of H3's 32B text encoder. With the 2B, reading the prompt takes about 5 GB of VRAM instead of about 27 GB. It works with H3, MiniMax-H3-Image and P-H3-Image (in place of its own text encoder). Select the Qwen 3.5 file and its key under **VAE / Text Encoder**; the keys and the method are by [alisson-anjos](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders). See the [wiki page](Smaller-Text-Encoders) for the files, clips and stills
- It needs Forge Neo from **October 21, 2026** or later, which has the Qwen 3.5 it runs on
- **Faster Never OOM with a LoRA** ([#13](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/13)): the layers Never OOM moves out of VRAM keep their INT8 and W4A8 weights instead of being rebuilt with the LoRA at every step
- **Checked on a GPU** (A40, 48 GB): clips with the 2B, 4B, 9B and 27B next to the 32B, a first-frame clip, and MiniMax-H3-Image and P-H3-Image stills with each size
- **Cleaner MiniMax-H3-Image stills (experimental):** select TensorForger's **Steppe** translator and a **FLUX.2 VAE** next to the MiniMax-H3-Image VAE, and the picture is decoded by the FLUX.2 VAE instead of H3-Image's own decoder: the fine grain at 100% zoom goes away and the texture stays. It costs about 10-25 seconds more per 4 MP picture on an 8 GB card, and helps most when you crop, print or upscale. Comparison crops in the [wiki](Image-Decoders)
- **Ostris H3 Image VAE** works as a plain swap for the MiniMax-H3-Image VAE: less grain at no extra cost, slightly softer texture
- **Checked on an 8 GB RTX 2070** with 32 GB of RAM: MiniMax-H3-Image W4A8 with the Qwen 3.5 2B and its key at 2688x1536, with each of the three decoders

## v0.9.0 - MiniMax-H3-Image

- **Works with the latest Forge Neo again** - its GGUF update (November 14) changed how extra VAE and text encoder files are loaded, and every generation stopped with `replace_state_dict() takes 4 positional arguments but 5 were given` ([#10](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/10)). The extension now works with Forge Neo from before and after that update
- **[MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)**, MiniMax's own image model of the H3 family ([#8](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/8)) - detailed stills from text, or edits of a picture with up to 15 more as references. It uses **H3's text encoder** (the file you already have) with its own checkpoint and VAE, and no audio VAE. Select its files and the extension recognizes it; H3 and P-H3-Image work as before. A new **h3i** UI preset keeps its files and settings
- **The H3-Image LCM sampler** on Simple at 6 steps is the h3i default, and the **H3-Image 8-step**, **H3-Image 8-step softer**, **H3-Image 6-step** and **P-H3-Image** schedules are in the Schedule type list for Euler and Heun; Forge's own schedules follow the model's grid too. Thanks to [aoleg](https://github.com/aoleg) for the tests and the schedules
- **Less VRAM:** P-H3-Image's text encoder (about 5 GB) can take the place of H3's 32B one in front of MiniMax-H3-Image, and P-H3-Image's VAE the place of its own. Both are experiments, marked as such in the console and the infotext
- **Settings → MiniMax H3 → [H3] Output scale** shrinks still images (3/4, 2/3, 1/2, 1/4), and Forge's own scripts (X/Y/Z plot, Prompts from file) work with stills
- **Fixes:** the ER SDE and DPM++ SDE samplers no longer turn out NaN; stills keep enough VRAM free for sampling and decoding; a replaced H3 model frees its pinned memory
- **Checked on a GPU** (RTX 6000 Ada, 48 GB): MiniMax-H3-Image up to 3872x2176, P-H3-Image up to 2912x2912, H3's Still image, text to image and edits with all three. P-H3-Image edits follow a detailed instruction better than a short one: with a short one it can return the picture with more contrast and the change left out, as PrunaAI's own ComfyUI workflow does

## v0.8.0 - Still Images and P-H3-Image

- **Still image renders a true single frame** - instead of the first frame of a 5-frame clip, so the same seed gives a different picture than before. In img2img it edits: the input image is `<Picture 1>` and the **ImageStitch Integrated** gallery holds the next pictures, with any H3 checkpoint
- **[P-H3-Image](https://huggingface.co/PrunaAI/P-H3-Image-Comfy)** by PrunaAI ([#8](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/8)) - the image-only derivative of H3, with its own text encoder and VAE. Select its files and H3 makes stills from text, or edits a picture with up to 8 more as references. It is recognized from the files you pick; H3 itself works exactly as before. A new **ph3** UI preset keeps its files and settings, so switching between H3 video (**h3**) and P-H3-Image stills (**ph3**) is one click. **Experimental:** checked on the CPU against the published files and against ComfyUI's code, not yet run on a GPU - please report how it goes in [#8](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/8)

## v0.7.5 - Fixes

- **The last frame follows Resize mode** - in img2img it is fitted like the first frame, so **Resize and fill** keeps the whole picture instead of cropping it. Thanks to [Signal Flag "Z"](https://www.youtube.com/watch?v=eBVHwCJ0DgQ) for showing this in their test
- **Preserve Aspect Ratio works** - the video takes the proportions of the first picture, inside the Width and Height you set
- **FFmpeg installs by itself** - if your machine has none, the extension installs it when Forge starts
- **VAE for Decoding set to TAESD** no longer saves one frame instead of the video ([#7](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/7))

## v0.7.4 - Fixes

- **Videos open normally on Windows** - a Forge started as administrator no longer saves videos and stills that the normal user cannot open ([#3](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/3))
- **Reference pictures and input images work with a partly offloaded video VAE** - when VRAM is short, encoding no longer stops with `Input type (torch.cuda.FloatTensor) and weight type (torch.FloatTensor) should be the same` ([#4](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/4)). Thanks to @theadamdude for the diagnosis and the patch
- **The h3 preset's sampler, schedule and CFG are honored** - selecting an H3 checkpoint uses the values saved for the h3 preset in Settings instead of resetting them to Res Multistep, Simple and CFG 1 ([#5](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/5))
- **Plays well with other extensions' hooks** - the Forge check no longer breaks when another extension, such as MOSS-Image, loads first and hooks the loader

## v0.7.3 - GGUF Text Encoder, Upscale, Spectrum

- **GGUF text encoder** - unsloth's `qwen3vl_32b_minimax_h3-Q2_K_M.gguf` (12.2 GB) works, from a first frame too (the vision part is inside the file): about half the size of the INT8 text encoder, with no visible loss in our tests
- **Upscale the finished video** - a new **Upscale** section in the MiniMax H3 panel enlarges the video frame by frame with Forge's upscalers and saves it next to the original. For detail use **4x-UltraSharp** (in `models/ESRGAN`), for a clean instant enlargement **Lanczos**; Forge's built-in ESRGAN draws a grid texture ([comparison](Settings-and-Controls#choosing-an-upscaler))
- **Spectrum Integrated works with H3** - Forge Neo's own option, at its default settings, made clips 21-25% faster with the same scene ([details](Speed-Options#spectrum-integrated))
- **Cleaner panel** - Hires. fix and the Refiner, which do nothing for H3 video, are hidden while an H3 checkpoint is selected
- **A clear message instead of a black video** when a generation produces invalid values
- **Fix** for Forge Neo's new *Show filenames without folder in the VAE / Text Encoder dropdown* setting: turned off, the H3 panel said the selected text encoder or VAEs were unavailable

## v0.7.2 - Fix for the WebUI

- **Fix** for 0.7.0 and 0.7.1 in the WebUI: every generation without a control video stopped with `The second H3 control uses the Fun ControlNet of the first` ([#2](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/2)). The **Second control** fields now have names of their own (Second preprocessor, Second strength...), so they start switched off. Update the extension and restart Forge Neo.

## v0.7.1 - Faster Saving

- **Clips are saved faster** - the finished video goes straight into the MP4 instead of being stored picture by picture first. On an A40 a 15-second clip is ready about 45 seconds sooner and a 5-second one about 25 seconds sooner; the longer and larger the clip, the bigger the gain. The video itself is exactly the same.

## v0.7.0 - Reference Videos and Sound, Motion Control

- **Reference videos and sounds (Ref2VA)** - up to 3 videos and 3 audio clips next to the pictures: a dance to copy, a voice to speak with, a place to show; a video's own sound comes with it
- **Guide** - anchor a video or a voice at any frame of the clip, for example a voice to speak with from the first frame, or the end of a previous clip to continue it
- **Motion control (Fun ControlNet)** - follow the motion and shapes of any video through a pose, depth or edge map made by Forge's own preprocessors, or two of them together
- **Video inpainting** - redraw only the part of a video under a mask and keep the rest
- **Soundtrack** - keep the original sound of a guide, control or reference video in the result
- **Acc 8-Step LoRAs** - alibaba-pai's acceleration LoRAs, 8 steps with the same look, about 40% faster, and they combine with other LoRAs
- **Long reference videos** - videos longer than H3's 15 seconds are cut to their first seconds instead of refused

## v0.6.1 - Works with Today's Forge Neo

- **Fix** for Forge Neo's Qwen-Image 2.1 update: H3 failed to load with `Qwen3VL32B.__init__() got an unexpected keyword argument 'model_type'` ([#1](https://github.com/eduardoabreu81/minimax-h3-forge-neo/issues/1)). Update the extension; older Forge Neo versions keep working too.

## v0.6.0 - Reference Pictures and 16 GB Cards

- **Reference pictures (Ref2VA)** - up to 9 pictures of people, places and objects, kept in a new scene, with a Ref2VA checkpoint and Forge's **ImageStitch Integrated**
- **16 GB cards with 32 GB of RAM** - weights that leave VRAM point back to their file on disk instead of being copied into system RAM, so H3's 15 GB text encoder no longer runs a 32 GB machine out of memory
- **`--use-ck-attention`** - Forge Neo's INT8 attention now runs H3 (comfy-kitchen 0.2.37 or later), 3-10% faster
- **Writing prompts** - MiniMax's prompt layouts, the instruction lines for first and last frame and the reference format, on a [new wiki page](Writing-Prompts)

## v0.5.0 - Smaller Files and 24 GB Cards

- **Tested on a 24 GB card** - an RTX 4090 made 10-second clips at 960×544 and 576×768 with Forge's own memory management, no Never OOM needed
- **Smaller files, same quality** - Kijai's W4A8 checkpoint (12.5 GB) and an INT4 text encoder (14.9 GB) use about half the system RAM of the INT8 set, and are faster on 24 GB cards
- **GGUF checkpoints** - Q2_K to Q8_0 GGUF diffusion models load as they are
- **Real format names** - the Components list shows what each file actually is (W4A8, INT4, GGUF...)

## v0.4.0 - Faster Attention, Sharper Preview, More Sound Control

- **Sparse Attention made for H3** - with **Sparse Attention Integrated** on, H3 keeps the prompt and the soundtrack exact and speeds up long clips by up to a quarter
- **FastH3 at full speed** - its own sparse attention (VSA), about 25% faster on long clips
- **Sharp live preview** - choose **TAESD** to watch a clear frame of the clip while it is generated
- **Audio shift** - a new slider that changes the delivery and timing of the sound
- **Faster turbo LoRAs in fp16 LoRA mode** - half the extra cost of applying a LoRA on the fly

## v0.3.0 - Pictures, Faster Models and Live Preview

- **First and last frame** - tested and working: start a video from a picture, end it on another, or both
- **FastH3** - the 8-step distilled checkpoint by FastVideo, no LoRA needed
- **Community checkpoints** - H3 fine-tunes in INT8 and W4A8 formats load as they are
- **Smaller video VAE** - Kijai's INT8 video VAE, with the same picture
- **Live preview** - watch the middle frame of the clip while it is generated
- **Safe model switching** - leaving H3 for another model no longer runs out of system RAM
- **Turbo LoRAs on long clips** - 15-second clips with a turbo LoRA, using Forge's *Automatic (fp16 LoRA)* mode

## v0.2.0 - Native Forge Neo Support

- **Much faster** - H3 runs on Forge Neo's own engine: a short clip that took 5 minutes now takes under one
- **Nothing extra to install** - no packages are added to Forge Neo
- **h3 UI preset** and **turbo LoRAs** with the usual `<lora:name:weight>` syntax

## v0.1.2 - First Public Preview

- Text-to-video with sound inside Forge Neo
