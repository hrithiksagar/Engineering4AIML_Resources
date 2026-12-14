# 07 · Research Papers

All papers in one place, grouped by theme and numbered inside each group in a sensible reading order. Files that Hrithik read and marked up keep the suffix `highlighted-by-Hrithik`. The top-level topic folders ([`03`](../03_Transformers_and_LLMs/README.md), [`06`](../06_Vision_Language_and_Document_AI/README.md) and others) hold the handwritten notes that go with these papers and link back here.

**File naming:** `<Short-title>_<what>_<authors-or-org>_<year>_<arXiv-id>[_highlighted-by-Hrithik|_clean-copy].pdf`.

**Where the old folders went:** *Papers Shared by a peer in CVIT* → group 01; *Synthetic Data Generation Literature* (DOGE, Fox, Ferret v1/v2, Grad-CAM) → group 06; the unclear-named `Phi 3.5.pdf` is actually the Phi-3 report. Duplicates were **not deleted**: the highlighted and clean copies of DOGE and Qwen2-VL are both kept and labelled.

## 01 · Language-model foundations

The pretraining lineage from subword tokenisation to GPT-3 (originally the folder *Papers Shared by a peer in CVIT*, plus XLM). Numbered in suggested reading order. Plan days D13, D15.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [01_BPE-Subword-Units_Sennrich-Haddow-Birch_2015_arXiv-1508.07909.pdf](01_Language_Model_Foundations/01_BPE-Subword-Units_Sennrich-Haddow-Birch_2015_arXiv-1508.07909.pdf) | Sennrich, Haddow, Birch (2015/16). Applies byte-pair encoding to build subword vocabularies so NMT models can translate rare words. The basis of GPT-2/Llama-style tokenisers. | Pairs with the handwritten [GPT-2 tokenizer notes](../03_Transformers_and_LLMs/handwritten_notes/GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf). | D15 |
| [02_Attention-Is-All-You-Need_Vaswani-et-al_2017_arXiv-1706.03762.pdf](01_Language_Model_Foundations/02_Attention-Is-All-You-Need_Vaswani-et-al_2017_arXiv-1706.03762.pdf) | Vaswani et al. (2017). The Transformer: scaled dot-product attention, multi-head attention, sinusoidal positions, encoder-decoder with no recurrence. | Pairs with the handwritten [Transformer decoder notes](../03_Transformers_and_LLMs/handwritten_notes/Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf). | D13 |
| [03_GPT-1_Improving-Language-Understanding-by-Generative-Pre-Training_OpenAI-2018_highlighted-by-Hrithik.pdf](01_Language_Model_Foundations/03_GPT-1_Improving-Language-Understanding-by-Generative-Pre-Training_OpenAI-2018_highlighted-by-Hrithik.pdf) | OpenAI (2018). Generative pre-training of a Transformer decoder on unlabelled text, then discriminative fine-tuning with task-specific input transformations. | **Highlighted** (37 highlights, 52 underlines on pp. 1-8). Pairs with [GPT-1 handwritten notes](../03_Transformers_and_LLMs/handwritten_notes/GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf). | D15 |
| [04_BERT_Devlin-et-al_2018_arXiv-1810.04805.pdf](01_Language_Model_Foundations/04_BERT_Devlin-et-al_2018_arXiv-1810.04805.pdf) | Devlin et al. (2018). BERT: deep bidirectional encoder pre-trained with masked-language-modelling and next-sentence prediction. | Clean copy. | D15 |
| [05_GPT-2_Language-Models-are-Unsupervised-Multitask-Learners_OpenAI-2019_highlighted-by-Hrithik.pdf](01_Language_Model_Foundations/05_GPT-2_Language-Models-are-Unsupervised-Multitask-Learners_OpenAI-2019_highlighted-by-Hrithik.pdf) | OpenAI (2019). A 1.5B-parameter LM trained on WebText that performs tasks zero-shot: language models as unsupervised multitask learners. | **Highlighted** (32 highlights, 11 underlines, pp. 1-6). | D15 |
| [06_XLNet_Yang-et-al_2019_arXiv-1906.08237.pdf](01_Language_Model_Foundations/06_XLNet_Yang-et-al_2019_arXiv-1906.08237.pdf) | Yang et al. (2019). XLNet: permutation language modelling that keeps autoregressive training while seeing bidirectional context. | Clean copy. | D15 |
| [07_RoBERTa_Liu-et-al_2019_arXiv-1907.11692.pdf](01_Language_Model_Foundations/07_RoBERTa_Liu-et-al_2019_arXiv-1907.11692.pdf) | Liu et al. (2019). RoBERTa: shows BERT was under-trained; more data, longer training, dynamic masking, no NSP. | Clean copy. | D15 |
| [08_XLM_Cross-lingual-Language-Model-Pretraining_Lample-Conneau_2019.pdf](01_Language_Model_Foundations/08_XLM_Cross-lingual-Language-Model-Pretraining_Lample-Conneau_2019.pdf) | Lample and Conneau (2019). Cross-lingual LM pretraining: causal, masked and translation language-modelling objectives for multilingual encoders. | Relevant to Indic/multilingual work. Clean copy. | D15 |
| [09_T5_Exploring-the-Limits-of-Transfer-Learning_Raffel-et-al_2019_arXiv-1910.10683.pdf](01_Language_Model_Foundations/09_T5_Exploring-the-Limits-of-Transfer-Learning_Raffel-et-al_2019_arXiv-1910.10683.pdf) | Raffel et al. (2019). T5: casts every NLP task as text-to-text, with a large systematic study of objectives, data (C4) and scale. | Clean copy, 67 pages. | D15 |
| [10_ELECTRA_Clark-et-al_2020_arXiv-2003.10555.pdf](01_Language_Model_Foundations/10_ELECTRA_Clark-et-al_2020_arXiv-2003.10555.pdf) | Clark et al. (2020). ELECTRA: replaced-token detection, a sample-efficient discriminative pretraining task. | Clean copy. | D15 |
| [11_GPT-3_Language-Models-are-Few-Shot-Learners_Brown-et-al_2020_arXiv-2005.14165.pdf](01_Language_Model_Foundations/11_GPT-3_Language-Models-are-Few-Shot-Learners_Brown-et-al_2020_arXiv-2005.14165.pdf) | Brown et al. (2020). GPT-3 (175B): few-shot and in-context learning. 75 pages; the original file name joked 'kinda book'. | Clean copy (contents page only). | D22 |
| [12_HuggingFace-Transformers-library_Wolf-et-al_EMNLP-2020-demos.pdf](01_Language_Model_Foundations/12_HuggingFace-Transformers-library_Wolf-et-al_EMNLP-2020-demos.pdf) | Wolf et al. (2020). The Hugging Face Transformers library: design, model hub, tokenizers. | Clean copy. | tooling |

