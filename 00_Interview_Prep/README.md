# 00 · Interview Prep: study map

A 30-day plan (8 Dec 2026 – 6 Jan 2027) for **vision-team research interviews at BharatGen**, organised in two kinds of rounds:

1. **Fundamentals with maths.** CNN, RNN, LSTM, encoder-decoder, GANs, diffusion and formulas; expect *derive it on the board* and *why* follow-ups.
2. **Latest research + resume.** What is new in recent models (for example DeepSeek), and a deep dive into your projects: the process, worst cases and problems you hit.

This page maps every day of the plan to the material **in this repository** and says honestly where the repo has nothing yet. (The private plan document and internal project details are intentionally not stored in this public repo.)

## How to use the 3-4 hours a day

- **60-90 min** today's fundamentals topic: watch selectively at 1.5x-2x, then derive on paper.
- **30 min** one research topic or paper (round 2).
- **30 min** one project story written and said out loud (round 2).
- **10 min** recall yesterday's formulas from a blank page (spaced revision).
- **Notes = derivations, not transcripts:** one page per topic with the key equations from memory, a shape/parameter-count example and three *why* answers (why it works, why it fails, what fixed it).
- **Every Sunday:** a mock grilling.

## Day-by-day map

### Week 1 · 8–14 Dec · maths and classical ML

| Day | Topics | Resources in this repo |
|---|---|---|
| **D1** | Maths toolkit: linear algebra (eigenvalues, SVD, PSD, matrix calculus), probability (Bayes, MLE vs MAP, CLT), information theory (entropy, cross-entropy, KL, MI) | [CS229 notes](../01_Maths_and_Classical_ML/handwritten_notes/Stanford-CS229_complete-handwritten-notes_by-Devansh-Chaudhary_third-party.pdf) Lec 1-3 (pp. 3-33), [lecture index](../01_Maths_and_Classical_ML/handwritten_notes/Stanford-CS229_lecture-index.md); KL/entropy in Lec 19 (pp. 153-159) |
| **D2** | Linear regression (normal equation, GD, MLE under Gaussian noise, ridge/lasso as MAP), logistic and softmax regression, bias-variance | CS229 Lec 4-6 (pp. 34-58), Lec 12-13 (pp. 101-113); [Cornell bias-variance (handwritten)](../01_Maths_and_Classical_ML/handwritten_notes/Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf) |
| **D3** | Optimisation: convexity, GD convergence, Newton, Lagrange/KKT; SVM (margin, dual, hinge loss, kernels, RBF) | CS229 Lec 5 (Newton, pp. 46-47), Lec 8 (kernels and SVM, pp. 71-81). *Gap:* momentum/Adam is D9 |
| **D4** | kNN, Naive Bayes, decision trees, bagging/random forests, boosting (AdaBoost, GBM, XGBoost second-order trick) | CS229 Lec 7 for Naive Bayes only (pp. 65-70). **Gap: trees/ensembles are not in the repo** (use ISLR, StatQuest) |
| **D5** | k-means, GMM and EM, PCA via eigenvectors and SVD, LDA, t-SNE/UMAP, DBSCAN, hierarchical clustering | CS229 Lec 16-18 (pp. 126-152). **Gap: LDA, t-SNE/UMAP, DBSCAN** |
| **D6** | Evaluation: precision/recall/F1, ROC vs PR-AUC, calibration, CV, imbalance, leakage; HMMs | CS229 Lec 21 (pp. 168-173) and Lec 19 calibration; [EDA guidelines image](../01_Maths_and_Classical_ML/images/EDA-guidelines_Itai-Yanai-tweet-screenshot_shared-by-Ravi-Kiran-sir.png). **Gap: HMMs** |
| **D7** | **Mock 1**: classical ML grilling + revision | CS229 Lec 22-23 recap (pp. 174-184) is a quick-revision sheet |

### Week 2 · 15–21 Dec · deep learning, CNNs, sequences

