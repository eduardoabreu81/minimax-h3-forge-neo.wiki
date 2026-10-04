# First and last frame

H3 can start a video from a picture, end it on another picture, or both. This works the same way Forge Neo handles Wan 2.2: the picture for the **first frame** goes in img2img, and the picture for the **last frame** goes in **ImageStitch Integrated**, which Forge Neo already has.

| Input picture | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-input.jpg" alt="A woman by a train window at night" width="380"> | [![She lifts her head and looks out of the window](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.mp4) |

## Three ways to use it

| You want | Tab | First frame | Last frame |
| --- | --- | --- | --- |
| A video that **starts** on your picture | img2img | the img2img input image | - |
| A video that **ends** on your picture | txt2img | - | one image in ImageStitch Integrated |
| A video that goes **from one picture to another** | img2img | the img2img input image | one image in ImageStitch Integrated |

## First frame (img2img)

1. Select the H3 checkpoint and components as usual (see [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started#select-the-model)).
2. Open **img2img** and put your picture in the image input.
3. Set **Width** and **Height** for the video. **Resize mode** decides how the picture is fitted: the default, **Just resize**, stretches it to the video size, like ComfyUI's node; **Crop and resize** keeps the proportions and crops.
4. Set **Frames**, write a prompt that describes the **motion and the sound**, and click **Generate**.

**Denoising strength is not used:** H3 always generates the whole clip, and the picture is held fixed as the first frame.

## Last frame (ImageStitch Integrated)

1. Open the **ImageStitch Integrated** section (in txt2img or img2img) and turn it on.
2. Add **one** image to its gallery. If there are more, H3 uses the first one and says so in the console.
3. Generate as usual.

The last-frame picture is resized to cover the video size and cropped at the center, so use a picture with the framing you want in the video.

## Both ends

Do both: the img2img picture is the first frame and the ImageStitch picture is the last. The prompt should describe how the scene gets from one to the other.

| First frame | Last frame | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-first.jpg" alt="First frame" width="160"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-last.jpg" alt="Last frame" width="160"> | [![From the first picture to the last](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.mp4) |

## Tips

- **Use the model's size.** 768 pixels on the short side (768×1152 or 1152×768) gives clean results. The same pictures at 384×576 came out distorted, especially with the turbo LoRA. Make or crop your picture to the same proportions as the video.
- **Describe what changes, not what is already there.** The picture shows the person and the place; the prompt should say what they do, how the camera moves and what we hear. See the [bicycle and train prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#starting-from-a-picture).
- **Any picture works,** not only frames from H3: photos and images from other models were followed with their identity and framing.
- **Turbo LoRAs work** with first and last frame. At 768p with 8 steps and Shift 6 the bicycle and train clips took less than half the time ([examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#turbo-lora-from-a-picture)).
- **FastH3** accepts a first frame, but it was distilled for text-to-video, so results from a picture may be weaker. The regular model and the turbo LoRA are the tested choices here.
- **Cost:** a first or last frame adds about 15% to the time (59.9 s → 68.9 s on a short clip); both ends 21% (72.4 s).

## How it works

Each picture is used twice, as in ComfyUI's MiniMax H3 image-to-video node:

1. It goes to the text encoder before the prompt, as `<Picture 1>: ` (and `<Picture 2>: `) followed by the image, so H3 understands what it shows.
2. The video VAE encodes it into a fixed frame at the start or the end of the clip, which the sampler keeps while it generates everything in between.

The pictures go into both the prompt and the negative prompt, so CFG above 1 also works (about 50% slower, as without pictures).

## Limits

- **Still image** output does not take a first or last frame yet.
- The **Just resize (latent upscale)** resize mode is refused; any other resize mode works.
- **Inpainting** (img2img masks) is not supported.
- If the console says `The img2img input image did not reach H3`, set **Settings → VAE → VAE for Encoding** to **Full**.
- **Multiple reference pictures** (H3's Ref2VA mode, where pictures define characters rather than frames) are not supported yet. Ref2VA checkpoints are refused with a clear message.
