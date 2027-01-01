# Asier Cabello

**R&D Engineer · Applied ML Research · Bilbao, Spain**

[Website](https://asiercabello.dev) · [LinkedIn](https://www.linkedin.com/in/asier-cabello/) · [GitHub](https://github.com/Txoka) · [Hugging Face](https://huggingface.co/Txoka)

**Best with:** Python · PyTorch · Model training and evaluation · Embeddings and similarity search · Efficient inference · Linux

**Also worked with:** Transformers · TRL · FAISS · ONNX · C++ · Docker · .NET

> **TL;DR:** I develop models and build the systems needed to make them useful. At BMAT, I developed a compact audio fingerprinting Transformer and own the production fingerprint matcher, which I refactored to support embedding-based identification. Outside work, I've experimented with language-model preference alignment, reinforcement learning and probability calibration, and released models and open-source software.

## About me

I studied Data Science and AI at the University of Deusto and finished first in my cohort. I'm interested in understanding the fundamentals of what I build and solving hard problems with limited resources.

What I enjoy most is the moment an experiment changes my mind, especially when that makes something practical that previously seemed out of reach.

## Main achievements

### Making neural music fingerprinting practical

At BMAT, we thought embedding-based identification would be too expensive to run at scale on our existing infrastructure. I initially explored learning neural hashes for our existing matcher, but the simpler alternatives worked better.

Instead of rebuilding the entire system to test embedding search, I built a small FAISS prototype that connected embedding retrieval to our existing matching pipeline. It demonstrated that this direction was viable. I then refactored the matcher to support embedding-based fingerprinting end to end, built and deployed its FAISS retrieval path, and tuned its parameters empirically.

I also developed a compact frame-level audio Transformer, comparing triplet and multi-positive contrastive losses. It matched our CNN baseline at comparable precision and recall with fewer parameters and was better suited to CPU inference using ONNX. Embedding-based matching is now running in production.

### Redesigning a production service

In a separate metadata validation service, performance problems were initially approached as a matter of reducing CPU usage. Profiling revealed a scheduling and concurrency problem: requests could block one another because work was poorly distributed within each instance.

I redesigned per-request state to support concurrent threads within workers, introduced intra-instance load balancing and changed the process architecture to share model memory across workers.

In production, the refactor reduced **p99 latency by 74%, mean latency by 72% and infrastructure cost per request by 43%**, while serving 83% more requests per instance-hour, using 75–80% less memory and half as many workers.

### Evaluating language models against human decisions

I designed and built GPTQA, an LLM-based system for validating music metadata. It showed approximately 96% agreement with routine human QA on a sample of around 600 randomly selected records. I investigated disagreements through independent re-review, identified a failure mode involving related musical works, revised the prompt and tested it again on held-out data.

The evaluation informed which decisions to automate and which to retain for human review.

## Selected builds and experiments

| Project | What I built | Why it matters |
| --- | --- | --- |
| [GLEAM-Mixtral 8x7B](https://huggingface.co/Txoka/GLEAM-Mixtral-8x7B-Instruct-v2.0) | Limited-data preference alignment pipeline; DSPy pairwise LLM judge, synthetic preference data and ORPO fine-tuning. | Explores how far 300 seed preferences can take alignment and how alignment affects other capabilities. |
| [Credence](https://github.com/ollaya-dev/ollaya/releases/tag/v0.12.1) | Two Gemma 4 decision-model fine-tunes, including a calibrated variant, using supervised candidate-distribution tuning. | Experiments with decision quality and whether predicted probabilities reflect observed outcomes. |
| [Llama 3.2 3B GRPO](https://huggingface.co/Txoka/Llama-3.2-3B-gsm8k-reasoning) | Post-training on GSM8K with 4-bit LoRA, numeric answer verification and rewards for shorter correct reasoning. | Tests reward design for reasoning efficiency. |
| [Ollaya](https://github.com/ollaya-dev/ollaya/pull/52) | Added image support to the inference path and checked decision parity with the reference implementation. | Open-source contribution that extends a shipped decision-model runtime. |
| [Discord voice-cloning TTS bot](https://github.com/Txoka/discord-cloner-tts) | A bot that can clone your voice and relay your text messages into voice chats, with batching and per-server playback scheduling. | Makes a speech model usable in a real-time application. |
| [Symphony C compiler](https://github.com/Txoka/symphony-c-compiler) | A C compiler for a custom instruction set, including optimization passes and self-hosting. | An experiment in building software under tight hardware constraints. |

<details>
<summary><b>Language-model experiment results</b></summary>

**GLEAM:** The objective was preference alignment, not improving benchmark performance. I built a pairwise judge with DSPy, optimized its few-shot examples and used it to select synthetic preference pairs from 300 seed examples. After ORPO fine-tuning, the same automated evaluator preferred GLEAM over the original Mixtral in 59.1% of held-out comparisons.

Separate capability regression tests (5-shot TinyBenchmarks) showed MMLU 66.8% → 65.5%, WinoGrande 80.7% → 79.5%, HellaSwag 87.4% → 77.8% and ARC 69.0% → 50.6%. The alignment result therefore doesn't imply a general capability improvement.

**Credence:** Default Credence reached 74.12% public macro accuracy compared with 73.46% for Winnow-E4B. Typed-decision accuracy was essentially unchanged (72.35% vs 72.30%). The calibrated variant reduced public-set expected calibration error from 7.09% to 3.74%, but increased it on typed decisions from 2.51% to 4.63%.

</details>

## Experience

- **BMAT | R&D Engineer (2025–present):** Model development, music identification, audio fingerprint matching and retrieval, LLM-assisted QA and production ML systems.
- **Azterlan | Developer / Data Scientist (2022–2024):** Computer vision for metallography, predictive models for metal quality and .NET applications with AI features.
- **Private programming tutor (2020–2024):** Taught programming and algorithms to university students.
- **University of Deusto | BSc Data Science & AI (2020–2024):** Extraordinary Degree Award for the highest academic record in my cohort; highest distinction on my final degree project.

### Publications

- [AI-Generated Music Detection in Broadcast Monitoring](https://arxiv.org/abs/2602.06823), ICASSP 2026. Co-author; contributed to the AI-OpenBMAT dataset and experimental design and implemented a baseline detection system.

## How I work

- **What excites me:** Experimentation at the frontier of knowledge, finding the assumption that is limiting our approach and being able to build something useful once that assumption changes.
- **How I investigate:** Start with a concrete question and a strong baseline. Try the smallest experiment that can distinguish the alternatives. If the results disagree with my initial intuition, change direction.
- **What I value:** Technical depth, curiosity, ownership and measurable impact. I want to understand why something works and when it stops working.

Outside work, I run my own homelab, with a dedicated server, a separate Wi-Fi access point, a custom router and optical network terminal, all backed by UPS power. I self-host services and manage the infrastructure myself. I also enjoy explaining technical ideas to other people.

## My vision

Over the next five years, I want to become someone capable of designing and training state-of-the-art models, developing new techniques and loss functions, and taking those ideas all the way to production. I'd like to work in a team where I can take real ownership of research and engineering and learn from people who are pushing the limits of what's possible.

One question I'm particularly interested in is how a model can learn when it has enough evidence to make a decision, and when it should defer or seek additional information.
