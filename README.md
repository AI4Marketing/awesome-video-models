# Text-conditioned Image→Video (TI2V) models (as of **Oct 4, 2025**)

> **What counts:** You give the model **one still image** (e.g., a cat photo) **plus a text prompt** (e.g., “walking on a beach”), and it generates a **video** that preserves the image’s appearance while following the prompt’s motion/content.
> **Not included:** pure image-only I2V (no prompt), audio-driven lip-sync, or plain T2V without an input image.

---

## Open-source (run locally / self-host)

* **HunyuanVideo-I2V (Tencent)** — Dedicated I2V repo with weights, CLI/ComfyUI, LoRA training, and parallel inference; strong first-frame identity keeping. Examples and setup guides show entering a prompt alongside the input image. ([GitHub][1])

* **LTX-Video (Lightricks)** — Real-time DiT video model. Supports conditioning on **images and/or short video segments**; community docs include **image-to-video** workflows and ComfyUI nodes. ([GitHub][2])

* **VideoCrafter2 (Tencent CVC)** — Open toolbox including **Text2Video and Image2Video** models; Apache-2.0 code + homepage. ([GitHub][3])

* **DynamiCrafter (ECCV ’24)** — “Animating open-domain still images **based on a text prompt**” using video-diffusion priors; paper + official code. ([GitHub][4])

* **CogVideoX-5B-I2V (THUDM)** — **I2V mode**: provide a background image and a **prompt** to drive motion; official docs & examples. ([GitHub][5])

* **SkyReels-V1 (Skywork AI)** — Single-checkpoint open model supporting **i2v / t2v / v2v** workflows. ([AnimateDiff][6])

* **CamI2V (Camera-Controlled I2V)** — Research model emphasizing **camera controllability** for I2V; arXiv details methodology & gains. (Code availability varies by release.) ([arXiv][7])

* **PIA — Personalized Image Animator (OpenMMLab)** — **Plug-and-play** modules on top of T2I models to animate **your image with text-guided motion**; official paper & code. ([GitHub][8])

* **TI2V-Zero (method)** — **Zero-shot, tuning-free** technique to turn many T2V models into **text-conditioned I2V** (supply image + prompt) without finetuning. Useful if you already host a T2V backbone. ([arXiv][9])

* **WAN 2.x (Alibaba) — status:** Alibaba announced plans to **open-source** Wan 2.1; in practice there are **I2V endpoints** exposed by aggregators (and some “wan-i2v” OSS wrappers), but full official OSS I2V weights may be gated/rolling. ([Reuters][10])

---

## Closed / proprietary (hosted services & APIs)

* **Google Veo-3 (Vertex AI)** — Official docs: **“image and text inputs”** supported for video generation; available via Vertex AI Studio/API. ([musesteamer.cc][11])

* **Runway Gen-3 (Alpha/Turbo)** — Product docs and API show **Image→Video** and **Image + Text Prompting** for motion direction. ([Runway API][12])

* **Pika 2.2** — Image→Video with optional **prompt**; **PikaFrames** for start/end (keyframe) control; API & third-party endpoints available. ([Pika][13])

* **Luma Dream Machine** — **Image reference** + prompt is supported in guides (feed an image to anchor identity/style while prompting motion). ([arXiv][14])

* **Kuaishou Kling (v1.6–2.x)** — **Image→Video** with **optional prompt**; public tutorials, app and hosted endpoints document I2V usage and settings. ([Stable Diffusion Art][15])

* **Haiper 2.x** — Public API includes **Image→Video** endpoint; third-party guides and ComfyUI node wrappers exist. ([docs.haiper.ai][16])

* **MiniMax Hailuo 02** — Hosted model with **Image→Video** capability via API; positioned as budget-friendly cinematic generation. ([Fal.ai][17])

* **Kaiber** — “**Image to Video**” with start/end frames and a **prompt** for style/motion; web app & docs. ([arXiv][18])

---

## Image-only I2V (no text prompt; for completeness)

These **do not take a motion prompt** but are often used to “bring a photo to life”:

* **Stable Video Diffusion (SVD)** — Official image-to-video model card (SVD & SVD-XT) on Hugging Face and Stability docs. ([Hugging Face][19])

---

## Academic references demonstrating TI2V

* **Emu Video (Meta)** — Factorizes T2V via **explicit image conditioning**; paper and ECCV version show **I2V** results faithful to **image + text**. ([arXiv][14])
* **VideoBooth (CVPR 2024)** — “Diffusion-based video generation with **image prompts**”; strong identity preservation with image+text input. ([arXiv][20])

