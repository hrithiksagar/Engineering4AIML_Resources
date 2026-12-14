# Raghu interview-prep checklist: outline and gap analysis

Source file: [Raghu_ML-AI-GenAI-roles_interview-prep-topic-checklist.pdf](Raghu_ML-AI-GenAI-roles_interview-prep-topic-checklist.pdf) (renamed from `Main/ML_AI_GenAI_Roles_Interview prep topics.pdf`).

- Type: typed (Google Docs export, 17 pages, 21 KB of text, pure bullet checklist, no explanations, no links). Title metadata "Raghu Interview Prep". Authorship: the title suggests it came from someone called Raghu (guess; Hrithik should confirm who).
- Structure: the document begins with the word "Priority", followed by four blocks (DL Architectures, Library-Specific, VLM Specific, VLM Techniques & Components), then a block headed "Other Topics". My reading (guess): the first four blocks are the PRIORITY topics and "Other Topics" is the lower-priority general syllabus.

#### Faithful outline (page = where the heading starts)

**PRIORITY**

*DL Architectures* (p1-2)
- Classical CNN: LeNet, AlexNet, VGG, GoogLeNet/Inception, ResNet, DenseNet, MobileNet, EfficientNet
- Recurrent: RNN, LSTM, GRU
- Transformers & variants: Transformer, BERT, GPT (1-4), T5, LLaMA, Mistral, Gemma
- Vision Transformers: ViT, Swin, DeiT
- Autoencoders: AE, VAE, VQ-VAE
- GANs: GAN, DCGAN, CycleGAN, StyleGAN, BigGAN
- Diffusion: DDPM, Latent Diffusion, Denoising Score Matching

*Library-Specific* (p2-4)
- PyTorch Core: tensors & autograd, nn.Module/forward, optimizers, loss functions, CUDA/device mgmt, hooks & callbacks
- Custom Dataloaders: Dataset/DataLoader, __getitem__/__len__, collate_fn, iterable datasets, multi-worker loading, custom transforms/augmentation
- Multi-node training: torchrun, env vars, torch.distributed.launch (legacy), master addr/rank/world size
- Distributed training ("5D parallelism"): DDP, tensor parallel (Megatron), pipeline parallel, expert parallel (MoE/Switch), sequence parallel, gradient accumulation, activation checkpointing
- DeepSpeed: ZeRO-1/2/3, ZeRO-Offload, activation partitioning, mixed precision FP16/BF16, sparse attention, deepspeed.initialize + config JSON, 3D parallelism
- Accelerate (HF): launch/config, multi-GPU/TPU/multi-node, device placement, mixed precision, checkpointing/logging
- Transformers (HF): AutoModel/AutoTokenizer, hub, Trainer/TrainingArguments, task pipelines, integration with Accelerate/DeepSpeed/PEFT, ONNX/TorchScript export
- vLLM: continuous batching/PagedAttention, OpenAI-compatible API, streaming, KV-cache management, throughput serving
- SGLang internals: declarative workflow DSL, streaming, prompt caching, tool calling, dynamic control flow, vLLM backend

*VLM Specific* (p4-5)
- Foundational contrastive: CLIP, SigLIP, DINO/DINOv2, MetaCLIP, UniCL, CoCa
- Captioning/generation-centric: BLIP, BLIP-2, Pix2Struct, SimVLM, Flamingo, MiniGPT-4, InstructBLIP, PaLI/PaLI-X, GIT, OFA
- Chat-centric multimodal LLMs: LLaVA, LLaVA-1.5/Next, Qwen-VL(-Chat), mPLUG-Owl/Owl-ViT, CogVLM, MiniCPM-V, InternLM-XComposer/InternVL(-Chat), Phi-3 Vision, Florence-2, Gemma-3
- Misc: SAM, DETR/GLIP/GIT/GRIT, OWL-ViT/GroundingDINO

*VLM Techniques & Components* (p5-6)
- Vision encoding: Q-Former, Perceiver Resampler, visual token pruning, token merging/pooling, fused patches
- Resolution/memory: H-Reducer, pixel shuffle/unshuffle, patch merging, spatial feature pooling, multi-scale features
- Input conditioning: bounding-box embedding, region features, learned queries, scene graphs/layout encoding, visual prompt tuning
- Multimodal pretraining objectives: ITC, ITM, MLM, MIM, VQA supervision, caption generation, referential grounding
- Training & alignment: visual instruction tuning, LoRA/QLoRA for vision modules, V-L alignment losses, cross-modal attention, co-attention

**OTHER TOPICS** (p6 onward)

