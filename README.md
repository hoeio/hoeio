# Woobeen Back

**On-device AI engineer. I make LLMs run fast on phones and laptops, and I check my own claims.**

**Looking for:** remote roles in on-device / edge LLM inference, model compression, or mobile AI<br>
**Available:** February 2027 · Seoul, remote, UTC-aligned<br>
**Contact:** [woobin3069@gmail.com](mailto:woobin3069@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bwbai)

## At a glance

- **Shipped on-device AI:** owned every model and all MLOps behind [Ollie](https://apps.apple.com/kr/app/ollie-private-ai-talk/id6740768187), a private chatbot that runs on the phone (Product Hunt Product of the Week #3).
- **Made inference faster:** patched llama.cpp so a 7B mixture-of-experts model generates 27.2 tokens/s on a 2021 phone, against 23.7 for stock under the same conditions, at +3.2% perplexity (within a preset budget).
- **Led a team:** 4 engineers, to the launch of an AI product at a UK company.
- **Recognized:** 13 AI and data competition awards (2020–2023) and a poster at an ACM ICAIF 2024 workshop (second author).

## Experience

| When | Role | What I did |
|---|---|---|
| Aug 2025 – Feb 2027 | Mandatory military service, Korea | Built automation tools used by 30+ personnel; built Vollie |
| Dec 2024 – Jul 2025 | **AI Lead**, Peekaboolabs (Seoul) | All AI, MLOps and compression for on-device products: Ollie and its [open-source SDK](https://pub.dev/packages/lora_sdk) |
| Aug – Dec 2024 | Freelance AI Engineer | Computer vision, on-device personalization, screen agent |
| Feb 2023 – Aug 2024 | **Lead AI Engineer**, Eighty 8 Nine (UK, remote) | Led 4 engineers to launch [Noodle4](https://web.archive.org/web/20240430172023/https://www.noodle4.com/); visual Q&A, LLMs, AWS deployment |
| Jul 2020 – Nov 2021 | Volunteer, Latitude / AI Dungeon (US, remote) | Model-compression experiments, while in high school |

**Education:** Kyung Hee University, Industrial and Management Systems Engineering (2023–, on leave for service) · Korea Digital Media High School, Hacking Defense

## Selected work

### [Vollie](https://github.com/hoeio/vollie): faster LLMs on an old phone · [Google Play](https://play.google.com/store/apps/details?id=com.insaneutils.vollie)

<img src="assets/hero.svg" alt="20.51 tokens per second: a 7B model on a 2021 phone, against 9.4 for stock llama.cpp. Only the runtime changed." width="100%">

<sub>First campaign, on one model (Granite-4.0-H-Tiny). The two bars were measured on different days, and a later run read 11.46, so treat the ratio with care ([details](https://github.com/hoeio/vollie#honest-limits)). The 27.2 vs 23.7 result above is the like-for-like one (OLMoE-1B-7B).</sub>

C/C++ CPU-kernel work on llama.cpp, measured on a real device, with quality budgets fixed in advance. The harder next goal, 12 tokens/s on three dense 7B models, is not met: best so far is 7.55 / 6.44 / 6.53.

### [RAGME](https://github.com/hoeio/RAGME): private document assistant for macOS

Answers from your documents with citations, writes Word files and does file tasks, with network access blocked. Median first token 1.69 s on answered questions; 0.98+ faithfulness on a held-out set ([a made-up corpus, judged by AI](https://github.com/hoeio/RAGME/blob/main/eval/RESULTS.md)).

### [llama.cpp pull request](https://github.com/ggml-org/llama.cpp/pull/31378): Metal GPU kernel (open, awaiting review)

A kernel for `GET_ROWS_BACK` that matches CPU results exactly and is about 6× faster than the CPU at the largest tested size (32,768 tokens).

### [Model compression](https://github.com/hoeio/test-ondevice)

EXAONE 3.5 2.4B at 35% smaller than its public Q8_0, for +2.4% English perplexity (best of ten variants; all are reported).

## Skills

**Inference:** llama.cpp (C/C++), GGML/GGUF, Metal, Android NDK, ONNX Runtime, LiteRT, Core ML<br>
**Models:** quantization, distillation, pruning, LoRA fine-tuning, VQA, YOLO, Stable Diffusion<br>
**Stack:** Python, JavaScript, Flutter, PyTorch, TensorFlow, AWS, GCP

## How I work

AI agents write much of my code. I set the rules, run every phone test, and decide what counts. Goals and pass marks are fixed before a run, and failures and withdrawn claims stay on the record ([rules](https://github.com/hoeio/vollie/blob/main/RULES.md)).

---

More detail for technical readers:

<details>
<summary><b>How I work with AI</b></summary>

- **They stop and ask.** In [ChatFLY](https://github.com/hoeio/ChatFLY), more than ten decision records show the agent laying out options and me choosing, before the run.
- **They cannot bend the rules.** Agents drift toward making an experiment pass: a run planned on a cleaned phone (withdrawn, R11), a quality budget widened after the result (declined, Nov 5), a speedup from a bad control (withdrawn, R25). The rules are in [`RULES.md`](https://github.com/hoeio/vollie/blob/main/RULES.md).
- **Failures stay on the record.** Failed gates, withdrawn claims, and a same-day control showing my headline number did not hold on a later day (R57).
- **Outside my field.** In [a pure-math project on the Hodge conjecture](https://github.com/hoeio/FERMAT-HODGE-CLASSES-AS-WEIL-CLASSES-OF-CYCLIC-COVERS), a field I have no training in, I directed Claude to computer-checked results on the abelian varieties behind Fermat Hodge classes, written up in two manuscripts accepted on rStation ([201](https://rstation.ai/problems/hodge_conjecture/papers/201), [206](https://rstation.ai/problems/hodge_conjecture/papers/206)). Acceptance there is by AI reviewers, not peer review, and no human mathematician has checked the work. It did not reach its target case, which someone else proved first; [the status file](https://github.com/hoeio/FERMAT-HODGE-CLASSES-AS-WEIL-CLASSES-OF-CYCLIC-COVERS/blob/main/STATUS.md) lists the prior work it missed and the errors it made.
- **Fast, with checks.** Vollie's second campaign went from R50 (Nov 13) to a scored R70 (Nov 21); ChatFLY went through eight gated phases in four days.

</details>

<details>
<summary><b>Experience in detail</b></summary>

### Mandatory Military Service — Republic of Korea Army
*Aug 2025 – Feb 2027*

- Built internal automation tools for an artillery brigade, used by 30+ personnel.
- Won an Army Ideathon award (2026); completed the KAIST SW Education Center AI-SW course for ROKA (2026).

---

### AI Lead — Peekaboolabs
*Dec 2024 – Jul 2025 · Seoul, on-site · 4-person seed-stage startup, accepted to Smilegate's Orange Planet (Apr 2025); a ₩500M seed round was announced in Nov 2025, after my departure*

**Scope:** owned every AI model, all MLOps, and model compression for the company's on-device products.

**Shipped:**

- **[Ollie](https://apps.apple.com/kr/app/ollie-private-ai-talk/id6740768187)**, an on-device AI chatbot. [Product Hunt](https://www.producthunt.com/products/lora-2) Product of the Week #3.
- **[Lora-SDK](https://pub.dev/packages/lora_sdk)**, the on-device LLM SDK behind Ollie, open-sourced as a Flutter package (few packages could run on-device models in Flutter).
- **[Carve](https://web.archive.org/web/20250622214924/https://carve.peekaboolabs.ai/)** (site as of Jun 2025), an on-device AI optimization platform: 100+ waitlist, a "BBB" technology rating from KIBO (Korea Technology Finance Corporation).

**Also:**

- Converted open models to GGUF/GGML or TFLite and tested them on real phones (e.g. EXAONE 3.5, Gemma 3, Llama 3.2, Mistral 7B), and compressed the originals with several techniques.
- Used usage data from the live app to see that demand was strongest among users on modest phones without NPU support, so I targeted models under 2–3 GB. Ollie came out of that.
- Ran models on-device across every project: ONNX Runtime (first, in a mobile photo-editing app), then GGUF with llama.cpp after moving to Flutter, plus Core ML on iOS and LiteRT on Android. Worked on Core ML and NPU (Snapdragon, Exynos) optimization.
- Worked with Intel and LG on on-device AI projects. Part of the Korea University Startup Station (KUBS) and Seoul Startup Hub × 500 Global expansion program cohorts.
- Hired after a freelance project with the founder.

---

### Freelance AI Engineer
*Aug – Dec 2024 · remote*

- **Livestock monitoring:** a YOLO-based vision system that flags abnormal animal behavior. *Working system.*
- **On-device personalization:** fine-tuned Stable Diffusion on a user's selfies with several LoRA approaches to generate images on the phone. *Prototype.*
- **Screen agent:** a vision model finds UI elements on a computer screen and Selenium clicks them. *Working system.*

---

### Lead AI Engineer — Eighty 8 Nine (later Technical Adviser)
*Feb 2023 – Aug 2024 · remote, UK · full-time alongside university studies*

- Led 4 engineers to launch **[Noodle4](https://web.archive.org/web/20240430172023/https://www.noodle4.com/)** (site as of Apr 2024), an AI service that matches brands with influencers and reviews submitted video ads.
- Owned VQA and LLM development and MLOps deployment, working with 3 frontend/backend engineers. Researched newer Llama-based VQA approaches and put them into production.
- Built the content-review system with ViLT, LLaVA, and qllama (VQA was the main challenge); added a basic defense against influencers gaming the review (inserting content or other tricks to pass the AI check or inflate scores); deployed on AWS.

---

### Volunteer contributor (unpaid) — Latitude / AI Dungeon
*Jul 2020 – Nov 2021 · remote, US · while in high school*

- Joined by sending the team a technical proposal; ran model-compression experiments (distillation, quantization, pruning).

</details>

<details>
<summary><b>Projects</b></summary>

### Vollie

- Speed comes from a router-weight expert-skip rule, a two-stage output head, a sampler fast path, and a fused expert kernel. The bit-identical part of the runtime alone gives 12.0.
- Got OpenCL running on the Adreno 660 GPU after diagnosing three blockers (an OpenCL 2.0 mismatch, lost native logs, a kernel-compiler bug), then measured it at 0.7–2.9 tok/s, always below the CPU. Serving stays on the CPU, with a self-check that falls back if a driver misbehaves.
- Saves the model's state after each reply, so a follow-up does not re-read the whole chat.
- Wrote up what did not help next to what did: draft-model speculation (0.48–0.76× the plain rate on the phone), n-gram, EAGLE-3 and MTP drafting, early exit (+2.5% perplexity for the cheapest layer), and several cache and kernel ideas.
- Reading the numbers, campaign 1: median of 10 runs on one phone and one model file (Granite-4.0-H-Tiny), +1.91% perplexity (budget +2%, hard limit +20% over F16). Stock 9.4 is from Nov 4 and Vollie 20.51 from Nov 8; the bit-identical runtime alone reads 12.0. On Nov 14 the same app and test printed 11.46 because the phone's page cache was smaller that day. [Check it without a phone](https://github.com/hoeio/vollie/blob/main/tools/reproduce.sh).
- Reading the numbers, campaign 2 (closed Nov 21): goal 25 tok/s on stock weights within a +5% budget. OLMoE-1B-7B: median 27.21 tok/s (1 of 10 runs below 25.0), +3.2% perplexity (host), against 23.68 for stock llama.cpp in the same session, which was higher than I had predicted. Granite-4.0-H-Tiny: 23.21, not met. Power saving off, one phone, and the run began warm, a deviation the report states.
- Campaign 3 (open since Nov 21): goal 12 tok/s on each of Yi-1.5-6B, Llama-2-7B and DeepSeek-LLM-7B within a +5% perplexity budget; all three must pass. Best measured decode is 7.55 / 6.44 / 6.53 tok/s with a faster bit-identical dot product (R86, Dec 24, medians of 6); stock llama.cpp read 6.24 / 4.67 / 4.75 on an earlier day (R73b, Dec 3), so the two are not a same-session comparison. Skipping weight columns stayed inside the quality budget on a laptop but missed its speed lines on the phone. The next step, R89, splits real decoding between CPU and GPU; its predicted 1.04–1.12× is still below the goal. By the project's own estimate no known combination of methods reaches 12 on all three. The goal stays as set. [Status](https://github.com/hoeio/vollie/blob/main/campaigns/03-dense15-5pct/STATUS.md).
- The [Android app on Google Play](https://play.google.com/store/apps/details?id=com.insaneutils.vollie) offers both runtimes, C1 (campaign 1) and C2 (campaign 2), so anyone can try either on their own phone and send back a report.

---

### Compression at Peekaboolabs

| Model | Size vs. public Q8_0 | Perplexity change |
|---|---|---|
| EXAONE 3.5 2.4B | 35% smaller (1.84 GB vs 2.84 GB) | +2.4% English, +3.2% Korean |
| Gemma 3 1B | 25% smaller | +2% English, +7% Korean |

<sub>The two best of ten compressed files; [the report](https://github.com/hoeio/test-ondevice) lists all ten, including one 3B variant at +453% English perplexity. llama.cpp on WikiText-2 and a Korean Wikipedia sample, context 512, first 30 chunks, so differences of a few percent are within noise. Reference is Q8_0, not FP16. Re-run on a Mac in Nov 2026.</sub>

---

### Fly mushroom-body research

- **[ChatFLY](https://github.com/hoeio/ChatFLY):** eight simulated flies hold a 300-turn Toki Pona conversation, with replies exactly right 99.7% of the time on new test seeds (synthetic wiring, rate model; controls and failed gates are in the repo). On real Tatoeba sentences (Phase 9) it scores 1.000 on test seeds, but two no-KC controls stayed above 0.5, so those gates are not passed. Phase 10, in progress, tests how much the fly remembers: a sparser Kenyon-cell code doubled it to ~600 facts and passed its gate; eight memory flies behind a router fly hold ~1,200 facts at 0.999, a gate missed by two questions on one seed.
- **[NeuralPet](https://github.com/hoeio/neuralpet):** pre-registered plans and 20+ seeds; real fly wiring did not beat a degree-preserving shuffle ([report](https://github.com/hoeio/neuralpet/blob/main/reports/FINAL.md)).
- Both were built with AI coding assistance; see each repo's `CLAUDE.md`.

---

### Other builds

- **[RAGME](https://github.com/hoeio/RAGME):** llama.cpp with Gemma 4 E4B, bge-m3 and a reranker, all local. Moving or deleting a file waits for your click, and there is no send function. Held-out faithfulness 0.98–0.99 and median first token 1.69 s on answered questions (M4 Pro, 24 GB); a final answer often takes longer (median 36.7 s when it takes a second look).
- **[Run My Town](https://github.com/hoeio/run-my-town):** a pixel-art village that runs itself: residents work, vote, gossip and go to court. Flutter and Flame, on Android, iOS and the web, works offline.
- **[Nebulon](https://github.com/hoeio/nebulon):** a local world-building tool where the map, timeline and wiki follow one year slider. Optional Gemini co-writing; each world is one JSON file.
- **[Clawd Companion](https://github.com/hoeio/clawd-code):** a 3D Clawd that sits next to Claude Code, watches the session and talks about it out loud. Unofficial fan project.
- **[Boy to Ballon](https://play.google.com/store/apps/details?id=com.insaneutils.boytoballon):** a soccer career simulation with fictional clubs and leagues, published on Google Play as InsaneUtils.

---

### Open source

- [llama.cpp #31378](https://github.com/ggml-org/llama.cpp/pull/31378): a Metal kernel for `GET_ROWS_BACK`, with F16 gradients, tested on an M4 Pro with `test-backend-ops` (all cases pass). Rewritten on Dec 17 as a stable counting sort of the gradient rows, so each output element is written once in the CPU's add order and the results match the CPU exactly. It beats the CPU from 2,048 tokens up (5.28 vs 30.0 ms at 32,768, down from 105 ms in the first version) and is about even at 512 and below, where writing the 524 MB output dominates. Waiting for maintainer review.

</details>

<details>
<summary><b>Research, awards, education</b></summary>

### Research

- **AI4F — 1st Workshop on LLMs and Generative AI for Finance, ACM ICAIF 2024 (Nov 14, 2024), poster accepted** ([OpenReview](https://openreview.net/forum?id=av3zeO8K7h)): *Enhancing Portfolio Rebalancing Timing Using GPT: A Macroeconomic Indicator Approach.* An LLM plus a quantitative pipeline that reads macroeconomic indicators to time rebalancing, with backtesting. Second author.
- **Korean Data Analysis Society, Summer 2024 conference:** *Time-lag Prediction Using Language Models for Events Leading to the U.S. Presidential Election* — predicts the time lag between linked political events from timelines.
- **[SKKU LAMDA Lab R&E (2021–2022)](https://web.archive.org/web/20261031145539/https://sites.google.com/site/hyoh79/research), as a high school student:** Hybrid Attention Unet++, SNN-Transformer, NFT abuse detection.

---

### Awards — 13 AI and data competition awards, 2020–2023

| Year | Award |
|---|---|
| 2020 | Data Creator Camp — Grand Prize |
| 2020 | Gyeonggi-do Data Industrial Manpower Training Project — Grand Prize |
| 2020 | Seoul National Univ. TCE × AI Code Fair — Excellence Prize |
| 2021 | Data Creator Camp — Top Prize |
| 2021 | Hanyang Univ. Artificial Intelligence Task — Grand Prize |
| 2021 | Yonam Institute of Technology Prediction Contest, High School League — Grand Prize |
| 2021 | Gaion New Business Using Trading Big Data — Award |
| 2021 | Korea Power Exchange Public Data Application — Award |
| 2022 | Intflow Creative Hackathon, NIA75 AI Contest — Gold Prize (livestock estrus-sign detection) · press: [Hankook Today](https://www.hantoday.net/news/articleView.html?idxno=37006), [AI Times](https://www.aitimes.com/news/articleView.html?idxno=148418) |
| 2022 | Korea Univ. Pediatric X-ray Data Assignment — Grand Prize |
| 2022 | Pohang Technopark Quantum Computing AI SW Development Competition, Development (Problem-Solving) category — Award · press: [Newsworks](https://www.newsworks.co.kr/news/articleView.html?idxno=701430), [Jeonmae](https://www.jeonmae.co.kr/news/articleView.html?idxno=933035), [GB Prime News](https://www.gbprimenews.com/news/articleView.html?idxno=129507) |
| 2023 | Small Business Data Analysis and Utilization Contest, Service Development — Award |
| 2023 | KIMFT Innovation Idea Contest — Award |

*Rank names are English translations of the Korean originals.*

---

### Education

- **Kyung Hee University** — Industrial and Management Systems Engineering (2023–). On leave for mandatory military service (completes Feb 2027).
    - 1:1 Mentoring Program (2023–) · KHU Ambassador for CES (2023–2024)
- **Korea Digital Media High School** — Dept. of Hacking Defense (2020–2022)
    - Student Mentor, Machine Learning course (2021–2022) · Leader of a beginner ML study group (2022)
    - Mentor for AI development club "Fregic" (2021–2022) · AI advisor (NPC AI) for game development club "Cracker" (2021)
- **Other:** Rendezvous, AI research club — member and free-club leader (2020–2021) · Fregic, AI development club (2022) · KISTI Cyber Guardians (2021) · National Management Strategy Institute, Youth National Finance Master (2023–2024) · KAIST SW Education Center Military Personnel AI-SW course (2026)

</details>

<details>
<summary><b>Press</b></summary>

### Press

- [Peekaboolabs career site — company history (KO, archived)](https://web.archive.org/web/20261031150434/https://career.peekaboolabs.ai/history): how the founder met and hired me as its first team member, AI Lead.
- [Wowtale, Apr 2025 (EN)](https://wowtale.net/2025/04/25/240348/): Peekaboolabs accepted to Smilegate's Orange Planet.
- [Platum (KO)](https://platum.kr/archives/262349): Peekaboolabs selected for a global expansion program.
- [AI Times (KO)](https://www.aitimes.com/news/articleView.html?idxno=148418): Intflow NIA75 AI Contest award, livestock estrus-sign detection.

</details>