| Day | Topics | Resources in this repo |
|---|---|---|
| **D8** | Perceptron, MLP, universal approximation, backprop on a 2-layer net, autodiff, vanishing/exploding gradients | CS229 Lec 10-11 (pp. 90-100); [Starter Syllabus](../02_Deep_Learning_Foundations/Starter-Syllabus_ML-and-Neural-Networks/README.md) (Andrew Ng backprop lectures, Karpathy Zero-to-Hero) |
| **D9** | SGD, momentum, RMSProp, Adam/AdamW, LR schedules and warmup, Xavier/He init, BatchNorm/LayerNorm/RMSNorm, dropout, weight decay, label smoothing | Starter Syllabus *Advanced material* (LR schedulers, autograd); gradient accumulation and mixed precision in the [Ultra-Scale notes](../04_Training_and_Inference_at_Scale/handwritten_notes/Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf) |
| **D10** | CNNs: output-size formula, params and FLOPs, receptive field, 1x1 and depthwise convs; LeNet to ConvNeXt | CNN section of [GAN-LSTM-GRU-RNN-CNN handwritten assignment](../02_Deep_Learning_Foundations/handwritten_notes/GAN-LSTM-GRU-RNN-CNN-Architectures_handwritten-notes_university-assignment.pdf); [Building blocks](../02_Deep_Learning_Foundations/Building-blocks_article-links.md); cs231n in the Starter Syllabus; [Grad-CAM](../07_Research_Papers/06_Vision_Language_and_Grounding/Grad-CAM_Visual-Explanations-via-Gradient-based-Localization_Selvaraju-et-al_arXiv-1610.02391.pdf) |
| **D11** | Detection and segmentation: R-CNN to Faster R-CNN, YOLO, FPN, NMS, IoU/mAP, U-Net, Mask R-CNN, DETR, SAM | [Hi-SAM](../07_Research_Papers/05_Document_AI_and_OCR/Hi-SAM_Hierarchical-Text-Segmentation-with-SAM_2024.pdf) (SAM for text segmentation). **Gap: detection material** |
| **D12** | Word embeddings, RNN/BPTT, LSTM/GRU gates, seq2seq, teacher forcing, beam search | RNN/LSTM/GRU pages of the handwritten assignment (see D10, note the flagged slips); [Transformers resource list](../03_Transformers_and_LLMs/Transformers_resource-list_RNN-attention-ViT.md) (d2l RNN chapters); [lossy-embeddings article](../05_RAG_Evaluation_and_MLOps/saved_articles/Vector-Embeddings-Are-Lossy_saved-article_Brian-Godsey_Towards-Data-Science_2024-09.pdf) |
| **D13** | Attention (Bahdanau, Luong) to the Transformer: scaled dot-product and why sqrt(d_k), multi-head, masking, O(n²d), positional encodings, pre-norm vs post-norm | [Transformer decoder notes (handwritten)](../03_Transformers_and_LLMs/handwritten_notes/Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf); [Attention Is All You Need](../07_Research_Papers/01_Language_Model_Foundations/02_Attention-Is-All-You-Need_Vaswani-et-al_2017_arXiv-1706.03762.pdf); MHA formulas in the [inference-optimisation notes](../04_Training_and_Inference_at_Scale/handwritten_notes/Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf) |
| **D14** | **Mock 2**: DL, CNN and sequences | revision |

### Week 3 · 22–28 Dec · representation learning, generative models, RL

| Day | Topics | Resources in this repo |
|---|---|---|
| **D15** | BERT, GPT, T5; tokenisers (BPE, WordPiece, SentencePiece); ViT/Swin; SimCLR/MoCo/BYOL/DINO/MAE; CLIP and SigLIP (InfoNCE) | [tokenizer notes](../03_Transformers_and_LLMs/handwritten_notes/GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf), [GPT-1 notes](../03_Transformers_and_LLMs/handwritten_notes/GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf); papers in [01_Language_Model_Foundations](../07_Research_Papers/01_Language_Model_Foundations/); ViT links in the Transformers list. **Gap: SSL/CLIP** |
| **D16** | Autoencoders, VAE (derive the ELBO, reparameterisation, Gaussian KL), VQ-VAE, flows | CS229 Lec 17 (ELBO, pp. 135-144) and Lec 20 (VAE, pp. 160-167) |
| **D17** | GANs: minimax, optimal discriminator, JS divergence, non-saturating loss, mode collapse, WGAN, DCGAN/cGAN/CycleGAN/StyleGAN | GAN page of the handwritten assignment (generator/discriminator labels are reversed there, so rewrite it). [Diffusion/GAN video link](../10_Links_Posts_and_Videos/original_txt_files/Diffusion-Models_YouTube-guide_link.txt) |
| **D18** | Diffusion I: DDPM forward process, closed form with alpha-bar, noise-prediction loss from the ELBO, reverse sampling, score matching and the SDE view | Links only: see [`10_Links_Posts_and_Videos`](../10_Links_Posts_and_Videos/README.md) (Diffusion video, entry 38) and the plan's Lilian Weng/Calvin Luo sources |
| **D19** | Diffusion II: DDIM, classifier-free guidance, latent diffusion, ControlNet, DiT, flow matching, consistency models | **Gap: nothing local** |
| **D20** | RL: MDPs, Bellman, value/policy iteration, Q-learning/DQN, REINFORCE, actor-critic, TRPO/PPO | CS229 Lec 14-15 (pp. 114-125) cover value/policy iteration only. **Gap: policy gradient and PPO** |
| **D21** | **Mock 3**: full fundamentals round | revision |

