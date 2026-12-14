# Engineering4AIML Resources

A personal study library for **ML and AI engineering**: handwritten notes, saved articles, papers (many highlighted), books and research-career advice, collected over 2023-2026 by **[Hrithik Sagar](https://hrithiksagar.github.io/)** (MS by Research, CVIT Lab at IIIT Hyderabad; AI Research Engineer at BharatGen).
It started as *Research4AIML*, a shared notebook with peers at IIIT Hyderabad, and was reorganised in December 2026 around an **interview-preparation spine**: the first folders follow a 30-day plan from classical ML to LLMs and VLMs, and every file has a descriptive name and an in-depth description.

## Start here

| I want to… | Go to |
|---|---|
| Prepare for the interviews | [`00_Interview_Prep`](00_Interview_Prep/README.md): day-by-day map of this repo, must-derive list, gap analysis |
| Learn in order, from scratch | folders `01` → `06`, then papers in `07` |
| Find a specific handwritten note | the [handwritten-notes index](#handwritten-notes-index) below |
| Read a paper | [`07_Research_Papers`](07_Research_Papers/README.md) (grouped by theme, highlighted copies marked) |
| Find an old link or file | [`docs/RENAME_MAP.md`](docs/RENAME_MAP.md) and the [original resource list](10_Links_Posts_and_Videos/Original-numbered-resource-list_2024-2025.md) |

## Folder map

| Folder | What is inside | Files |
|---|---|---|
| [`00_Interview_Prep`](00_Interview_Prep/README.md) | 30-day study map for the BharatGen vision interviews, topic checklist and gap analysis | 2 |
| [`01_Maths_and_Classical_ML`](01_Maths_and_Classical_ML/README.md) | Week 1: CS229 handwritten notes, bias-variance, EDA | 4 |
| [`02_Deep_Learning_Foundations`](02_Deep_Learning_Foundations/README.md) | Week 2: DL/CNN/RNN assignment, starter syllabus, building blocks | 4 |
| [`03_Transformers_and_LLMs`](03_Transformers_and_LLMs/README.md) | Transformer, tokenizer, GPT-1, Llama 3.1, Qwen, MoE | 7 |
| [`04_Training_and_Inference_at_Scale`](04_Training_and_Inference_at_Scale/README.md) | FlashAttention, KV cache, quantisation, parallelism, DeepSpeed, GPUs | 8 |
| [`05_RAG_Evaluation_and_MLOps`](05_RAG_Evaluation_and_MLOps/README.md) | RAG, embeddings, evaluation cost, Docker, Git, asyncio | 6 |
| [`06_Vision_Language_and_Document_AI`](06_Vision_Language_and_Document_AI/README.md) | Own notes on VLMs and document AI (Qwen2-VL, DOGE, MinerU, RoadSocial, DocLLM) | 5 |
| [`07_Research_Papers`](07_Research_Papers/README.md) | Papers by theme, many highlighted | 49 |
| [`08_Books`](08_Books/README.md) | Books and the End-to-End AI Engineer trilogy | 6 |
| [`09_Research_Career_Advice`](09_Research_Career_Advice/README.md) | Writing, reading, presenting, PhD, rebuttal, LaTeX, visualisation advice | 17 |
| [`10_Links_Posts_and_Videos`](10_Links_Posts_and_Videos/README.md) | Link index, LinkedIn post summaries, original resource list | 14 |
| [`11_About_and_Contact`](11_About_and_Contact/README.md) | Contact details, website and CV snapshots | 5 |

Each folder's `README.md` has a table of its files and an **in-depth description of every file** (pages, topics, formulas, source links, known mistakes, interview questions it helps with).

## Repository layout

```text
Engineering4AIML_Resources/
├── README.md                          ← you are here
├── LICENSE                            Apache 2.0
├── docs/                              rename map + the original pre-restructure README
├── 00_Interview_Prep/                 30-day study map, topic checklist, gap analysis
├── 01_Maths_and_Classical_ML/         handwritten_notes/ · images/
├── 02_Deep_Learning_Foundations/      handwritten_notes/ · Starter-Syllabus_ML-and-Neural-Networks/
├── 03_Transformers_and_LLMs/          handwritten_notes/ · saved_articles/
├── 04_Training_and_Inference_at_Scale/ handwritten_notes/ · saved_articles/
├── 05_RAG_Evaluation_and_MLOps/       handwritten_notes/ · saved_articles/ · guides/
├── 06_Vision_Language_and_Document_AI/ handwritten_notes/ · slides/
├── 07_Research_Papers/                01_Language_Model_Foundations … 09_Datasets_Benchmarks_and_Other_NLP
├── 08_Books/                          + End-to-End_AI_Engineer_Trilogy/
├── 09_Research_Career_Advice/         01_Presentation … 09_Group_Meeting (each with images/)
├── 10_Links_Posts_and_Videos/         linkedin_posts/ · original_txt_files/
└── 11_About_and_Contact/              website snapshots, CV, website_source/
```

Convention: a folder's `README.md` is its index; `handwritten_notes/` holds Hrithik's scans, `saved_articles/` holds web pages printed to PDF, and primary papers always live in `07_Research_Papers`.

## Handwritten notes index

Everything handwritten, by topic. Handwritten PDFs have no text layer, so the folder READMEs describe their contents page by page.

| Note | File |
|---|---|
| Transformer encoder-decoder architecture (15 pp.) | [Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf](03_Transformers_and_LLMs/handwritten_notes/Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf) |
| GPT-2 tokenizer and BPE, from Karpathy (6 pp.) | [GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf](03_Transformers_and_LLMs/handwritten_notes/GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf) |
| GPT-1 paper (2 pp.) | [GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf](03_Transformers_and_LLMs/handwritten_notes/GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf) |
| Llama 3.1 pretraining (4 pp.) | [Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf](03_Transformers_and_LLMs/handwritten_notes/Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf) |
| Qwen2.5 blog summary (1 p.) | [Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf](03_Transformers_and_LLMs/handwritten_notes/Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf) |
| FlashAttention (4 pp.) | [FlashAttention_handwritten-notes_2024-10-07.pdf](04_Training_and_Inference_at_Scale/handwritten_notes/FlashAttention_handwritten-notes_2024-10-07.pdf) |
| Transformer inference optimisation, GPU and KV cache (8 pp.) | [Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf](04_Training_and_Inference_at_Scale/handwritten_notes/Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf) |
| How quantization works (3 pp.) | [How-quantization-works_handwritten-notes_2024-10-15.pdf](04_Training_and_Inference_at_Scale/handwritten_notes/How-quantization-works_handwritten-notes_2024-10-15.pdf) |
| Ultra-Scale Playbook, parallelism (11 pp.) | [Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf](04_Training_and_Inference_at_Scale/handwritten_notes/Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf) |
| Llama-3 training compute estimate (1 p.) | [Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg](04_Training_and_Inference_at_Scale/handwritten_notes/Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg) |
| Bias-variance decomposition, Cornell (4 pp.) | [Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf](01_Maths_and_Classical_ML/handwritten_notes/Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf) |
| GAN, LSTM, GRU, RNN, CNN university assignment (13 pp.) | [GAN-LSTM-GRU-RNN-CNN-Architectures_handwritten-notes_university-assignment.pdf](02_Deep_Learning_Foundations/handwritten_notes/GAN-LSTM-GRU-RNN-CNN-Architectures_handwritten-notes_university-assignment.pdf) |
| Docker GPU container workflow (2 pp.) | [Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf](05_RAG_Evaluation_and_MLOps/handwritten_notes/Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf) |
| Python asyncio (6 pp.) | [Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf](05_RAG_Evaluation_and_MLOps/handwritten_notes/Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf) |
| Qwen2-VL (2 pp.) | [Qwen2-VL_handwritten-notes_2024-10-11.pdf](06_Vision_Language_and_Document_AI/handwritten_notes/Qwen2-VL_handwritten-notes_2024-10-11.pdf) |
| DOGE paper (2 pp.) | [DOGE-paper_handwritten-notes_2025-02-07.pdf](06_Vision_Language_and_Document_AI/handwritten_notes/DOGE-paper_handwritten-notes_2025-02-07.pdf) |
| RoadSocial paper (4 pp.) | [RoadSocial-paper_handwritten-notes_2025-03-30.pdf](06_Vision_Language_and_Document_AI/handwritten_notes/RoadSocial-paper_handwritten-notes_2025-03-30.pdf) |
| MinerU paper, annotated scan with handwritten pages (11 pp.) | [MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf](06_Vision_Language_and_Document_AI/handwritten_notes/MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf) |
| Stanford CS229, 184 pp. (**third-party**, Devansh Chaudhary) | [Stanford-CS229_complete-handwritten-notes_by-Devansh-Chaudhary_third-party.pdf](01_Maths_and_Classical_ML/handwritten_notes/Stanford-CS229_complete-handwritten-notes_by-Devansh-Chaudhary_third-party.pdf) · [lecture index](01_Maths_and_Classical_ML/handwritten_notes/Stanford-CS229_lecture-index.md) |

## File naming convention

`<Topic>_<kind>_<source-or-author>_<date>.<ext>` with hyphens inside words and underscores between parts. Kinds:

| Kind in the name | Meaning |
|---|---|
| `handwritten-notes` | scanned handwritten notes (Hrithik's unless the name says `third-party`) |
| `saved-article` / `saved-web-page` / `saved-guide` | web page printed to PDF |
| `highlighted-by-Hrithik` | a paper with Hrithik's digital highlights and notes |
| `clean-copy` | the unannotated original, kept next to a highlighted copy |
| `slides` | slide deck |
| `undated` / `university-assignment` | no reliable date (for example the page and the old filename disagree) |

Dates inside names come from the note itself where visible, otherwise from the old filename or scan metadata (see each folder README for conflicts).

## Contact

- Website: <https://hrithiksagar.github.io/> (snapshot and PDF in [`11_About_and_Contact`](11_About_and_Contact/README.md))
- Email: [hrithiksagar.rachakonda@gmail.com](mailto:hrithiksagar.rachakonda@gmail.com)
- LinkedIn: <https://linkedin.com/in/hrithiksagar> · GitHub: <https://github.com/hrithiksagar> · Google Scholar: <https://scholar.google.com/citations?user=pfHRAAkAAAAJ>
- Work: DoCoG (ECCV 2026), M3Grounder (CVPR 2026), Patram-7B, see [About](11_About_and_Contact/README.md)

Suggestions, corrections and extra resources are welcome via a pull request or an issue.

## Credits and licence

Advice material in `09` was shared by **Prof. Ravi Kiran Sarvadevabhatla** (<https://ravika.github.io>); the starter syllabus credits its Notion authors; the CS229 notes are by Devansh Chaudhary. Papers, books and saved articles belong to their authors and publishers and are included for personal study. Original notes and structure are under the [Apache 2.0 licence](LICENSE).