*ML Fundamentals* (p6-8)
- Core concepts: supervised, unsupervised, semi-supervised, RL, online, transfer, self-supervised
- Models: linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM/CatBoost), kNN, SVM, Naive Bayes, clustering (k-means, DBSCAN, hierarchical), HMM
- Evaluation: train/test split, CV, bias-variance, over/underfitting, P/R/F1, ROC/AUC, confusion matrix, log loss/hinge/MAE/MSE/RMSE
- Optimization: GD, SGD, momentum/Nesterov, Adam/RMSProp/Adagrad, LR scheduling
- Feature engineering: one-hot, label encoding, scaling, binning, polynomial features, dim-reduction (PCA, t-SNE, UMAP)
- Regularization: L1, L2, Elastic Net
- Uncertainty & probabilistic modelling: distributions, Bayes, MLE, MAP

*DL Fundamentals* (p8-9)
- Core: perceptron, activations (ReLU, sigmoid, tanh, GELU), MLP, backprop, losses, epoch/batch/iteration, vanishing/exploding gradients, init (Xavier, He), dropout, BatchNorm, LayerNorm, residual connections, attention, positional encoding
- Training techniques: optimisers, LR scheduling (step/cosine/warmup), early stopping, augmentation, regularisation, transfer learning, fine-tuning vs feature extraction, pretraining
- Sequences: seq2seq, encoder-decoder, attention models, causal masking
- Vision: convolutions, receptive field, classification, detection (Faster R-CNN, YOLO, SSD), segmentation (U-Net, DeepLab)
- NLP: Word2Vec/GloVe, positional embeddings, BERT/GPT, MLM/CLM/NSP, tokenisation (BPE, WordPiece, SentencePiece)
- Tooling: TF/PyTorch/JAX, GPU/TPU, mixed precision, checkpointing, TensorBoard/W&B

*Computer Vision* (p9-11)
- Fundamentals: image representation, convolution/filters, histogram equalisation, thresholding (global/adaptive/Otsu), morphology, colour spaces, resize/crop/pad, image pyramids, DFT/FFT
- Classical CV: contours, edges (Sobel, Canny), corners (Harris, Shi-Tomasi), descriptors (SIFT, SURF, ORB), matching (BF, FLANN), optical flow, background subtraction, homography/stitching, camera calibration, epipolar geometry, SfM, SLAM
- Segmentation: thresholding, region-based (watershed), k-means, graph-based, DL (U-Net, Mask R-CNN, DeepLab)
- Object detection: Haar, HOG+SVM; R-CNN, Fast, Faster R-CNN, YOLO, SSD, RetinaNet, DETR
- Image classification: AlexNet/ResNet/EfficientNet/ViT, transfer, fine-tuning
- Generation & restoration: denoising, super-resolution (SRCNN, ESRGAN), inpainting, style transfer, Pix2Pix/CycleGAN, GANs, diffusion
- Face & gesture: Viola-Jones, MTCNN, RetinaFace; FaceNet, ArcFace, DeepFace; landmarks; gestures
- 3D vision: depth, stereo, point clouds, 3D reconstruction, LiDAR
- Tools: OpenCV, Pillow, scikit-image, imgaug/Albumentations, MediaPipe, PyTorch/TF

*NLP* (p11-13)
- Core: tokenisation, lemmatisation/stemming, stopwords, POS, NER, dependency and constituency parsing, chunking, n-grams, language modelling, WSD, text normalisation
- Classical: BoW, TF-IDF, rules, regex, n-gram LMs, LSA, LDA
- Embeddings: one-hot, Word2Vec/GloVe/FastText, ELMo/BERT/GPT contextual, Sentence-BERT/USE, positional
- Tasks: classification, sequence labelling, NER, MT, summarisation, QA, generation, chatbots, NLI, coreference, IE, relation extraction, SRL
- Models: BERT, RoBERTa, GPT 1-4, XLNet, T5, ELECTRA, DistilBERT, ALBERT, LLaMA, Mistral, Falcon
- Pretraining objectives: MLM, CLM, NSP, SOP, T5 denoising
- Metrics: accuracy/P/R/F1, BLEU, ROUGE, METEOR, perplexity, Exact Match, NDCG/MRR
- Libraries: NLTK, spaCy, Gensim, HF Transformers, OpenNLP, CoreNLP, AllenNLP, Flair