### Week 4 · 29 Dec–4 Jan · LLMs to R1, VLMs, project story

| Day | Topics | Resources in this repo |
|---|---|---|
| **D22** | LLM pretraining: scaling laws, data pipelines, mixed precision, data/tensor/pipeline parallelism, ZeRO, FlashAttention, KV cache, MQA/GQA, MoE | The whole [`04_Training_and_Inference_at_Scale`](../04_Training_and_Inference_at_Scale/README.md) folder; [Llama 3.1 notes](../03_Transformers_and_LLMs/handwritten_notes/Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf) and [highlighted paper](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/Llama-3.1_The-Llama-3-Herd-of-Models_Meta-2024_highlighted-by-Hrithik.pdf); [MoE article](../03_Transformers_and_LLMs/saved_articles/Mixture-of-Experts-Explained_saved-article_Hugging-Face_2023-12-11.pdf); [compute-estimate page](../04_Training_and_Inference_at_Scale/handwritten_notes/Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg) |
| **D23** | Post-training and efficiency: SFT, RLHF (Bradley-Terry, PPO with KL), DPO, LoRA/QLoRA, distillation, quantisation, speculative decoding | [quantization notes](../04_Training_and_Inference_at_Scale/handwritten_notes/How-quantization-works_handwritten-notes_2024-10-15.pdf); [fine-tuning survey](../07_Research_Papers/04_Fine-tuning_and_Prompting/Ultimate-Guide-to-Fine-Tuning-LLMs_survey_CeADAR_2024_arXiv-2408.13296.pdf); [QLoRA/RLHF post summaries](../10_Links_Posts_and_Videos/linkedin_posts/README.md) |
| **D24** | Reasoning models: CoT, self-consistency, test-time compute, process vs outcome rewards; DeepSeek V3 (MLA, MoE, MTP, FP8), R1-Zero/R1 (GRPO), V3.2, mHC | [DeepSeek-R1 paper](../07_Research_Papers/03_Reasoning_and_RL/DeepSeek-R1_Incentivizing-Reasoning-via-RL_DeepSeek-AI_2025_arXiv-2501.12948.pdf); [DeepSeek-V2 paper](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/DeepSeek-V2_Economical-MoE-Language-Model_DeepSeek-AI_2024_arXiv-2405.04434.pdf) |
| **D25** | VLMs: Flamingo, BLIP-2, LLaVA, PaliGemma, Qwen-VL, InternVL, Molmo, DeepSeek-VL/OCR: resolution, tokens, grounding | [`06_Vision_Language_and_Document_AI`](../06_Vision_Language_and_Document_AI/README.md); VLM papers in [`07/06`](../07_Research_Papers/06_Vision_Language_and_Grounding/) and document-AI papers in [`07/05`](../07_Research_Papers/05_Document_AI_and_OCR/) |
| **D26–D27** | Your own project end to end: one-page story, pipeline diagram, worst cases; then your papers/model results with 2-minute and 10-minute versions | [About](../11_About_and_Contact/README.md) (publications, CV); DocLLM/DOGE/MinerU/RoadSocial notes in `06` |
| **D28** | **Mock 4**: latest research + resume round | revision |
| **D29–D30** | Revision: rewrite the must-derive list from a blank page, fix weak spots, sleep | see the must-derive list below |