## 02 · LLM families and technical reports

Model reports: how Llama, OLMo, Phi, Qwen-Coder and DeepSeek-V2 are built (data, architecture, post-training). Plan days D22-D24.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [Llama-3.1_The-Llama-3-Herd-of-Models_Meta-2024_highlighted-by-Hrithik.pdf](02_LLM_Families_and_Technical_Reports/Llama-3.1_The-Llama-3-Herd-of-Models_Meta-2024_highlighted-by-Hrithik.pdf) | Meta (2024). *The Llama 3 Herd of Models*: 405B dense Transformer, 15T+ tokens, data curation, scaling laws, post-training (SFT, rejection sampling, DPO), multimodal and safety work. | **Heavily annotated**: about 305 highlights/notes on 42 pages, all within pp. 1-61. Page-1 legend: yellow = regular important points, purple = findings, blue = observations. Pairs with [handwritten Llama 3.1 notes](../03_Transformers_and_LLMs/handwritten_notes/Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf). | D22 |
| [Llama-3.2_Meta-blog-post_saved-web-page_2024-09_highlighted-by-Hrithik.pdf](02_LLM_Families_and_Technical_Reports/Llama-3.2_Meta-blog-post_saved-web-page_2024-09_highlighted-by-Hrithik.pdf) | Meta blog (25 Sep 2024), saved from the browser: lightweight 1B/3B text models and 11B/90B vision models for edge devices. | Highlighted (13 highlights, 2 red notes, pp. 2-6). | D25 |
| [OLMo_Accelerating-the-Science-of-Language-Models_AI2_2024_arXiv-2402.00838.pdf](02_LLM_Families_and_Technical_Reports/OLMo_Accelerating-the-Science-of-Language-Models_AI2_2024_arXiv-2402.00838.pdf) | AI2 (2024). OLMo: a fully open language model (data, code, weights, training logs). | Clean copy. | D22 |
| [Phi-3-Technical-Report_Microsoft_2024_arXiv-2404.14219.pdf](02_LLM_Families_and_Technical_Reports/Phi-3-Technical-Report_Microsoft_2024_arXiv-2404.14219.pdf) | Microsoft (2024). *Phi-3 Technical Report*: 3.8B phi-3-mini trained on 3.3T tokens that rivals much larger models. The file was named 'Phi 3.5' but the content is the Phi-3 report (arXiv 2404.14219). | Clean copy. | D22 |
| [Qwen2.5-Coder-Technical-Report_Alibaba-2024.pdf](02_LLM_Families_and_Technical_Reports/Qwen2.5-Coder-Technical-Report_Alibaba-2024.pdf) | Alibaba Qwen (2024). Code-specialised Qwen2.5 models and their data/training recipe. | Clean copy. | D22 |
| [DeepSeek-V2_Economical-MoE-Language-Model_DeepSeek-AI_2024_arXiv-2405.04434.pdf](02_LLM_Families_and_Technical_Reports/DeepSeek-V2_Economical-MoE-Language-Model_DeepSeek-AI_2024_arXiv-2405.04434.pdf) | DeepSeek-AI (2024). 236B-parameter MoE LLM with Multi-head Latent Attention (small KV cache) and DeepSeekMoE. | Clean copy; 52 pages. | D24 |