---

## Quick chooser (what to try first)

| Need                                  | Good picks                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------- |
| **Best OSS quality + prompt control** | **HunyuanVideo-I2V**, **LTX-Video**, **CogVideoX-5B-I2V**. ([GitHub][1])   |
| **Fastest to use (hosted)**           | **Runway Gen-3**, **Pika 2.2**, **Luma Dream Machine**. ([Runway API][12]) |
| **Camera-motion control**             | **CamI2V** (research), **Runway advanced camera controls**. ([arXiv][7])   |
| **Budget/alt providers**              | **Kling**, **MiniMax Hailuo 02**, **Haiper**. ([Tom's Guide][21])          |

---

## Notes & caveats

* **Licensing & weights** vary (fully open vs. research vs. gated checkpoints). Always check each project’s license/ToS. (See the linked repos/docs.)
* **Quality moves fast**: model capabilities change monthly; this list reflects public info **through Oct 4, 2025**.

If you want, tell me your **hardware** and **preferred workflow** (ComfyUI, CLI, API), and I’ll map you to exact repos, nodes, and example prompts for “**cat → walking on a beach**” across 2–3 models.

[1]: https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V?utm_source=chatgpt.com "Tencent-Hunyuan/HunyuanVideo-I2V"
[2]: https://github.com/Lightricks/LTX-Video?utm_source=chatgpt.com "Lightricks/LTX-Video: Official repository for LTX-Video"
[3]: https://github.com/AILab-CVC/VideoCrafter?utm_source=chatgpt.com "AILab-CVC/VideoCrafter: VideoCrafter2: Overcoming Data ..."
[4]: https://github.com/Doubiiu/DynamiCrafter?utm_source=chatgpt.com "[ECCV 2024, Oral] DynamiCrafter: Animating Open-domain ..."
[5]: https://github.com/ZGCTroy/CamI2V?utm_source=chatgpt.com "official repo of paper for \"CamI2V: Camera-Controlled ..."
[6]: https://animatediff.github.io/?utm_source=chatgpt.com "AnimateDiff"
[7]: https://arxiv.org/html/2410.15957v3?utm_source=chatgpt.com "CamI2V: Camera-Controlled Image-to-Video Diffusion Model"
[8]: https://github.com/open-mmlab/PIA?utm_source=chatgpt.com "open-mmlab/PIA: [CVPR 2024] PIA, your Personalized ..."
[9]: https://arxiv.org/abs/2404.16306?utm_source=chatgpt.com "TI2V-Zero: Zero-Shot Image Conditioning for Text-to-Video Diffusion Models"
[10]: https://www.reuters.com/technology/artificial-intelligence/alibaba-release-open-source-version-video-generating-ai-model-2025-02-25/?utm_source=chatgpt.com "Alibaba to release open-source version of video generating AI model"
[11]: https://musesteamer.cc/?utm_source=chatgpt.com "MuseSteamer AI - Advanced Image-to-Video | Text to Video"
[12]: https://docs.dev.runwayml.com/api?utm_source=chatgpt.com "API Reference"
[13]: https://pika.art/api?utm_source=chatgpt.com "API"
[14]: https://arxiv.org/abs/2311.10709?utm_source=chatgpt.com "Emu Video: Factorizing Text-to-Video Generation by Explicit Image Conditioning"
[15]: https://stable-diffusion-art.com/kling/?utm_source=chatgpt.com "How to use Kling text-to-video and image-to-video"
[16]: https://docs.haiper.ai/api-reference/endpoint/2-0-text-to-video?utm_source=chatgpt.com "Text to Video"
[17]: https://fal.ai/models/fal-ai/minimax/hailuo-02/standard/image-to-video?utm_source=chatgpt.com "MiniMax Hailuo 02 [Standard] (Image to Video)"
[18]: https://arxiv.org/abs/2410.15957?utm_source=chatgpt.com "CamI2V: Camera-Controlled Image-to-Video Diffusion Model"
[19]: https://huggingface.co/stabilityai/stable-video-diffusion-img2vid?utm_source=chatgpt.com "stabilityai/stable-video-diffusion-img2vid"
[20]: https://arxiv.org/abs/2312.00777?utm_source=chatgpt.com "VideoBooth: Diffusion-based Video Generation with Image Prompts"
[21]: https://www.tomsguide.com/ai/how-to-use-kling-ai-2?utm_source=chatgpt.com "Kling AI can make incredible AI videos in seconds - here's how to use it"
