<div align="center">

# Parallax Labs

**AI since 2026.**

Small models. Big reasoning.

[![HuggingFace](https://img.shields.io/badge/HuggingFace-parallaxlabs-white?style=flat-square&logo=huggingface&logoColor=black&labelColor=white)](https://huggingface.co/parallaxlabs)
[![Website](https://img.shields.io/badge/Website-labs.parallaxstudios.xyz-white?style=flat-square&labelColor=white)](https://labs.parallaxstudios.xyz)
[![Parent](https://img.shields.io/badge/Parallax%20Studios-parallaxstudios.xyz-white?style=flat-square&labelColor=white)](https://parallaxstudios.xyz)

</div>

---

## What we do

Parallax Labs is the AI research division of **Parallax Studios**. We build small language models that reason like ones hundreds of times their size.

Our work is guided by one rule: **every model we ship must run on hardware people actually own.** That means a hard ceiling of 15 billion parameters for local models, quantizations that fit on consumer GPUs, and a design philosophy that prioritizes accessibility over benchmark scores.

We don't chase benchmark numbers, we chase capability.

---

## Our models

### Parallax 2 Mini
Parallax 2 Mini is a small, yet powerful and fast model, able to run on many types of devices. It is optimal for daily use and questions, with speed and cost in mind.

| | |
| :--- | :--- |
| **Parameters** | 4B |
| **Base** | Qwen 3.5-4B |
| **Context** | 262K supported |
| **Quantizations** | Q8_0, Q6_K, Q4_K_M, Q3_K_M |
| **Minimum RAM** | ~2.6 GB (Q3_K_M) |
| **Repo** | [`parallaxlabs/parallax-2-preview`](https://huggingface.co/parallaxlabs/parallax-2-mini) |

### Parallax 2
Parallax 2 is the most powerful model in the Parallax 2 family, it prioritizes capability, and is able to run on devices with over ~4-5GB memory. It is optimal for more complex tasks where speed isn't as big of a matter.

| | |
| :--- | :--- |
| **Parameters** | 9B |
| **Base** | Qwen 3.5-9B |
| **Context** | 262K supported |
| **Quantizations** | FP16, Q8_0, Q6_K, Q5_K_M Q4_K_M, Q2_K |
| **Minimum RAM** | ~4 GB (Q2_K) |
| **Repo** | [`parallaxlabs/parallax-2-preview`](https://huggingface.co/parallaxlabs/parallax-2-mini) |

### Coming soon

- **Parallax 2.1 Plus** - A model above our standard tier, but below the next gen Pro.
- **Parallax 2.1 Pro** - Our 27 billion parameter super-flagship model, designed for the hardest of tasks, and groundbreaking local intelligence.
- **Parallax 2.1 ????** - A secret model we can't reveal to you yet, it's going to be a good one!

---

## Our Values

**Local-first.**
We design our models to run effortlessly on local hardware with no issues. Absolutely no cloud service is required, no matter if you have an enthusiast GPU, a laptop with a half-decent CPU, or a cheap GPU with at least 8GB of VRAM, you can run Parallax models.

**Small by design.**
Our models are designed by choice to be small, to ensure that no matter your level of hardware, whether it be low-end, consumer, or enthusiast, you can run our models.

## Get started

### Parallax App
[ Download Parallax App](https://github.com/Parallax-Labs-AI/app/releases/latest) for the best experience with our models, and access to our specialized tools like Parallax Squadron (beta) and soon Parallax Pilot, you'll need the Parallax App. Parallax App is designed to automatically handle the annoying parts of setting up local AI inference, like the right runtime, the right models, and more. It finds the right amount of tokens, the right runtime, the right model, and more just for you. Parallax App will also get access to future Parallax models sooner than other platforms.
