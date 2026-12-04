---
title: "Flux vs Stable Diffusion 3 (2024): Which Open Image Model Should You Run?"
description: "Flux.1 vs Stable Diffusion 3 Medium compared on image quality, text rendering, hardware needs, licensing, and ecosystem, so you know which to install in 2024."
date: 2024-09-10
updated: 2026-11-28
categories: ["Comparisons"]
tags: ["flux", "stable-diffusion-3", "open-source-ai", "image-generation", "comfyui"]
affiliate_disclosure: true
---

Three months ago, Stable Diffusion 3 was supposed to be the next big open image model. Then Stability AI released SD3 Medium in June, and the reaction was rough: confusing license terms, a run of badly mangled human anatomy, and a community that mostly went back to SDXL. Six weeks later, on August 1, a new company called Black Forest Labs released Flux.1. It was founded by researchers behind the original latent diffusion work that became Stable Diffusion, and Flux quickly became the model everyone was talking about.

So if you run image models locally, or want to, which one should you install? We've used both in ComfyUI and Forge over the past several weeks. Here's how they compare as of September 2024.

## Quick comparison

| | Flux.1 (dev / schnell) | Stable Diffusion 3 Medium |
|---|---|---|
| **Released** | August 2024 | June 2024 |
| **Developer** | Black Forest Labs | Stability AI |
| **Model size** | ~12B parameters | ~2B parameters |
| **Prompt following** | Excellent | Good |
| **Text in images** | Excellent | Good, inconsistent |
| **Human anatomy** | Strong | Weak, especially in unusual poses |
| **VRAM (practical)** | High; quantized versions help | Moderate |
| **Speed** | dev: slow; schnell: fast (few steps) | Moderate |
| **License** | schnell: Apache 2.0; dev: non-commercial model license | Stability community license (revised in July) |
| **Ecosystem (LoRAs, ControlNets)** | Growing very fast | Thin |

## The variants, briefly

**Flux.1** comes in three versions:
- **[pro]**: the top model, available only through an API (Black Forest Labs and partner platforms). You can't download it.
- **[dev]**: open weights, distilled from pro, the one most local users run. The weights are under a non-commercial license, so read the terms if you're building a product.
- **[schnell]**: a faster distilled version designed for very few sampling steps, released under the permissive Apache 2.0 license.

**Stable Diffusion 3** has two main tiers right now: **SD3 Medium**, which you can download, and larger SD3 models available through Stability's API. Most local comparisons, including this one, are about Medium, because that's what you can actually run.

## Image quality and prompt following

This is where Flux pulls ahead clearly. Give both models a complex prompt such as "a red bicycle leaning against a blue door, a cat sitting in the basket, morning light, film photo" and Flux dev gets every element right far more often. Object placement, color assignment, and counting all hold up better.

SD3 Medium is not bad at prompt following. It's a real step up from [SDXL](/reviews/stable-diffusion-xl-1.0-review-2023-the-open-source-image-model-finally-catches-up/) on multi-subject compositions. But its results vary more from seed to seed, and it's more likely to drop or merge elements.

For aesthetics, both can produce strong images. Flux's default look leans polished and photographic, sometimes a little too smooth. SD3 Medium can produce attractive landscapes and objects, but quality drops when people appear.

**Winner: Flux**

## Human anatomy

SD3 Medium's biggest public failure was people. Prompts involving bodies in anything other than standard poses, such as lying down, sitting at odd angles, or interacting with objects, often produced twisted limbs and fused hands. The "person lying on grass" results became a running joke within days of release.

Flux handles anatomy well. Hands aren't perfect, but they're good enough that you're no longer regenerating ten times to get five fingers.

**Winner: Flux, by a wide margin**

## Text rendering

Both models are much better at text than SDXL. Flux is the more dependable: short signs, labels, posters, and logos come out correctly spelled most of the time, even with several words. SD3 Medium can render text well but misses more often, especially with longer phrases.

If you make thumbnails, mockups, or posters, this alone may decide it.

**Winner: Flux**

## Hardware and speed