*RAG* (p13-15)
- Core IR: corpus, indexing (inverted/dense), normalisation, TF-IDF, BM25, vector space model, query-likelihood, query expansion, relevance feedback
- Neural IR: dense (SBERT, DPR), bi-/cross-encoders, ColBERT late interaction, SPLADE, hard-negative mining, ANN (FAISS, ScaNN, HNSW)
- IR metrics: P@K, R@K, F1, MRR, MAP, NDCG, hit rate
- RAG: retrieve-then-generate, FiD vs fusion-in-encoder, top-K, chunking/sliding window, query rewriting; architectures RAG, FiD, REALM, RETRO, Atlas, HyDE, LangChain/LlamaIndex pipelines; components (retriever: BM25/dense/hybrid; generator: T5/BART/GPT/LLaMA/Mistral/Claude; memory store: FAISS/Elasticsearch/Milvus/Pinecone/Weaviate); applications (open-domain QA, conversational agents, legal/biomedical QA, enterprise search, fact grounding); tools (Haystack, LangChain, LlamaIndex, HF, FAISS/ScaNN, Pyserini/Anserini, Elastic/Vespa)

*LLM-centric Topics* (p15-17)
- PEFT: LoRA, QLoRA, prefix tuning, prompt tuning, P-tuning (v2), adapters, BitFit, IA3
- Quantisation: PTQ, QAT, INT8/INT4, GPTQ, AWQ, BitsAndBytes, SmoothQuant
- Pruning & compression: weight/neuron/head pruning, knowledge distillation, teacher-student
- Efficient inference: KV cache, prefill/decode separation, PagedAttention, FlashAttention(-2), GQA, MQA, speculative decoding, continuous batching/streaming
- Multi-modal & sparse architectures: MoE, sparse routing, GLUs, Switch Transformer, router tokens
- Memory optimisation: activation checkpointing, gradient accumulation, ZeRO, offloading, FP16/BF16 mixed precision

#### Overlap with the 30-day plan
- Covered (by plan day): CNN families D10; RNN/LSTM/GRU D12; Transformer D13; BERT/GPT/T5/ViT/CLIP/SSL/tokenisers D15; AE/VAE D16 (VQ-VAE not named); GANs D17; DDPM/LDM D18-19; PEFT (LoRA/QLoRA), quantisation, FlashAttention, KV cache D22-23; VLMs D25; all of "ML Fundamentals" evaluation/regression/SVM/kNN/NB/trees/XGBoost/k-means/PCA D2-D6 (partially); DL fundamentals activations/backprop/init/norms/optimisers D8-9; detection/segmentation D11; embeddings/seq2seq D12.
- NOT covered by the plan (listed in the PDF):
  1. Distributed/systems engineering: multi-node torchrun, DDP/TP/PP/EP/SP, ZeRO/DeepSpeed, Accelerate, HF Trainer, ONNX/TorchScript export, vLLM, SGLang, PagedAttention serving internals.
  2. PyTorch engineering: custom Dataset/DataLoader/collate_fn, hooks, CUDA device mgmt (plan D9 touches training only).
  3. VLM zoo and components in depth: BLIP-2/Q-Former, Perceiver Resampler, Flamingo, InternVL, token pruning/merging, pixel-shuffle, H-Reducer, ITC/ITM objectives, visual instruction tuning, grounding models (GroundingDINO, OWL-ViT, SAM, Florence-2). D25 covers VLMs but likely not at this depth; these are the highest-value gaps for a Vision-team interview.
  4. Classical computer vision (whole block): histogram equalisation, Otsu, morphology, SIFT/ORB, Canny, optical flow, homography, calibration, epipolar geometry, SfM, SLAM, face recognition, 3D vision, OpenCV/Albumentations.
  5. Classical NLP and IR: POS/NER/parsing, TF-IDF, BM25, LSA/LDA, BLEU/ROUGE/perplexity, and the entire RAG/IR block (dense retrieval, ColBERT, FAISS/HNSW, chunking, HyDE, rerankers, MRR/NDCG).
  6. ML odds and ends: DBSCAN, hierarchical clustering, UMAP, L1/Elastic Net, feature engineering (encodings, binning, polynomial), Nesterov/Adagrad, MAE/RMSE.
  7. Model compression: pruning, distillation, SmoothQuant/AWQ/GPTQ details, GQA/MQA, speculative decoding, MoE routing/Switch Transformer.
- Topics in NO list (neither the plan nor this PDF), which interviewers still commonly ask (README #48 and #52 flag them): DSA/coding rounds, C++, SQL, ML system design, MLOps/Docker/K8s/CI/CD, experiment tracking, data pipelines/DVC, statistics (hypothesis testing, A/B tests), behavioural. This PDF has no DSA, SQL, MLOps or system-design content at all.