## 03 · Reasoning and RL

DeepSeek-R1 (GRPO, rule-based rewards, cold start, distillation). Plan day D24.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [DeepSeek-R1_Incentivizing-Reasoning-via-RL_DeepSeek-AI_2025_arXiv-2501.12948.pdf](03_Reasoning_and_RL/DeepSeek-R1_Incentivizing-Reasoning-via-RL_DeepSeek-AI_2025_arXiv-2501.12948.pdf) | DeepSeek-AI (22 Jan 2025). R1-Zero (pure RL with GRPO and rule-based rewards) and R1 (cold-start data, multi-stage RL), plus distillation into small models. | Full 22-page paper. Canonical copy. | D24 |
| [DeepSeek-R1_arXiv-2501.12948_html-print_truncated-single-page.pdf](03_Reasoning_and_RL/DeepSeek-R1_arXiv-2501.12948_html-print_truncated-single-page.pdf) | A one-page Safari print of the arXiv *HTML* page of the same paper, cut off after the introduction. | Superseded by the full PDF above; kept only because nothing was deleted in the restructure. | - |

## 04 · Fine-tuning and prompting

A 114-page fine-tuning survey and a prompting guide. Plan day D23.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [Ultimate-Guide-to-Fine-Tuning-LLMs_survey_CeADAR_2024_arXiv-2408.13296.pdf](04_Fine-tuning_and_Prompting/Ultimate-Guide-to-Fine-Tuning-LLMs_survey_CeADAR_2024_arXiv-2408.13296.pdf) | CeADAR (Aug 2024), 114 pages. Survey and practical guide to fine-tuning LLMs: pipeline, PEFT (LoRA/QLoRA), alignment (RLHF/DPO), multimodal and best practices, challenges. | Referenced in the original list as entry 40. Clean copy. | D23 |
| [Prompt-Engineering-for-ChatGPT_Quick-Guide_Ekin_2023.pdf](04_Fine-tuning_and_Prompting/Prompt-Engineering-for-ChatGPT_Quick-Guide_Ekin_2023.pdf) | Sabit Ekin (2023). *Prompt Engineering for ChatGPT*: techniques, tips and best practices. | Clean copy. | extra |

