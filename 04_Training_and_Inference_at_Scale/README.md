# 04 · Training and Inference at Scale

**How big models are trained and served**: GPU memory hierarchy and roofline thinking, FlashAttention, KV cache and MQA/GQA, quantisation, data/tensor/pipeline/expert parallelism, ZeRO/FSDP, DeepSpeed.
This folder serves plan days D22 (pretraining at scale, FlashAttention, KV cache, parallelism) and D23 (post-training efficiency, quantisation).

The BharatGen interview checklist ([`00_Interview_Prep`](../00_Interview_Prep/README.md)) flags distributed training, DeepSpeed, vLLM and PyTorch data loading as likely topics, so this is a high-value folder for the "systems" side of the Vision-team interviews.
Books that go deeper: Stas Bekman's *Machine Learning Engineering* and *Programming Massively Parallel Processors* in [`08_Books`](../08_Books/README.md).

## What is in this folder

| File | Type | What it is | Plan day |
|---|---|---|---|
| [FlashAttention_handwritten-notes_2024-10-07.pdf](handwritten_notes/FlashAttention_handwritten-notes_2024-10-07.pdf) | ✍️ Handwritten | 4 pages on the Stanford MLSys FlashAttention talk: why attention is memory-bound, tiling, recomputation. [details](#flashattention) | D22 |
| [Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf](handwritten_notes/Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf) | ✍️ Handwritten | 8 pages: GPU memory hierarchy, roofline/arithmetic-intensity derivation for a linear layer, KV cache, MQA/GQA, kernel fusion. [details](#transformer-inference-optimization-gpu-kv-cache) | D22, D13 |
| [How-quantization-works_handwritten-notes_2024-10-15.pdf](handwritten_notes/How-quantization-works_handwritten-notes_2024-10-15.pdf) | ✍️ Handwritten | 3 pages: FP16 bit layout, memory = bits/8 × params, absmax quantisation, PTQ vs QAT. [details](#how-quantization-works) | D23 |
| [Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf](handwritten_notes/Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf) | ✍️ Handwritten | 11 pages on the Ultra-Scale Playbook: all-reduce, gradient accumulation, ZeRO/FSDP, tensor/pipeline/context/expert parallelism, bubbles. [details](#ultra-scale-playbook-parallelism) | D22, D9 |
| [Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg](handwritten_notes/Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg) | ✍️ Handwritten | One handwritten page: Llama-3-405B training compute with FLOPs ≈ 6·N·D (15.6T tokens × 405B params ≈ 3.8e25 FLOPs), 16k H100s, ~70 days. [details](#llama-3-training-compute-estimate-page-from-a-cs229-llm-lecture) | D22 |
| [DeepSpeed-Under-the-Hood_saved-article_Srikaran_Medium_2024-04.pdf](saved_articles/DeepSpeed-Under-the-Hood_saved-article_Srikaran_Medium_2024-04.pdf) | 🌐 Saved web article | *DeepSpeed Under the Hood* (Srikaran, Medium, Apr 2024), 25 printed pages: ZeRO stages, offloading and large-scale training with DeepSpeed. [details](#deepspeed-under-the-hood-article) | D22 |
| [Making-Deep-Learning-Go-Brrrr-From-First-Principles_saved-article_Horace-He.pdf](saved_articles/Making-Deep-Learning-Go-Brrrr-From-First-Principles_saved-article_Horace-He.pdf) | 🌐 Saved web article | Horace He, *Making Deep Learning Go Brrrr From First Principles*: compute-, memory- and overhead-bound regimes. Pairs with the inference-optimisation notes. [details](#making-deep-learning-go-brrrr-article) | D22 |
| [The-Ultra-Scale-Playbook_saved-web-page_Hugging-Face-Nanotron.pdf](saved_articles/The-Ultra-Scale-Playbook_saved-web-page_Hugging-Face-Nanotron.pdf) | 🌐 Saved web article | Full web page of Hugging Face's *Ultra-Scale Playbook* captured as one very long single-page PDF (4000+ scaling experiments on up to 512 GPUs). Companion of the handwritten notes above. [details](#the-ultra-scale-playbook-web-page) | D22 |

_Plan day = day in the 30-day interview plan, see [`00_Interview_Prep`](../00_Interview_Prep/README.md)._

## Suggested reading order
1. Horace He, *Brrrr* (saved article) → mental model for compute/memory/overhead bound.
2. Handwritten *Transformer inference optimization* → roofline derivation, KV cache, MQA/GQA.
3. Handwritten *FlashAttention* → why tiling + recomputation help.
4. Handwritten *How quantization works* → memory formulas, absmax scale, PTQ/QAT.
5. Ultra-Scale Playbook (handwritten notes + saved page) → parallelism axes; then DeepSpeed article for ZeRO in practice.
6. The compute-estimate page (`…Llama3-training-compute-6ND…`) as a worked example of FLOPs ≈ 6·N·D.

## Corrections to remember (found while reading the notes)
- *Ultra-Scale* note, page 8 writes All-Reduce = 2×All-Gather + 2×Reduce-Scatter; page 5 (and the standard result) is **All-Reduce = Reduce-Scatter + All-Gather**.
- *Inference optimisation* note writes "CPU" where it means **GPU** in several headings.
- *Quantization* note writes `b = # of bytes`; it should be **bits**.

## In-depth notes on each file

Each entry below was written after opening and reading the file page by page. Handwritten files have no text layer, so these descriptions are the searchable version of them.

### FlashAttention

File: [FlashAttention_handwritten-notes_2024-10-07.pdf](handwritten_notes/FlashAttention_handwritten-notes_2024-10-07.pdf) · renamed from `Main/1_Flash Attention - Stanford [7 Oct 24].pdf`

**Type and legibility:** Handwritten, maroon/dark-red ink; URL on page 1 is typed-looking small text (the URL is probably handwritten small or pasted; looks typed, so the page is "mixed" at most for that single line). Legible, with a couple of cramped lines.

**Source:** YouTube video, URL written/printed at top of page 1: `https://youtu.be/gMOAud7hZg4?list=PLSrTvUm384I9PV10koj_cqit9OfbJXEkq` ("Stanford, MLSys, Video 67"). Topic line: "Flash Attention (F.A): Fast and Memory Efficient Exact Attention with IO Awareness" (the FlashAttention paper title).

**Contents**
- **p1:** Why FA? Three reasons for modelling longer sequences: (1) NLP: large context is required to understand books, plays etc.; (2) CV: higher resolution gives better insights, medical images; (3) time series, audio, video, medical images: sequences of millions of steps. Challenge: scaling transformers to longer sequences (GPT-3 context length 2048). FA helps to train faster and with longer context. Two main ideas in FA to reduce GPU memory IOs: (1) Tiling, (2) Recomputation. Claims: speed ~3x faster (written "3 time faster"); memory efficient, 10-20x for exact attention; sequence length up to 16K ("16k", partly hard to read).
- **p2:** Table of contents: Background; F.A Method; Empirical validation. **Background:** Q = query, K = key, V = value, N = sequence length (2K, 8K, 16K), d = head dimension (64, 128...). Transformer block sketch (encoders stacked, MLP + attention). Attention is the heart of the transformer; attention is bottlenecked by memory reads/writes. Formula O = Dropout(Softmax(Mask(QK^T))) V. Diagram of the pipeline: Q (N x d) x K^T (N x d) -> attention matrix A = QK^T (N x N) -> masked A -> A = softmax(A) -> A = dropout(A) -> O = AV (N x d).
- **p3:** Problem: a lot of time is spent on reading/writing in GPU instead of calculations. In GPT-2 attention, masking, softmax and dropout take more time than matrix multiplication. Hardware: memory hierarchy; diagram of Streaming Multiprocessors each with Compute + SRAM, HBM below, labelled "slow data transfer" between HBM and SRAM (GPU #1); SRAM is much smaller but much faster. Computation flow: inputs -> HBM -> SRAM <-> compute (softmax, matmul etc.) -> HBM; data moves back and forth between HBM and SRAM. **Method:** challenges to reduce HBM reads/writes: compute by blocks: (1) compute softmax reduction without access to full input; (2) backward pass without storing the large attention matrix from forward.
- **p4:** Techniques: **Tiling**: restructure the algorithm to load block by block from HBM to SRAM to compute attention; decomposes the large softmax into smaller ones by scaling. Steps: (1) load inputs by block from HBM to SRAM; (2) on-chip compute attention output w.r.t. that block; (3) update output in HBM by scaling (rescaling the running softmax). **Recomputation**: don't store the attention matrix from forward; recompute it in backward. By storing softmax normalisation factors from the forward pass (size N) one can quickly recompute attention in backward from inputs in SRAM.
- Empirical validation section listed in the table of contents is not reached (no pages on it).

**Interview questions this helps answer**
1. Why is standard attention memory-bound and what does "IO-aware" mean?
2. Explain tiling and the online-softmax rescaling trick in FlashAttention.
3. Why does FlashAttention recompute the attention matrix in backward, and what is stored instead (softmax statistics of size N)?
4. What is the memory/time complexity of exact attention vs FlashAttention (O(N^2) memory vs O(N) extra), and what speed-ups are reported?
5. Describe the GPU memory hierarchy (SRAM vs HBM) relevant to attention.
6. Why does masking/softmax/dropout dominate over the matmul in GPT-2 attention?

**Plan-day mapping:** Day 22 (FlashAttention, KV cache, memory hierarchy); also Day 13 (attention maths).

**Issues and flags:** The actual online-softmax update equations (running max m and sum l, rescaling factors) are not written, only described in words. The "Empirical validation" part is missing. Numbers (3x, 10-20x, 16K) were copied from the talk and should be verified against the paper. Page 4 has a red strip along the left edge (scan artefact). The "US" under the date is unexplained. No personal info.

---

---

### Transformer inference optimization GPU KV cache

File: [Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf](handwritten_notes/Transformer-inference-optimization-GPU-KV-cache_handwritten-notes_2024-10-14.pdf) · renamed from `Main/17_Transformers inference  optimization 14 Oct 2024.pdf`

**Type and legibility:** Handwritten, mostly dark blue/black ink with a few blue annotations; ruled spiral notebook (spiral binding visible). Clear and well-organised; the best-structured of the batch for maths.

**Source:** Top of page 1 in blue ink: "Astralord.github.io" (guess: `astralord.github.io`) "Link :- Transformer Inference Optimization Toolkit". I.e. the blog post "Transformer Inference Optimization Toolkit" on the astralord github.io site. No full URL path written.

**Contents**
- **p1 GPU architecture** (note: written "CPU's Architecture" but clearly means GPU; "GPU" is misspelled as CPU in places, flag): Streaming Processor (SM) "like cores in CPU", basic GPU block containing instruction schedulers and instruction execution pipelines. HBM (high-bandwidth memory): special off-chip memory where data is initially stored and written back; physically bonded to the GPU in stacked layers with 1000s of pins giving massive parallel data throughput. Throughput defined as number of items/instructions a GPU can process simultaneously / samples processed per second. SM accesses data and code from HBM via L2 cache, an intermediate level between off-chip and on-chip memory that caches data shared among multiple SMs.
- **p2:** Each SM has its own L1 cache (managed by the GPU itself) and Shared Memory (SRAM), which is faster than HBM, on-chip, and managed by the programmer. NVLink: high-bandwidth interconnect for GPUs to talk to each other; PCIe bus: lets GPUs talk to the outside world, common on motherboards. Single node = 8 GPUs packed together. GPU capability metrics: (1) compute performance in TFLOPS (trillion float ops/s); (2) GPU memory needed to store model parameters, example GPT 175B params = 350 GB in fp16; (3) memory bandwidth in GB/s (speed of bytes moving from memory to processing units).
- **p3:** Comparison table. Tu(ring)(2018) (labelled "Tu Graphic Card (2018)"): 65 TFLOPS, 40 SMs, 64 KB L1, 4 MB L2, 1.3 TB/s bandwidth (written next to L2/HBM; layout ambiguous), 16 GB HBM with 300 GB/s bandwidth. A100 (2020): 312 TFLOPS, 108 SMs, 192 KB L1 cache, 40 MB L2, 80 GB HBM with 1.55 TB/s bandwidth. Note "GPU capabilities grow exponentially fast". Bottlenecks: (1) compute bound (arithmetic time > other ops such as memory access); (2) memory bound (memory access time > compute time; e.g. element-wise ops like activation functions, dropout; reductions like sum, softmax, normalization); (3) overhead bound (everything else, e.g. communication bound, interpreter bound). Arithmetic intensity = ratio of ops:bytes, to know if compute- or memory-bound.
- **p4 Worked example** "Is a linear layer forward pass on an A100 memory- or compute-bound?" x in R^(B x d) (B = batch size, d = embedding dim), W in R^(d x d). FLOPs = 2Bd^2. T_compute = 2Bd^2 / (312 x 10^12) s. Memory: 2d^2 bytes (fp16 weights) to read W. With B << d: T_memory = 2d^2 / (1.55 x 10^12) s. Arithmetic intensity = #flops/#bytes, compared against compute performance / memory bandwidth.
- **p5:** T_compute / T_memory = B / 200 (about 312/1.55 ~ 200). So if batch size B < 200 the layer is memory bound; increasing B beyond 200 raises compute time while memory transfer time stays constant, so it becomes compute bound. **High-level algorithmic optimisation:** Attention(Q,K,V) = softmax(QK^T / sqrt(d)) V with Q in R^(L x d), K,V in R^(M x d), L,M = sequence lengths; Multi-head attention = [head_1..head_h] W^O with head_i = Attention(Q W_i^Q, K W_i^K, V W_i^V); W^Q, W^K, W^V, W^O learnable; if Q = K it is multi-head self-attention, if Q != K cross-attention.
- **p6:** Text generation stages: (1) prefill, (2) auto-regressive decoding. Fact: GPU compute capacity is orders of magnitude higher than memory bandwidth. **KV cache:** cache K and V values during generation to avoid redundant computation for long sequences; at each step K,V of the last token are appended to the cache. Issue: needs lots of HBM capacity, or load from CPU DRAM, which is 1-2 orders of magnitude slower than HBM. **Multi-Query Attention (MQA)** (written "Multi Query Attention / Grouped Query Attention :- [MQA]"): shares cached key-value pairs across multiple queries, reducing memory requirements during next-token generation and giving higher inference throughput.
- **p7:** MQA cuts model parameters and causes quality degradation; fix = GQA (Grouped Query Attention), which interpolates between MHA and MQA. **CUDA kernel fusion:** GPU runs thousands of parallel operations called threads; each thread has its own memory called registers; threads on the same SM can be grouped into thread blocks (max 1024 threads) executing at the same time; threads within a block can load data from global memory (HBM) into shared memory (SRAM) and write results back. Warps: when an SM is given one or more thread blocks it partitions them into warps; warp = set of 32 threads. Grid: multiple thread blocks combined.
- **p8:** Kernel: all computations are defined in kernels, small C++ functions executed in parallel by different threads, launched as a grid. Tensor cores: specialised units for matrix multiplies. Kernel fusion: implementation of a kernel that performs multiple computations at once without extra memory access; custom CUDA kernels, Triton, Pallas (JAX) mentioned as tools. Rest of page blank.
- Diagrams: SM/memory hierarchy is described textually; no drawn figure except tree for SM components. Equations are the main content.

**Interview questions this helps answer**
1. Explain the GPU memory hierarchy (registers, L1/shared SRAM, L2, HBM) and why attention is memory-bound.
2. Is a linear layer at batch size B memory- or compute-bound on an A100? Derive the B ~ 200 threshold (FLOPs 2Bd^2 vs bytes 2d^2).
3. Define arithmetic intensity and compute-/memory-/overhead-bound regimes, with examples of each op type.
4. What is the KV cache, why does it speed up decoding, and what are its memory costs?
5. MHA vs MQA vs GQA: trade-offs between memory/throughput and quality.
6. What is kernel fusion and why does it help (thread/warp/block/grid vocabulary; Triton)?

**Plan-day mapping:** Day 22 (KV cache, FlashAttention background, GPU memory hierarchy) and Day 13 (attention/MHA formulas); MQA/GQA also Day 13/22.

**Issues and flags:** "CPU" is repeatedly written where "GPU" is meant (p1 heading and p1-p2 text); "Tu graphics card" is almost certainly NVIDIA Turing/T4-class (guess: V100/Turing); the Turing bandwidth line (1.3 TB/s) vs "300 GB/s" is ambiguous in layout and should be rechecked against the source (T4 is ~320 GB/s with 16 GB). "MQA" label in p6 header reads "[MQA]". The ratio B/200 is rounded (312/1.55 ~ 201). No personal info.

---

---

### How quantization works

File: [How-quantization-works_handwritten-notes_2024-10-15.pdf](handwritten_notes/How-quantization-works_handwritten-notes_2024-10-15.pdf) · renamed from `Main/19_how does quantization work.pdf`

**Type and legibility:** Handwritten, blue ink; page 3 in a larger, rounder hand, apparently written with a different pen or scanned at a different scale. Legible.

**Source:** URL on page 1 (top right), as written: `https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization#%C2%A7the-era-of-bit-llms-bitnet` (Maarten Grootendorst, "A Visual Guide to Quantization").

**Contents**
- **p1 "How does Quantization Work":**
  - IEEE 754 standard of representing numbers. FP16 (float 16-bit) drawn as a bit layout: sign (1 bit, (-1)^n with n in {0,1}), exponent (5 bits, boxes labelled 2^4..2^0), fraction/mantissa/significand (10 bits, boxes 2^-1, 2^-2, 2^-3 ... 2^-10).
  - Higher bit width = higher precision. Dynamic range = interval of representable numbers for a given representation; precision = distance between two neighbouring values (low distance = high precision; inversely proportional). Number-line sketch with min -127 and max 127 as an example of dynamic range.
  - **Memory formula (boxed):** memory = (nr_bits / 8) x nr_params.
  - Most models are in FP32 (full precision); a 70B-parameter model needs 280 GB. Worked: 32-bit: 32/8 x 70B = 280 GB; 64-bit: 64/8 x 70B = 560 GB; 16-bit: 16/8 x 70B = 140 GB.
- **p2:**
  - If precision falls, accuracy of the model falls; goal: reduce bits while maintaining accuracy.
  - int8 range [-127, 127] (8 bits); FP32 range [-3.4e38, 3.4e38] (32 bits).
  - Symmetric quantization = symmetric around zero; asymmetric = vice versa.
  - Absolute-maximum (absmax) quantization is a form of symmetric quantization. Scaling factor (boxed): s = (2^(b-1) - 1) / alpha, where b = number of bits to quantize to (written "# of bytes", probably meant bits) and alpha = highest absolute value. Quantized value: x_quantized = round(s . x).
  - Linear layer y = w.x + b: weights w and bias b are "static values"; activations (x, y) are "dynamic values" that continuously get updated after each hidden layer.
- **p3 "Calibrating quantization":** Methods: (1) PTQ Post-Training Quantization: quantization after training; (2) QAT Quantization-Aware Training: during training / fine-tuning. PTQ is done after training via symmetric or asymmetric quantization; for activations (x, y) the values are not known in advance (they depend on inference of the model), so it needs (1) dynamic quantization and (2) static quantization for activations. (Details of static vs dynamic not elaborated; notes stop here.)
- Diagrams: FP16 bit-field boxes (p1), a number-line for dynamic range (p1), boxed formulas (p1-p2), a bracket diagram of w.x+b labelling static vs dynamic parts (p2).

**Interview questions this helps answer**
1. How are FP32/FP16 numbers laid out (sign/exponent/mantissa) and what are dynamic range vs precision?
2. How much memory does a 70B model need in FP32/FP16/INT8/INT4 (bits/8 x params)?
3. Explain symmetric (absmax) vs asymmetric quantization and write the scale/round formulas.
4. Difference between PTQ and QAT; between static and dynamic quantization of activations.
5. Why are weights easier to quantize than activations?
6. What accuracy/latency trade-offs does quantization introduce?

**Plan-day mapping:** Day 23 (post-training / quantisation / LoRA); also Day 22 (memory budgeting of weights).

**Issues and flags:** "b = # of bytes" should be bits. The note does not cover zero-point asymmetric formulas, calibration set/min-max/percentile, GPTQ/GGUF/BitNet (the linked article covers them; the URL anchor mentions "the era of 1-bit LLMs / BitNet" but no notes on it appear). The FP16 exponent boxes are drawn as 2^4..2^0 (five bits) as expected. The "dynamic range min -127 max 127" is an int8 example. No personal info.

---

---

### Ultra Scale Playbook parallelism

File: [Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf](handwritten_notes/Ultra-Scale-Playbook-parallelism_handwritten-notes_2025-03-06.pdf) · renamed from `Main/24_Ultra Scale Playbook 6 Mar 2025.pdf`

**Type and legibility:** Handwritten, mostly blue pen; page 11 (Expert Parallelism) in a different blue/darker pen. Pages 1-2 on ruled loose sheets, rest on plain paper. Legible overall; the pipeline-schedule diagram (p9) is cramped, and a few words (p4 "model.no.sync()") are small.

**Source:** Title "The Ultra Scale Playbook" (Hugging Face blog/playbook "The Ultra-Scale Playbook: Training LLMs on GPU Clusters", the name suggests; the page does not give the URL). Page 2 header: "Ultra Scale Playbook Lecture Video" with date 2/3/25, so pages 2-11 follow a video lecture (channel not written). No URL on any page.

**Contents**
- **p1:** Outline of the playbook: (1) intros and theory and concepts; (2) parallelising the model and increasing throughput by scaling up GPUs; (3) clean code implementation; (4) real training efficiency benchmarks. "Memory usage is a hard limitation." Training with 1 GPU: forward pass (1) -> backward pass (2) -> optimisation step (3). Batch size is expressed in tokens: bst = bs x seq (samples x input sequence length). "What all is stored in memory? Model weights ..." (list not continued on this page).
- **p2 (Lecture video, 2/3/25):** Reliability issues: each GPU sees a different chunk of data and different gradients so they must be summed up later. Diagram: layers (nodes) 0,1,2 forward arrows and 0,1,2 backward. **All-reduce** = distributed communication; have all GPUs apply a function (e.g. summation or averaging) to data present on each node and all of them get the same output.
- **p3:** Reduce sends the result to the root node; All-Reduce sends the result to all nodes. Example: sum of numbers on each node with nodes connected in a ring (Node 1 -> Node 2 (sum N1+N2) -> Node 3 ... -> Node N, then the summed number is circulated back). GPUs work well on large tensors rather than small ones, so in backprop gradients are grouped into **buckets** ("bucketing gradients", an optimisation; analogy: one big box instead of many small boxes) which reduces computation overhead and speeds up communication.
- **p4:** Two important things in GPU: GPU computation and GPU communication; always try to improve both. **Gradient accumulation:** each GPU sees a new batch, then gradient accumulation; gradient accumulation + data parallelism. Careful when synchronising gradients: all-reduce is auto-triggered after each backward pass during accumulation; use `model.no_sync()` (written "model.no-sync()") to avoid it. **Global batch size (gbs) = micro-batch size (batch size seen by each GPU) x grad_acc x dp.** Gradient accumulation takes the least communication since it only communicates gradients (reading: data parallelism takes the least number of communication, because it only communicates gradients).
- **p5:** As more nodes are used, DP throughput scaling keeps losing (bar chart of throughput falling as nodes N1..N5 added). **All-Reduce = Reduce-Scatter + All-Gather**; All-Reduce takes 2x the time of Reduce-Scatter, so use only reduce-scatter whenever possible; all-gather after the optimiser step. **ZeRO-3 / FSDP:** most-used data parallelism, shards the weights; needs an all-gather always; no much change in DP code but changes in tensor parallelism; "like CPU offloading but for GPU".
- **p6:** Interconnects: in a single node GPUs communicate via NVLink (fastest); across nodes EFA or InfiniBand (a little slower); GPU-CPU communication is slowest. **Tensor parallelism:** (data and tensor parallelism are the toughest). General multiplication example: X (4 x 2, entries 0..7) @ W (2 x 2: [10 30; 20 40]) = Y (4 x 2: [20 40; 80 180?; 140 320; 200 460?], values partly hard to read). In TP tensors are split into N shards along particular dimensions, distributed across N GPUs. Diagram: column-wise sharding of W into W_0 and W_1, each GPU computes X @ W_i = Y_i, then all-gather to form Y.
- **p7:** Multi-node GPU inference: tensor parallelism + pipeline parallelism (TP = number of GPUs per node; PP = number of nodes). In TP we shard along the hidden dimension. **Shard** = dividing the model into pieces / parallelising technique to distribute a large model across devices. Types: Tensor Parallelism and Pipeline Parallelism (for a model too large for a single GPU); Data Parallelism (model fits but dataset is large); Optimizer sharding (ZeRO) (when optimizer states are too big): Stage 1 only optimizer states; Stage 2 optimizer states + gradients; Stage 3 model parameters + optimizer + gradients. Conjugate operator notation: f = no operation (forward) / f* = all-reduce; g = all-gather / g* = reduce-scatter along the sequence direction.
- **p8:** In TP: column-linear shards activations, row-linear shards restore the hidden dimension; there is only one all-reduce which comes after the row-linear operation; TP is mostly used within a node. "Summing up: All-reduce = (2 x all-gather) + (2 x reduce-scatter)" as written (the standard identity is All-Reduce = Reduce-Scatter + All-Gather, so this line looks inconsistent with p5; flag). **Context parallelism:** issue when we want to scale sequence length, activations become a very big issue as we have to do activation recomputation; uses all-to-all (written "All to All"). **Pipeline parallelism:** issue: parallelising data/model across multiple nodes, bandwidth decreases very quickly as we move towards multiple nodes; goal is least number of collectives; shards the total model along the layers, similar to ZeRO-3 (GPU1: first 4 layers, GPU2: next 4 layers ...).
- **p9:** Example: 16 layers across 4 GPUs (4 layers on each GPU). Diagram: forward staircase (GPU1 runs layers 1-4, GPU2 5-8, GPU3 9-12, GPU4 13-16), then backward staircase in reverse. **All-forward-all-backward (AFAB):** first do all forward passes, then all backward passes. Send many micro-batches: first process forward for a micro-batch and send to the 2nd GPU; instead of waiting, GPU1 does forward for another micro-batch. A small micro-batch timeline for GPUs 1-4 (forward 1..8 and backward 1..8 rows) is sketched.
- **p10 "One forward one backward" (1F1B):** middle/steady state: do forward for a micro-batch, send activation to next GPU, forward for another micro-batch, and so on; in the last GPU the same GPU does forward and backward then sends gradients; pattern F B F B F B. **Bubble time** = idle time for GPUs while computing; need to reduce bubble time; "ZeRO-3 doesn't have bubble time". Variants listed: "ZeRO and Bubble / Double" (reads like zero-bubble / DualPipe-style schedule, guess): forward, backward, backward for input, backward for weight, overlapped forward and backward.
- **p11 Expert parallelism:** applies only to experts, only when we have MoE; no simple way of defining EP; each GPU gets a different expert model and attention stays the same; each GPU gets a different batch of data. Summary of parallelism axes: DP: along batch dimension; TP: along hidden dimension; Sequence and Context P: along sequence dimension; Pipeline P: along model layers; EP: along model experts.

**Interview questions this helps answer**
1. Explain data, tensor, pipeline, sequence/context and expert parallelism and which tensor dimension each splits.
2. What is all-reduce, and how does it decompose into reduce-scatter + all-gather (ring algorithm)?
3. How do ZeRO stages 1/2/3 (FSDP) shard optimizer states, gradients and parameters, and what communication does each need?
4. How do gradient accumulation and global batch size interact with DP (gbs = mbs x grad_acc x dp)?
5. What is the pipeline bubble, and how do AFAB, 1F1B and zero-bubble schedules reduce it?
6. Column- vs row-parallel linear layers in tensor parallelism (Megatron style) and where the single all-reduce is placed.
7. What is MoE expert parallelism and how does it interact with attention (replicated) layers?

**Plan-day mapping:** Day 22 (parallelism, LLM pretraining at scale); also Day 9 (training optimisation: gradient accumulation, ZeRO, memory for weights/optimizer).

**Issues and flags:**
- Date ambiguity (filename 6 Mar 2025 vs page-2 header "2/3/25").
- p8 equation "All-Reduce = (2 x All-Gather) + (2 x Reduce-Scatter)" conflicts with p5 (All-Reduce = Reduce-Scatter + All-Gather, takes 2x reduce-scatter time); the p8 line is probably a slip.
- p4 "data parallelism takes least number of communication" sentence is ambiguous.
- p6 matrix output values are hard to read (and the second-row product shown does not look consistent with X@W; likely transcription error).
- p1 memory-contents list (weights, gradients, optimizer states, activations) is not continued; the memory accounting formulas (e.g. 16 bytes/param for mixed-precision Adam) are NOT in these notes.
- Source for the "lecture video" is not recorded. No personal info, keys or IPs.

---

---

### Llama-3 training compute estimate (page from a CS229 LLM lecture)

File: [Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg](handwritten_notes/Stanford-CS229-LLM-lecture_Llama3-training-compute-6ND_handwritten-note_2024-11-09.jpg) · renamed from `Main/JPG_1. Stanford CS229 LLM Lecture Notes.jpg`

- Type: image of a single handwritten page (black ink on white/plain paper, phone photo, 1985x3056, 1.6 MB). Handwriting is different from the blue-ink Devansh notes. Likely Hrithik's own (guess; README #10 lists it among his own items, and the date 9/11/24 matches his Nov 2024 note files).
- Date at top-left reads "9/11/24" (probably 9 Nov 2024, Indian dd/mm/yy; guess).
- Heading: "Stanford LLM Lecture CS229". README #10 links a YouTube video (id 9vM4p9NN0Ts), presumably the CS229 "Building LLMs" lecture (guess; I did not open the link).
- Full transcription (everything on the page):
  - Flops = 6 x [data size] x (Parameters)
  - LLAMA 3 - 405 (B): Flops = 6 x data x Param; data = 15.6 Trillion tokens; Param = 405 Billion; Flops = 6 x [15.6 e12] x [405 e9]; boxed result: "Flops = 3.8 e25 flops"
  - Compute = 16k H100 (GPUs); Training time = 70 days
  - Next model ~ x10 flops
  - Small table: GPUs | Optimised for | Throughput ; CPUs | Latency
- Interview relevance: high for D22 (LLM pretraining/scaling laws: the 6ND rule, back-of-envelope compute and time). Quick sanity check you can say in an interview: 6 x 15.6e12 x 405e9 = 3.79e25; on 16k H100 at ~40% of ~1e15 bf16 FLOP/s that is roughly 70 days. It is only one page, so treat it as a flashcard, not a lecture summary.

---

### DeepSpeed Under the Hood (article)

File: [DeepSpeed-Under-the-Hood_saved-article_Srikaran_Medium_2024-04.pdf](saved_articles/DeepSpeed-Under-the-Hood_saved-article_Srikaran_Medium_2024-04.pdf) · renamed from `Main/13_DeepSpeed Under the Hood_ Revolutionising AI with Large-Scale Model Training _ by Srikaran _ Medium.pdf`

**Type:** Medium article by Srikaran (published 9 Apr 2024), printed to PDF on 9 Oct 2024, 25 pages. **Contents:** what DeepSpeed is (Microsoft's PyTorch optimisation library), why training billion-parameter models hits hardware limits, a refresher on data vs model parallelism (and why plain data parallelism does not shrink per-device memory while model parallelism does not scale well across nodes, using Megatron-LM as the example), then data parallelism, tensor parallelism and pipeline parallelism, DeepSpeed's ZeRO memory optimisation, and DeepSpeed sparse attention (the challenge with standard attention, how sparse attention works, benefits and applications). **Use:** gives the 'why' behind ZeRO-1/2/3 that the handwritten Ultra-Scale notes only list. Matches the README (original list) entry about large-scale training.

---

### Making Deep Learning Go Brrrr (article)

File: [Making-Deep-Learning-Go-Brrrr-From-First-Principles_saved-article_Horace-He.pdf](saved_articles/Making-Deep-Learning-Go-Brrrr-From-First-Principles_saved-article_Horace-He.pdf) · renamed from `Main/GPUs/1_Making Deep Learning go Brrrr From First Principles.pdf`

**Type:** blog post by Horace He printed from the browser on 10 Oct 2024 (13 pages). **Contents:** a first-principles way to speed up a deep-learning model: figure out whether the time goes into compute, memory bandwidth or framework overhead before applying tricks. Covers the three regimes, why elementwise ops are memory-bound, operator fusion and why a GPU's 'factory' analogy (compute vs the warehouse it reads from) explains most speed-ups. **Use:** the conceptual base for the roofline derivation in the handwritten *Transformer inference optimization* notes, and for FlashAttention.

---

### The Ultra-Scale Playbook (web page)

File: [The-Ultra-Scale-Playbook_saved-web-page_Hugging-Face-Nanotron.pdf](saved_articles/The-Ultra-Scale-Playbook_saved-web-page_Hugging-Face-Nanotron.pdf) · renamed from `Main/GPUs/2_The_Ultra-Scale_Playbook_Training_LLMs_on_GPU_Clusters.pdf`

**Type:** the Hugging Face / Nanotron web page *The Ultra-Scale Playbook: Training LLMs on GPU Clusters* captured by Safari as ONE page (about 1134 x 102,000 pt, so it scrolls instead of paginating; text is selectable and searchable). Authors include Nouamane Tazi and Ferdinand Mom. **Contents:** 4,000+ scaling experiments on up to 512 GPUs; training on one GPU, memory usage, data/tensor/sequence/context/pipeline/expert parallelism, ZeRO, communication overlap, benchmarks. **Use:** the reference behind the handwritten *Ultra-Scale Playbook* notes. Open it in a viewer that supports very tall pages, or use the original site (https://huggingface.co/spaces/nanotron/ultrascale-playbook).

---
