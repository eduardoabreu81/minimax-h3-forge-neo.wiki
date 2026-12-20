# First and last frame

H3 can start a video from a picture, end it on another picture, or both. For pictures that define a person, a place or an object instead of a frame, see [Reference Pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures). The picture for the **first frame** goes in img2img, and the picture for the **last frame** in the **Last frame** field of the MiniMax H3 panel (0.16.0). One image in **ImageStitch Integrated**, which Forge Neo already has, works too, as for Wan 2.2.

| Input picture | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-input.jpg" alt="A woman by a train window at night" width="380"> | [![She lifts her head and looks out of the window](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/train-first-frame.mp4) |

## Three ways to use it

| You want | Tab | First frame | Last frame |
| --- | --- | --- | --- |
| A video that **starts** on your picture | img2img | the img2img input image | - |
| A video that **ends** on your picture | txt2img | - | the panel's **Last frame** field |
| A video that goes **from one picture to another** | img2img | the img2img input image | the panel's **Last frame** field |

The line at the top of the panel says what you are about to make, for example **Mode: First and last frame, 5.17 s**.

## First frame (img2img)

1. Select the H3 checkpoint and components as usual (see [Getting Started](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Getting-Started#select-the-model)).
2. Open **img2img** and put your picture in the image input.
3. Set **Width** and **Height** for the video. **Resize mode** decides how the picture is fitted: the default, **Just resize**, stretches it to the video size, like ComfyUI's node; **Crop and resize** keeps the proportions and crops; **Resize and fill** keeps the whole picture and fills what is left from its edges; **Preserve Aspect Ratio** gives the video the proportions of the picture, inside the Width and Height you set.
4. Set **Frames**, write a prompt that describes the **motion and the sound**, and click **Generate**.

**Denoising strength is not used:** H3 always generates the whole clip, and the picture is held fixed as the first frame.

## Last frame

1. Open the **MiniMax H3** panel (in txt2img or img2img) and drop the picture in **Last frame**. The field shows with an FL2VA checkpoint and **Output: Video**.
2. Generate as usual.

Or use **ImageStitch Integrated**: turn it on and add **one** image to its gallery. If there are more, H3 uses the first one and says so in the console. When both hold a picture, the panel's field is used.

In img2img the last-frame picture follows the same **Resize mode** as the first frame. With **Preserve Aspect Ratio** it is fitted like **Resize and fill**, at the size the first frame gives the video. In txt2img, which has no Resize mode, it is resized to cover the video size and cropped at the center, so use a picture with the framing you want in the video.

| Last frame | Result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/lighthouse-last.jpg" alt="A lighthouse keeper on the gallery as the lamp shines" width="300"> | [![The keeper climbs to the lamp and it lights up](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/lighthouse-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/lighthouse-last-frame.mp4) |

A keeper climbs to the lamp at dusk, it flares on, and he calls out in Norwegian; the clip ends on the picture. W4A8 with the INT4 text encoder, 960×544, 124 frames, 20 steps, seed 812, 259.9 s. The picture already had a second figure in yellow on the gallery, and so does the clip: see the tip on [checking the pictures for extras](#tips).

<details>
<summary>Prompt</summary>

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot frames a white-and-red striped lighthouse on a rocky point at dusk, waves breaking white against the rocks under a stormy violet sky. An old lighthouse keeper in a yellow oilskin coat climbs the last steps to the outside gallery, holding the rail against the wind. The camera trucks left with small amplitude at slow speed as he opens the lantern-room door; a moment later the great lamp flares on and a bright white beam sweeps out across the sea. He steps back onto the gallery, raises a hand toward the passing beam and (S1) calls out in a rough, cheerful voice: <d>[Norwegian] Der lyser hun! Trygg reise hjem!</d> The shot ends with the lamp blazing, its beam crossing the dark water, and the small figure in yellow on the gallery with one hand raised.

overall_soundscape: Howling wind, waves crashing on the rocks, the creak of the metal door and the rising hum of the lamp; gulls cry in the distance.

non_diegetic_music: A low, swelling string chord rises when the lamp comes on.
```

</details>

## Both ends

Do both: the img2img picture is the first frame and the **Last frame** picture is the last. The prompt should describe how the scene gets from one to the other.

| First frame | Last frame | Result |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-first.jpg" alt="First frame" width="160"> | <img src="https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame-last.jpg" alt="Last frame" width="160"> | [![From the first picture to the last](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/minimax-h3-forge-neo/media/first-last-frame.mp4) |

## Tips

- **The model's instruction line is added for you** (0.16.0). H3 was trained with a fixed first line that says where each picture sits in the clip. With **Add MiniMax's frame instruction to the prompt** on, the default, the model reads it before your prompt, which stays as you wrote it; a line already in the prompt is not repeated. In a test with the same pictures and seed, the clip was nearly the same with and without it: the action came a few frames earlier without. The infotext records the choice, and pasting the infotext of an older clip turns the box off, so the same seed gives the same clip. Requests through the API get no line. The three lines are in [Writing Prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Writing-Prompts#the-models-layouts).
- **Use the model's size.** 768 pixels on the short side (768×1152 or 1152×768) gives clean results. The same pictures at 384×576 came out distorted, especially with the turbo LoRA. Make or crop your picture to the same proportions as the video.
- **Describe what changes, not what is already there.** The picture shows the person and the place; the prompt should say what they do, how the camera moves and what we hear. See the [bicycle and train prompts](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Examples#starting-from-a-picture).
- **Any picture works,** not only frames from H3: photos and images from other models were followed with their identity and framing.
- **Turbo LoRAs work** with first and last frame. At 768p with 8 steps and Shift 6 the bicycle and train clips took less than half the time ([examples](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Comparisons#turbo-lora-from-a-picture)); Shift 12 is the recommendation now ([Speed Options](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#turbo-loras)).
- **pi-H3 works** from a first frame too, in 4 steps ([pi-H3](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Speed-Options#pi-h3)).
- **FastH3** accepts a first frame, but it was distilled for text-to-video, so results from a picture may be weaker. The regular model and the turbo LoRA are the tested choices here.
- **Make the pictures the natural ends of the action.** The clip always lands on the last picture, so whatever does not fit is forced in: a vase held in a hand, while the prompt grew it on the blowpipe, appeared out of nowhere; a second person in the picture appeared in the clip.
- **Check the pictures for extras.** Everything in a keyframe is kept, people and objects you did not ask for included.
- **For both ends, keep what does not change identical.** A last frame redrawn from the first with img2img changed the tent's shape, and the clip morphed it. An image editing model that changes only the light and the person keeps the rest.
- **Let the background move on.** When the subject travels, as on a galloping horse, the place behind it should not be the same in both pictures: the clip has to bring the old background back, and cross-fades it halfway.
- **Give the clip time.** H3 was trained on clips of about 5 to 15 seconds. In a sub-second test (22 frames) the last frame was not reached; the tested clips with pictures are 73 frames and longer.
- **Cost:** a first or last frame adds about 15% to the time (59.9 s → 68.9 s on a short clip); both ends 21% (72.4 s).
- **See it go wrong:** the tent that changed shape, the vase that appeared out of nowhere and the clip too short to reach its last frame are in [Bloopers](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Bloopers).

## How it works

Each picture is used twice, as in ComfyUI's MiniMax H3 image-to-video node:

1. It goes to the text encoder before the prompt, as `<Picture 1>: ` (and `<Picture 2>: `) followed by the image, so H3 understands what it shows.
2. The video VAE encodes it into a fixed frame at the start or the end of the clip, which the sampler keeps while it generates everything in between.

The pictures go into both the prompt and the negative prompt, so CFG above 1 also works (about 50% slower, as without pictures).

## Limits

- **Still image** output does not take a first or last frame.
- The **Just resize (latent upscale)** resize mode is refused; any other resize mode works.
- **Inpainting** (img2img masks) is not supported.
- If the console says `The img2img input image did not reach H3`, set **Settings → VAE → VAE for Encoding** to **Full**.
- A Ref2VA checkpoint does not take a first or last frame: with it, the same image inputs hold [reference pictures](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki/Reference-Pictures).