## 05 · Document AI and OCR

Layout-aware LLMs, OCR-free document VLMs, text segmentation and document QA datasets. Core to Round-2 style research discussion. Plan days D25-D27.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [DocLLM_Layout-Aware-Generative-LM_JPMorgan_2023_arXiv-2401.00908_highlighted-by-Hrithik.pdf](05_Document_AI_and_OCR/DocLLM_Layout-Aware-Generative-LM_JPMorgan_2023_arXiv-2401.00908_highlighted-by-Hrithik.pdf) | JPMorgan AI Research (2023). Layout-aware generative LM that uses bounding boxes (no image encoder) via disentangled spatial attention and text-infilling pretraining. | **Highlighted** (8 highlights, 16 underlines, pp. 1-7). Reviewed in Hrithik's [DocLLM slides](../06_Vision_Language_and_Document_AI/slides/DocLLM_literature-review-slides_by-Hrithik-Sagar.pdf). | D25 |
| [LayoutLLM_Layout-Instruction-Tuning_Alibaba_2024_arXiv-2404.05225_highlighted-by-Hrithik.pdf](05_Document_AI_and_OCR/LayoutLLM_Layout-Instruction-Tuning_Alibaba_2024_arXiv-2404.05225_highlighted-by-Hrithik.pdf) | Alibaba (2024). Layout instruction tuning for document understanding with LLMs: layout-aware pretraining and SFT. | **Highlighted** (pp. 1-3). | D25 |
| [LayoutXLM_Multilingual-Visually-Rich-Document-Understanding_Microsoft_2021.pdf](05_Document_AI_and_OCR/LayoutXLM_Multilingual-Visually-Rich-Document-Understanding_Microsoft_2021.pdf) | Microsoft (2021). Multilingual multimodal pretraining for visually rich documents, with the XFUND benchmark. | Two highlights. | D25 |
| [mPLUG-DocOwl-1.5_Unified-Structure-Learning_Alibaba_2024_arXiv-2403.12895_highlighted-by-Hrithik.pdf](05_Document_AI_and_OCR/mPLUG-DocOwl-1.5_Unified-Structure-Learning_Alibaba_2024_arXiv-2403.12895_highlighted-by-Hrithik.pdf) | Alibaba (2024). mPLUG-DocOwl 1.5: unified structure learning for OCR-free document understanding with a structure-aware vision-to-text module. | **Heavily highlighted** (74 highlights, 2 callouts). | D25 |
| [GOT-OCR-2.0_General-OCR-Theory_StepFun_2024_arXiv-2409.01704.pdf](05_Document_AI_and_OCR/GOT-OCR-2.0_General-OCR-Theory_StepFun_2024_arXiv-2409.01704.pdf) | StepFun/Megvii (2024). General OCR Theory: a unified end-to-end 'OCR-2.0' model for text, formulas, tables, charts and more. | Barely annotated (10 highlights). | D25 |
| [Hi-SAM_Hierarchical-Text-Segmentation-with-SAM_2024.pdf](05_Document_AI_and_OCR/Hi-SAM_Hierarchical-Text-Segmentation-with-SAM_2024.pdf) | Ye et al. (2024). Hi-SAM: adapts SAM for hierarchical text segmentation (pixel, word, line, paragraph) and layout analysis. | Barely annotated (p. 1 only). Used in Hrithik's CVIT work. | D11, D25 |
| [VisualMRC_Machine-Reading-Comprehension-on-Document-Images_NTT_AAAI-2021.pdf](05_Document_AI_and_OCR/VisualMRC_Machine-Reading-Comprehension-on-Document-Images_NTT_AAAI-2021.pdf) | NTT (AAAI 2021). VisualMRC: machine reading comprehension on document images with generative answers. | Clean copy. | D25 |