This is SD3 Medium's real advantage. At around 2B parameters, it runs comfortably on mid-range consumer GPUs and generates reasonably quickly.

Flux is a ~12B parameter model. Running Flux dev at full precision wants a high-end card with lots of VRAM. The community responded quickly: fp8 versions and newer quantized formats (NF4, GGUF) bring Flux within reach of cards with considerably less memory, at some cost to quality and sometimes speed. On mid-range hardware, expect each Flux dev image to take noticeably longer than an SDXL or SD3 image.

Flux schnell is the speed option. It's designed for very few steps, so it generates quickly, though with less detail than dev.

**Winner: SD3 Medium** for modest hardware; **Flux schnell** if you want Flux's prompt adherence at speed.

## Licensing

Licensing caused SD3's second problem. The original terms at release were confusing enough that some community hubs paused SD3 content while they sorted out what was allowed. Stability revised the license in July, making it free for individuals and smaller businesses below a revenue threshold, with paid licensing above it. That's clearer, but some of the community's goodwill was already gone.

Flux's picture is split. **Schnell** under Apache 2.0 is about as permissive as it gets. **Dev** uses a non-commercial license for the model weights. Read the terms carefully if you plan to build a commercial service around it. **Pro** is API-only, so licensing is just the API's terms of service.

**Winner: Flux schnell** for permissiveness; for dev vs SD3 Medium, it depends on your use case. Read both licenses.

## Ecosystem and tooling

The ecosystem is what makes a local model useful: fine-tunes, LoRAs, ControlNets, and UI support.

SD3 Medium's ecosystem is thin. Between the license confusion and the quality issues, few creators invested in fine-tuning it, and there's little reason to expect that to change before Stability's next release.

Flux's ecosystem has grown remarkably fast. Within weeks of release there were LoRA training scripts, a steady stream of style and character LoRAs on community hubs, and early ControlNet models. ComfyUI supported Flux almost immediately, and Forge added support soon after. Automatic1111 has been slower. Our [ComfyUI vs Automatic1111 comparison](/compare/comfyui-vs-automatic1111-2024-which-stable-diffusion-ui-should-you-use/) covers why many Flux users moved to ComfyUI or Forge.

One practical note: Flux dev is guidance-distilled, so traditional negative prompts don't behave as they do in Stable Diffusion. If your workflow depends on long negative prompts, you'll need to adjust.

That said, SDXL still has the deepest ecosystem of all, with years of checkpoints and LoRAs. If your work depends on a specific fine-tune or style, see our guide to [using Civitai models and LoRAs](/tutorials/how-to-use-civitai-models-and-loras-in-automatic1111-2023/) before switching.

**Winner: Flux** (vs SD3); **SDXL** still leads overall.

## Which should you choose?

**Choose Flux.1 dev if:**
- You want the best open image quality and prompt following available right now.
- You need readable text in images.
- You have a strong GPU, or don't mind running a quantized version and waiting longer per image.
- Your use is personal, experimental, or permitted under its license.

**Choose Flux.1 schnell if:**
- You want Flux's prompt adherence with faster generation.
- You need a permissive license for commercial projects.
- You're fine with somewhat less fine detail than dev.

**Choose SD3 Medium if:**
- Your GPU can't reasonably run Flux, even quantized.
- Your prompts focus on landscapes, objects, or design work rather than people.
- You're comfortable with Stability's revised license and want to stay in their ecosystem.

**Stay on SDXL if:**
- Your workflow depends on specific fine-tuned checkpoints, LoRAs, or ControlNets that don't exist for the newer models yet.

## Bottom line

As of September 2024, Flux is the open image model to beat. It wins on quality, anatomy, text, and momentum. SD3 Medium's main advantages are lighter hardware requirements and a clearer commercial license than Flux dev, but its anatomy problems and thin ecosystem make it hard to recommend as a main model. Stability has said improved SD3 models are on the way, so this may change. For now, most local users should install Flux and keep SDXL around for the fine-tunes they rely on.

If you're still deciding between open models and a hosted service, our [Midjourney vs Stable Diffusion comparison](/compare/midjourney-vs-stable-diffusion/) covers that tradeoff.