## Must-derive list (be able to do each on a whiteboard)

linear regression closed form · logistic gradient · ridge as MAP · SVM dual · EM for GMM · PCA via eigenvectors · backprop for a 2-layer net · Adam update · He-init variance · conv output size and parameter count · LSTM gates · attention and why √d_k · InfoNCE · VAE ELBO · optimal GAN discriminator · DDPM closed-form forward process and simple loss · REINFORCE · PPO clip · DPO loss · GRPO advantage.

## External resources named in the plan

| Area | Resource |
|---|---|
| Intuition (Hindi) | CampusX *100 Days of Deep Learning* and *100 Days of Machine Learning* playlists |
| Maths plus code | Dive into Deep Learning (d2l.ai) |
| Backprop and GPT from scratch | Andrej Karpathy, *Neural Networks: Zero to Hero* |
| Diffusion | Lilian Weng *What are Diffusion Models?*; Calvin Luo *Understanding Diffusion Models: A Unified Perspective* (arXiv); Umar Jamil's diffusion-from-scratch video |
| VAE / GAN | Lilian Weng's VAE and GAN posts; original GAN paper section 4 (optimal discriminator proof) |
| DeepSeek | DeepSeek-V3 and R1 technical reports; Sebastian Raschka's *Technical DeepSeek* breakdown; DeepSeek-OCR 1 and 2 papers; the mHC paper; the DeepSeekMath paper (where GRPO appeared) |
| Classical ML | StatQuest; Stanford CS229 lecture notes (Andrew Ng); ISLR |
| RL | OpenAI *Spinning Up*; Hugging Face Deep RL course; HF blogs on RLHF, DPO, GRPO |

## What the BharatGen checklist adds (and the plan does not cover)

The typed [interview-prep topic checklist](Raghu_ML-AI-GenAI-roles_interview-prep-topic-checklist.pdf) (17 pages, 'Raghu Interview Prep') is a pure bullet list of what may be asked. Full outline and gap analysis: [`Raghu-checklist_outline-and-gap-analysis.md`](Raghu-checklist_outline-and-gap-analysis.md). Highest-value gaps for a vision team:

1. **VLM components in depth**: BLIP-2/Q-Former, Perceiver Resampler, token pruning/merging, pixel-shuffle, grounding models (GroundingDINO, OWL-ViT, SAM, Florence-2).
2. **Distributed training and serving**: DDP/TP/PP/EP/SP, ZeRO/DeepSpeed, Accelerate, vLLM, PagedAttention. Partly covered by the handwritten Ultra-Scale and inference notes.
3. **Classical computer vision** (Canny, SIFT/ORB, homography, optical flow) and **classical NLP/IR + RAG** (BM25, dense retrieval, ColBERT, FAISS/HNSW, MRR/NDCG).
4. **Compression**: pruning, distillation, GPTQ/AWQ, speculative decoding.
5. Topics in *neither* list that interviews often add: DSA/coding, C++, SQL, ML system design, MLOps (see the interview-experience posts in `10_Links_Posts_and_Videos`).

## Where things live

| Folder | Use it for |
|---|---|
| [`01_Maths_and_Classical_ML`](../01_Maths_and_Classical_ML/README.md) | Week-by-week study material |
| [`02_Deep_Learning_Foundations`](../02_Deep_Learning_Foundations/README.md) | Week-by-week study material |
| [`03_Transformers_and_LLMs`](../03_Transformers_and_LLMs/README.md) | Week-by-week study material |
| [`04_Training_and_Inference_at_Scale`](../04_Training_and_Inference_at_Scale/README.md) | Week-by-week study material |
| [`05_RAG_Evaluation_and_MLOps`](../05_RAG_Evaluation_and_MLOps/README.md) | Week-by-week study material |
| [`06_Vision_Language_and_Document_AI`](../06_Vision_Language_and_Document_AI/README.md) | Week-by-week study material |
| [`07_Research_Papers`](../07_Research_Papers/README.md) | Papers to read for round 2 |
| [`09_Research_Career_Advice`](../09_Research_Career_Advice/README.md) | Presenting, reading papers, telling your project story |