## 06 · Vision-language models and grounding

General VLMs (Qwen2-VL, Idefics3, LEOPARD), referring/grounding models (Ferret, DOGE, Fox) and Grad-CAM. Originally partly filed under *Synthetic Data Generation Literature*. Plan day D25.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [Qwen2-VL_Alibaba_2024_arXiv-2409.12191_highlighted-by-Hrithik.pdf](06_Vision_Language_and_Grounding/Qwen2-VL_Alibaba_2024_arXiv-2409.12191_highlighted-by-Hrithik.pdf) | Alibaba (2024). Qwen2-VL: naive dynamic resolution, M-RoPE, unified image and video processing, 2B/7B/72B. | **Highlighted** (80 highlights on 11 pages). Handwritten companion: [Qwen2-VL notes](../06_Vision_Language_and_Document_AI/handwritten_notes/Qwen2-VL_handwritten-notes_2024-10-11.pdf). | D25 |
| [Qwen2-VL_Alibaba_2024_arXiv-2409.12191_clean-copy.pdf](06_Vision_Language_and_Grounding/Qwen2-VL_Alibaba_2024_arXiv-2409.12191_clean-copy.pdf) | Same paper, original unannotated PDF. | Clean copy of the file above. | D25 |
| [Idefics3_Building-and-Better-Understanding-VLMs_Hugging-Face_2024_arXiv-2408.12637_highlighted-by-Hrithik.pdf](06_Vision_Language_and_Grounding/Idefics3_Building-and-Better-Understanding-VLMs_Hugging-Face_2024_arXiv-2408.12637_highlighted-by-Hrithik.pdf) | Hugging Face (2024). *Building and better understanding vision-language models*: a tutorial-style survey and the recipe for Idefics3-8B trained on open data. | **Highlighted** (pp. 1-8). | D25 |
| [LEOPARD_VLM-for-Text-Rich-Multi-Image-Tasks_Tencent-ND_2024_arXiv-2410.01744_highlighted-by-Hrithik.pdf](06_Vision_Language_and_Grounding/LEOPARD_VLM-for-Text-Rich-Multi-Image-Tasks_Tencent-ND_2024_arXiv-2410.01744_highlighted-by-Hrithik.pdf) | Tencent AI Lab and Notre Dame (2024). VLM for text-rich multi-image tasks (slides, scanned pages, webpage snapshots). | **Highlighted** (68 highlights). | D25 |
| [DOGE_Versatile-Visual-Document-Grounding-and-Referring_Tencent-ARC_2024_arXiv-2411.17125_highlighted-by-Hrithik.pdf](06_Vision_Language_and_Grounding/DOGE_Versatile-Visual-Document-Grounding-and-Referring_Tencent-ARC_2024_arXiv-2411.17125_highlighted-by-Hrithik.pdf) | Tencent ARC Lab (2024). DOGE: visual document grounding and referring, with a re-rendering data engine (1.4M parsing data, 700K instruction data). | **Highlighted** (44 highlights, 58 underlines). Handwritten companion: [DOGE notes](../06_Vision_Language_and_Document_AI/handwritten_notes/DOGE-paper_handwritten-notes_2025-02-07.pdf). | D25-D27 |
| [DOGE_Versatile-Visual-Document-Grounding-and-Referring_Tencent-ARC_2024_arXiv-2411.17125_clean-copy.pdf](06_Vision_Language_and_Grounding/DOGE_Versatile-Visual-Document-Grounding-and-Referring_Tencent-ARC_2024_arXiv-2411.17125_clean-copy.pdf) | Same paper, original unannotated PDF (from the folder *Synthetic Data Generation Literature*). | Clean copy of the file above (not byte-identical: the highlighted one was re-saved by macOS Preview). | D25-D27 |
| [Fox_Focus-Anywhere-Fine-grained-Multi-page-Document-Understanding_MEGVII_2024_arXiv-2405.14295.pdf](06_Vision_Language_and_Grounding/Fox_Focus-Anywhere-Fine-grained-Multi-page-Document-Understanding_MEGVII_2024_arXiv-2405.14295.pdf) | Fox (MEGVII, 2024). Focus Anywhere: fine-grained multi-page document understanding. | Clean copy. | D25 |
| [Ferret_Refer-and-Ground-Anything-Anywhere-at-Any-Granularity_Apple-Columbia_2023.pdf](06_Vision_Language_and_Grounding/Ferret_Refer-and-Ground-Anything-Anywhere-at-Any-Granularity_Apple-Columbia_2023.pdf) | Apple/Columbia (2023). Ferret: refer and ground anything anywhere at any granularity with hybrid region representations. | Clean copy. | D25 |
| [Ferret-v2_Improved-Baseline-for-Referring-and-Grounding_Apple_2024_arXiv-2404.07973.pdf](06_Vision_Language_and_Grounding/Ferret-v2_Improved-Baseline-for-Referring-and-Grounding_Apple_2024_arXiv-2404.07973.pdf) | Apple (2024). Ferret-v2: any-resolution grounding, multi-granularity visual encoding, three-stage training. | Clean copy. | D25 |
| [Grad-CAM_Visual-Explanations-via-Gradient-based-Localization_Selvaraju-et-al_arXiv-1610.02391.pdf](06_Vision_Language_and_Grounding/Grad-CAM_Visual-Explanations-via-Gradient-based-Localization_Selvaraju-et-al_arXiv-1610.02391.pdf) | Selvaraju et al. Grad-CAM: gradient-weighted class activation maps for visual explanations. | Clean copy; classic CNN-interpretability question. | D10 |

