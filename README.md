# Woobeen Back

### On-device / Edge AI engineer. I ship LLMs on phones and make them faster.

**Remote roles from February 2027** · [Email me](mailto:woobin3069@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bwbai)

<img src="assets/speed.svg" alt="15% faster than stock llama.cpp on one model (OLMoE-1B-7B), 2021 phone: 27.2 vs 23.7 tokens per second." width="360">

<sub>Tokens/s, OLMoE-1B-7B, same phone and model file, +3.2% perplexity (measured on a laptop) · [logs](https://github.com/hoeio/vollie#results-at-a-glance)</sub>

- **AI Lead, Peekaboolabs:** led the AI for [Ollie](https://apps.apple.com/kr/app/ollie-private-ai-talk/id6740768187), a private chat app that runs on the phone
- **Lead AI Engineer, Eighty 8 Nine (UK):** launched [Noodle4](https://web.archive.org/web/20240430172023/https://www.noodle4.com/) with 3 frontend/backend engineers
- **Open source:** [llama.cpp GPU kernel PR](https://github.com/ggml-org/llama.cpp/pull/31378) (open, awaiting review)
- **Try it:** [Vollie, my speed app](https://play.google.com/store/apps/details?id=com.insaneutils.vollie)

I set the goals, run the phone tests and make the decisions. AI agents write much of the code.

<details>
<summary><b>Experience, education and skills</b></summary>

| When | Role | What I did |
|---|---|---|
| Aug 2025 – Feb 2027 | Mandatory military service, Korea | Built automation tools used by 30+ personnel; built Vollie |
| Dec 2024 – Jul 2025 | **AI Lead**, Peekaboolabs (Seoul) | All AI, MLOps and compression for on-device products: Ollie and its [open-source SDK](https://pub.dev/packages/lora_sdk) |
| Aug – Dec 2024 | Freelance AI Engineer | Computer vision, on-device personalization, screen agent |
| Feb 2023 – Aug 2024 | **Lead AI Engineer**, Eighty 8 Nine (UK, remote) | Launched [Noodle4](https://web.archive.org/web/20240430172023/https://www.noodle4.com/) with 3 frontend/backend engineers; visual Q&A, LLMs, AWS deployment |
| Jul 2020 – Nov 2021 | Volunteer, Latitude / AI Dungeon (US, remote) | Model-compression experiments, while in high school |

**Education:** Kyung Hee University, Industrial and Management Systems Engineering (2023–, on leave for military service) · Korea Digital Media High School, Hacking Defense

**Inference:** llama.cpp (C/C++), GGML/GGUF, Metal, Android NDK, ONNX Runtime, LiteRT, Core ML<br>
**Models:** quantization, distillation, pruning, LoRA fine-tuning, VQA, YOLO, Stable Diffusion<br>
**Stack:** Python, JavaScript, Flutter, PyTorch, TensorFlow, AWS, GCP

</details>

<details>
<summary><b>Projects and evidence</b></summary>

- **[Vollie](https://github.com/hoeio/vollie):** C/C++ kernel patches to llama.cpp, with targets set before each test. 27.21 vs 23.68 tokens/s on OLMoE-1B-7B (target: 25; separate sessions, same day; 1 of 10 runs below target). It missed the target on Granite, a second model. The next goal, 12 tokens/s on three dense 7B models, is not met (best 7.55 / 6.44 / 6.53).
- **[llama.cpp PR](https://github.com/ggml-org/llama.cpp/pull/31378)** (open, not merged): Apple GPU kernel that matches CPU results exactly; 5.28 vs 30.0 ms on the CPU at 32,768 tokens, about even at 512 and below.
- **[Lora-SDK](https://pub.dev/packages/lora_sdk):** the on-device LLM SDK behind Ollie, [Product Hunt #3 of the day](https://www.producthunt.com/products/lora-2/awards).
- **[RAGME](https://github.com/hoeio/RAGME):** offline document assistant for macOS with cited answers ([tested on a made-up corpus, judged by AI](https://github.com/hoeio/RAGME/blob/main/eval/RESULTS.md)).
- **[Compression](https://github.com/hoeio/test-ondevice):** EXAONE 3.5 2.4B, 35% smaller than the public 8-bit (Q8_0) file, with 2.4% higher English perplexity (one of ten variants, all reported).
- **Research side projects:** [ChatFLY](https://github.com/hoeio/ChatFLY) and [NeuralPet](https://github.com/hoeio/neuralpet), fly-brain simulations, with negative results reported.

</details>

<details>
<summary><b>Research and awards</b></summary>

- Poster, ACM ICAIF 2024 workshop AI4F, second author ([OpenReview](https://openreview.net/forum?id=av3zeO8K7h))
- Korean Data Analysis Society, Summer 2024 conference: time-lag prediction with language models
- 13 competition awards, mostly AI and data, 2020–2023, including Grand Prizes at Data Creator Camp (2020) and a Korea University pediatric X-ray data assignment (2022)
- Army Ideathon award (2026)

</details>
