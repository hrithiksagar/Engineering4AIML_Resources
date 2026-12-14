# 08 · Books

Book-length references, in the order they are most useful. The three-book trilogy is the one Prof. Ravi Kiran recommends reading **line by line**: the slower you read, the more efficient you become.

| # | Book | Why it matters | Companion code / site |
|---|---|---|---|
| 01 | [Programming Massively Parallel Processors, 4th ed.](01_Programming-Massively-Parallel-Processors_4th-ed_Hwu-Kirk-El-Hajj.pdf) (Hwu, Kirk, El Hajj; 555 pages) | The standard CUDA/GPU programming text, referenced by GPU MODE and the UIUC GPU teaching kit. Background for FlashAttention, kernel fusion and the roofline reasoning in [`04_Training_and_Inference_at_Scale`](../04_Training_and_Inference_at_Scale/README.md). | [GPU MODE on YouTube](https://www.youtube.com/@GPUMODE), [UIUC GPU course](http://gputeachingkit.hwu.crhc.illinois.edu/) (may need VPN) |
| 02 | [An Engineer's Guide to LLMs: End-to-End Framework for Production-Ready LLMs](02_An-Engineers-Guide-to-LLMs_LLM-Twin-handbook_Decoding-ML.pdf) (Decoding ML, 28 pages, saved Feb 2025) | Condensed handbook of the *LLM Twin* course: data gathering to LLMOps. | [Original blog](https://medium.com/decodingml/an-end-to-end-framework-for-production-ready-llm-systems-by-building-your-llm-twin-2cc6bb01141f) |
| 03 | [Machine Learning Engineering Open Book](03_Machine-Learning-Engineering-Open-Book_Stas-Bekman.pdf) (Stas Bekman, 319 pages) | Practical guide to training large models: hardware, networking, debugging, SLURM, scalability. The original note calls it "pure gold" once you have read the Ultra-Scale and DeepSpeed material. | [Latest version on GitHub](https://github.com/stas00/ml-engineering) |
| 04-06 | **End-to-End AI Engineer trilogy** (below) | Build an LLM, use LLMs, and ship AI applications. | |

## End-to-End AI Engineer trilogy

Details also in [`End-to-End_AI_Engineer_Trilogy/README.md`](End-to-End_AI_Engineer_Trilogy/README.md).

1. [Build a Large Language Model (From Scratch)](End-to-End_AI_Engineer_Trilogy/01_Build-a-Large-Language-Model-From-Scratch_Sebastian-Raschka.pdf) by Sebastian Raschka (370 pages). Code: [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch). Official discussion forum: [Manning liveBook](https://livebook.manning.com/forum?product=raschka&page=1).
2. [Hands-On Large Language Models](End-to-End_AI_Engineer_Trilogy/02_Hands-On-Large-Language-Models_Jay-Alammar-and-Maarten-Grootendorst.pdf) by Jay Alammar and Maarten Grootendorst (598 pages). Code: [HandsOnLLM/Hands-On-Large-Language-Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models).
3. [AI Engineering: Building Applications with Foundation Models](End-to-End_AI_Engineer_Trilogy/03_AI-Engineering_Chip-Huyen.pdf) by Chip Huyen (991 pages). Code: [chiphuyen/aie-book](https://github.com/chiphuyen/aie-book).

## Not in the repo, but recommended in the notes
- *Machine Learning System Design Interview* (Goodreads link in the [original resource list](../10_Links_Posts_and_Videos/Original-numbered-resource-list_2024-2025.md), entry 52): interview-oriented system-design practice.
- Deep Learning books list: [letthedataconfess/Deep-Learning-Books](https://github.com/letthedataconfess/Deep-Learning-Books).

> The PDFs are third-party books kept for personal study. Check each publisher's terms before redistributing.