## 07 · Synthetic data and data engines

Persona-driven and multi-step LLM data synthesis, the line of work behind synthetic QA engines. See also DOGE's data engine in folder 06.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [Persona-Hub_Scaling-Synthetic-Data-Creation-with-1B-Personas_Tencent_2024_highlighted-by-Hrithik.pdf](07_Synthetic_Data_and_Data_Engines/Persona-Hub_Scaling-Synthetic-Data-Creation-with-1B-Personas_Tencent_2024_highlighted-by-Hrithik.pdf) | Tencent AI Lab (2024). Persona Hub: persona-driven data synthesis using 1 billion personas as diverse perspectives for prompts. | **Highlighted** (17 highlights, pp. 1-5 and 16-17). | extra |
| [Synthetic-Data-for-Financial-QA_EY_FinNLP-2025_highlighted-by-Hrithik.pdf](07_Synthetic_Data_and_Data_Engines/Synthetic-Data-for-Financial-QA_EY_FinNLP-2025_highlighted-by-Hrithik.pdf) | EY (FinNLP 2025). Multi-step LLM pipeline that synthesises financial QA data with reasoning steps for fine-tuning small models. | **Highlighted** (22 highlights, pp. 1-3). | extra |

## 08 · Evaluation, hallucination and RAG

Learned metrics, metric calibration, claim-level hallucination checking, and the RAG best-practices study.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [BLEURT_Learned-Metric-for-Text-Generation_Google_ACL-2020.pdf](08_Evaluation_Hallucination_and_RAG/BLEURT_Learned-Metric-for-Text-Generation_Google_ACL-2020.pdf) | Google (ACL 2020). BLEURT: a learned text-generation metric on BERT, pre-trained on millions of synthetic pairs. | Clean copy. | extra |
| [MetaMetrics_Calibrating-Metrics-with-Human-Preferences_2024_arXiv-2410.02381.pdf](08_Evaluation_Hallucination_and_RAG/MetaMetrics_Calibrating-Metrics-with-Human-Preferences_2024_arXiv-2410.02381.pdf) | Winata et al. (2024). MetaMetrics: calibrate and combine evaluation metrics so they correlate with human preference. | Clean copy. | extra |
| [RefChecker_Fine-grained-Hallucination-Checker-and-Benchmark_Amazon-AWS_2024_highlighted-by-Hrithik.pdf](08_Evaluation_Hallucination_and_RAG/RefChecker_Fine-grained-Hallucination-Checker-and-Benchmark_Amazon-AWS_2024_highlighted-by-Hrithik.pdf) | Amazon AWS AI (2024). RefChecker: claim-triplet extraction and checking for fine-grained hallucination detection, with an 11k-triplet benchmark. | **Highlighted** (12 highlights, 43 underlines, pp. 1-5). | extra |
| [RAG-Best-Practices_Searching-for-Best-Practices-in-RAG_Fudan_2024_arXiv-2407.01219.pdf](08_Evaluation_Hallucination_and_RAG/RAG-Best-Practices_Searching-for-Best-Practices-in-RAG_Fudan_2024_arXiv-2407.01219.pdf) | Fudan (2024). *Searching for Best Practices in RAG*: systematic comparison of RAG components (query classification, chunking, retrieval, reranking, repacking, summarisation). | Clean copy; entry 54 in the original list. Folder context: [`05_RAG_Evaluation_and_MLOps`](../05_RAG_Evaluation_and_MLOps/README.md). | extra |

## 09 · Datasets, benchmarks and other NLP

Video QA and VQA taxonomies and nested NER with LLMs.

| File | What it is | Markup and pairing | Plan day |
|---|---|---|---|
| [RoadSocial_VideoQA-Dataset-for-Road-Event-Understanding_IIIT-Hyderabad_2025_arXiv-2503.21459_highlighted-by-Hrithik.pdf](09_Datasets_Benchmarks_and_Other_NLP/RoadSocial_VideoQA-Dataset-for-Road-Event-Understanding_IIIT-Hyderabad_2025_arXiv-2503.21459_highlighted-by-Hrithik.pdf) | IIIT Hyderabad CVIT (2025). RoadSocial: VideoQA dataset for road-event understanding from social-media videos (13.2K videos, 12 QA task types). | **Highlighted** (41 highlights on 16 pages). Handwritten companion: [RoadSocial notes](../06_Vision_Language_and_Document_AI/handwritten_notes/RoadSocial-paper_handwritten-notes_2025-03-30.pdf). | D25 |
| [VQA-Levels_Hierarchical-Question-Classification-in-VQA_Univ-of-Hyderabad_2025_arXiv-2502.02951_highlighted-by-Hrithik.pdf](09_Datasets_Benchmarks_and_Other_NLP/VQA-Levels_Hierarchical-Question-Classification-in-VQA_Univ-of-Hyderabad_2025_arXiv-2502.02951_highlighted-by-Hrithik.pdf) | Univ. of Hyderabad (2025). Hierarchical levels for classifying VQA questions; pilot dataset of 210 images and 751 questions. | **Highlighted** (pp. 1-4, 6). | D25 |
| [Nested-NER-with-LLMs_Methods-Challenges-Insights_EMNLP-2024.pdf](09_Datasets_Benchmarks_and_Other_NLP/Nested-NER-with-LLMs_Methods-Challenges-Insights_EMNLP-2024.pdf) | Kim et al. (EMNLP 2024). Nested NER with LLMs: output format matters; tailored instructions help. | Clean copy. | extra |

## Reading lists

- [GPT-OSS foundational papers](reading-lists/GPT-OSS_foundational-papers-reading-list.md): a ten-item list of the papers behind OpenAI's gpt-oss models (Longformer, StreamingLLM, off-by-one attention, Switch Transformer, RMSNorm, RoPE, YaRN, FlashAttention, DeepSeek-R1, deliberative alignment). Several are not in the repo yet.
- Annotated papers are summarised with Hrithik's own notes in [`06_Vision_Language_and_Document_AI`](../06_Vision_Language_and_Document_AI/README.md).
