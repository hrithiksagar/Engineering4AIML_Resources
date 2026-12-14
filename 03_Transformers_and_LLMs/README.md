# 03 · Transformers and LLMs

**Core architecture and language-model material**: the Transformer from first principles, tokenisation, the GPT/BERT lineage, Llama/Qwen model families and mixture-of-experts.
It maps to plan days D12-D13 (attention and the Transformer), D15 (BERT/GPT/T5, tokenisers) and D22 (LLM pretraining).

Read in this order: Transformer resource list → Transformer decoder notes → tokenizer notes → GPT-1 → Llama 3.1 → MoE.
The primary papers are in [`07_Research_Papers/01_Language_Model_Foundations`](../07_Research_Papers/01_Language_Model_Foundations/) and
[`02_LLM_Families_and_Technical_Reports`](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/).

## What is in this folder

| File | Type | What it is | Plan day |
|---|---|---|---|
| [Transformers_resource-list_RNN-attention-ViT.md](Transformers_resource-list_RNN-attention-ViT.md) | 🔗 Link list | 26 curated resources: d2l.ai RNN/attention chapters, Annotated Transformer, Illustrated Transformer, self-attention from scratch, positional-encoding guides, ViT explainers. 11 are marked *Important*. | D12, D13, D15 |
| [Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf](handwritten_notes/Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf) | ✍️ Handwritten | 15 pages: the full encoder-decoder Transformer drawn and worked through with an English→Hindi example (embeddings, positional encoding, masked attention, cross-attention, FFN, Add&Norm, output softmax). [details](#transformer-encoder-decoder-architecture) | D13 |
| [GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf](handwritten_notes/GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf) | ✍️ Handwritten | 6 pages from Karpathy's *Let's build the GPT tokenizer*: tokens, embedding table, Unicode/UTF-8/16/32, BPE. [details](#gpt-2-tokenizer-bpe-karpathy) | D15 |
| [GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf](handwritten_notes/GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf) | ✍️ Handwritten | 2 pages on GPT-1: generative pre-training then discriminative fine-tuning, task-aware inputs, challenges. [details](#gpt-1-paper-generative-pretraining) | D15 |
| [Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf](handwritten_notes/Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf) | ✍️ Handwritten | 4 pages on Llama 3.1 pretraining: data filtering/dedup, scaling-law-driven architecture choices, pretraining recipe. [details](#llama-31-paper-pretraining) | D22 |
| [Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf](handwritten_notes/Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf) | ✍️ Handwritten | 1 page summary of the Qwen2.5 family: sizes, 18T tokens, context/generation lengths, licences. [details](#qwen25-blog-summary) | D22, D25 |
| [Mixture-of-Experts-Explained_saved-article_Hugging-Face_2023-12-11.pdf](saved_articles/Mixture-of-Experts-Explained_saved-article_Hugging-Face_2023-12-11.pdf) | 🌐 Saved web article | Hugging Face *Mixture of Experts Explained* (Dec 2023): sparse MoE, routing, Switch Transformer, load balancing, serving. [details](#mixture-of-experts-explained-article) | D22 |

_Plan day = day in the 30-day interview plan, see [`00_Interview_Prep`](../00_Interview_Prep/README.md)._

## Paper ↔ notes pairing

| Topic | Handwritten notes here | Primary source |
|---|---|---|
| Transformer | `Transformer-Encoder-Decoder-Architecture…` | [Attention Is All You Need](../07_Research_Papers/01_Language_Model_Foundations/02_Attention-Is-All-You-Need_Vaswani-et-al_2017_arXiv-1706.03762.pdf) |
| BPE tokenisation | `GPT-2-Tokenizer-BPE-Karpathy…` | [BPE subword units](../07_Research_Papers/01_Language_Model_Foundations/01_BPE-Subword-Units_Sennrich-Haddow-Birch_2015_arXiv-1508.07909.pdf) |
| GPT-1 | `GPT-1-Paper-Generative-Pretraining…` | [GPT-1 (highlighted)](../07_Research_Papers/01_Language_Model_Foundations/03_GPT-1_Improving-Language-Understanding-by-Generative-Pre-Training_OpenAI-2018_highlighted-by-Hrithik.pdf) |
| Llama 3.1 | `Llama-3.1-Paper-Pretraining…` | [Llama 3.1 (highlighted)](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/Llama-3.1_The-Llama-3-Herd-of-Models_Meta-2024_highlighted-by-Hrithik.pdf) |
| Qwen2.5 | `Qwen2.5-blog-summary…` | [Qwen2.5-Coder report](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/Qwen2.5-Coder-Technical-Report_Alibaba-2024.pdf) |
| MoE | saved article | [DeepSeek-V2](../07_Research_Papers/02_LLM_Families_and_Technical_Reports/DeepSeek-V2_Economical-MoE-Language-Model_DeepSeek-AI_2024_arXiv-2405.04434.pdf) |

Efficiency topics that belong with LLMs (FlashAttention, KV cache, quantisation, parallelism) are in [`04_Training_and_Inference_at_Scale`](../04_Training_and_Inference_at_Scale/README.md).

## In-depth notes on each file

Each entry below was written after opening and reading the file page by page. Handwritten files have no text layer, so these descriptions are the searchable version of them.

### Transformer Encoder Decoder Architecture

File: [Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf](handwritten_notes/Transformer-Encoder-Decoder-Architecture_handwritten-notes_2024-08-23.pdf) · renamed from `Main/20_transformer decoder architecture notes [Hrithik].pdf`

**Type and legibility:** Fully handwritten, mostly one writer in blue pen with large neat diagrams. Mostly easy to read. Pages 1 and 15 are cropped (page 15 is two lines of text on a strip). Small subscripts and the layer-norm symbols are hard to read.

**Source:** No URL, video title or author is written anywhere on the 15 pages. The README (per the owner) says CampusX playlist. That cannot be verified from the pages. The worked example (English "we are friends" to Hindi) is consistent with a Hindi-medium lecture, but that is only a guess.

**Contents, page by page**
- **p1:** Title "Transformer Decoder Architecture", dated. Left: a full decoder-stack diagram, bottom to top. It shows Output Embedding, plus Positional Encoding (a circled plus), then Masked Multi-head attention, Add & Norm, then Multi-head attention with K, V arrows labelled "from encoder" and Q arrow coming from below, then Add & Norm, Feed Forward, Add & Norm, then outside the box Linear, Softmax and "Output probabilities". Right side: a box labelled "Encoder" and "Decoder" captioned "Transformer", with a heading about self-attention and cross-attention (the last word is hard to read, probably "processing"). Definitions: "Encoder: encodes input. Decoder: decodes the encoded input". A stack of six Encoders next to six Decoders, labelled 1 to 6. "Encoder and Decoder are made up of 6 blocks each". Each encoder is "made up of these 2 blocks": Feed Forward NN and Self Attention.
- **p2:** "Each encoder block has same blocks inside them but parameters change." Encoder block drawn as Multi-Head Attention, then Add & Norm, then Feed Forward, then Add & Norm, then output, repeated N times with N=6. "The output from this Encoder will be given to decoder." The Decoder block is drawn as three boxes: Masked Self Attention, Cross Attention, Feed Forward NN.
- **p3:** Detailed decoder block (Masked Multi-Head Att, Add & Norm, Multi-Head Attention with arrows coming in from the encoder, Add & Norm, Feed Forward, Add & Norm) repeated xN, with "there are 6 decoder blocks in the overall decoder". Q: "what happens in a single decoder?" A: all decoder blocks are the same, so understanding one is enough. Three steps are named: Input block, Decoder block, Output block. Worked example, machine translation English to Hindi: English "we are friends", Hindi "Hum dost Hai".
- **p4:** The English sentence goes into the Encoder, which generates contextual embeddings for the decoder. **Input block** has 4 operations: (1) Shifting, (2) Tokenization, (3) Embedding, (4) Positional Embeddings. Its job is to take the output sentence (the Hindi sentence) and put it in the form the first decoder block needs. Right Shift: "Hum dost Hai" becomes "<Start> Hum dost Hai" (a start token is added before the sentence). Tokenization: break the sentence into tokens, with a note about "any gram, e.g. 1 gram token".
- **p5:** The tokens <Start>, Hum, dost, Hai go into an "Embeddings, 512 dim" box, which converts words to vectors. Four 512-dim vectors E1 to E4. Because the model does not know word position, positional encodings P1 to P4 (also 512-dim) are added element-wise, giving X1 to X4 (512-dim).
- **p6:** "Now we are done with input block. The final x1..x4 vectors are the inputs for decoder." **Decoder block** has 3 tasks: (1) Masked Multi-Head Attention, (2) Multi-head attention (cross-attention), (3) Feed Forward Network. Masked MHA: masking is implemented for every input vector so that a contextual vector is generated. Outputs Z1 to Z4 are drawn, with a plus sign and empty boxes below them (the residual addition).
- **p7:** Which inputs each Z may see: Z1 only uses <Start> (Z1 ≈ x1). Z2 uses <Start>, Hum (≈ x1, x2). Z3 uses <Start>, Hum, dost (≈ x1, x2, x3). Z4 uses all four words (≈ x1 to x4). Result is Z1 to Z4, "the output of masked multi head attention". (Small slip: the third item is labelled "To generate z2" but means z3.)
- **p8:** **Add & Norm.** Add = (outputs of masked MHA Z1 to Z4) + (original decoder inputs x1 to x4). Then Layer Normalization on each vector. "For each vector they will calculate μ, σ (these glyphs are hard to read) and with that normalise it. This is done to make the training process stable." Then the start of cross-attention, with the word "cross attention" highlighted in yellow. A box shows Add & Norm over Multi-head (cross) attention, with an arrow "from Encoder" and inputs Z1Norm to Z4Norm "from part 1 of decoder".
- **p9:** **Cross-attention** takes two sequences: sequence 1 is English from the encoder, sequence 2 is Hindi from the previous step of the decoder. Reason: three vectors are needed (Key, Value, Query). Key and Value come from the Encoder; the Query comes from the Decoder (from layer norm, Z1Norm to Z4Norm). A diagram shows K,V arrows entering a "Cross attention / Multi head attention" box and outputs ZC1 to ZC4. "These are the outputs from cross attention, where the contextual vector information is attached with them."
- **p10:** One contextual embedding per token. Add & Norm again: ZC_i + the previous step's Z_iNorm gives ZC_i', then Layer Normalization gives ZC1Norm to ZC4Norm. "Done with 2nd block of decoder".
- **p11:** **Feed Forward block (3rd part)**, with Add & Norm. Input is a 4x512 matrix (ZC1Norm to ZC4Norm). Network drawn as "same architecture as encoder: 2 layers, 2048 neurons first": W1 is 512x2048 with 2048 ReLU neurons and bias B1 (2048). W2 is 2048x512 with 512 neurons using linear activation and bias B2 (512). Output is 4x512.
- **p12:** Dimension checks written out. Layer 1 is ReLU(W1·z + b1): [4x512][512x2048] gives 4x2048. Layer 2 is [W2·ReLU(W1·z+b1)] + b2: [4x2048][2048x512] gives 4x512, labelled "Linear". Outputs y1 to y4 (512-dim) have the ZCNorm vectors added (the residual connection).
- **p13:** Layer Normalization of y_i' gives y1Norm to y4Norm (512-dim). "These 4 vectors are the output of decoder 1." They are sent to 5 more decoder layers with the same operations (only the parameters differ). The outputs of the 6th decoder layer are called yf1Norm to yf4Norm, the final output. Header of **Output block**.
- **p14:** Output block = Linear then Softmax, "made of 2 layers, linear and softmax; can be compared to feed forward NN output layer". Each final 1x512 vector, labelled by its token (<Start>, <Hum>, <dost>, <Hai>), is multiplied by a weight matrix of 512x10000 (vocab-size figure as written), then softmax "normalises the sum to 1". An example probability vector with five values summing to about 1 is drawn, with one of them about 0.5. The text starts the explanation: for the <Start> position, which word has the highest probability from the network.
- **p15:** Two-line conclusion: the word with the highest probability is the Hindi translation of that English word.

Numbers collected: N = 6 layers, d_model = 512, FFN inner size 2048, vocabulary written as 10000 (a made-up size), sequence length 4. These match the original Transformer paper (except the vocabulary).

**Interview questions this helps answer**
1. Draw the Transformer decoder block and explain masked self-attention vs cross-attention. Which tensors supply Q, K, V in each?
2. Why do we shift the target right and prepend a <Start> token? How is the causal mask enforced?
3. Why add positional encodings, and what happens to the shapes (n x 512) through attention, FFN (512 to 2048 to 512) and the final linear to vocab?
4. What does Add & Norm do (residual plus LayerNorm), and why LayerNorm instead of BatchNorm for sequences?
5. How does the encoder-decoder differ from a decoder-only model such as GPT?
6. Walk through the dimensions of the position-wise feed-forward network and count its parameters.

**(f) 30-day plan:** Day 13 (attention / Transformer). Secondary link to Day 12 (encoder-decoder / seq2seq) and Day 15 (GPT) as the decoder-only contrast.

**(g) Issues / gaps**
- Source is not written on the pages (only the README says CampusX).
- The notes describe only the training-time (teacher-forced, parallel) decoder. Autoregressive inference is not covered. At the end, the 4-token output example is explained as if each position's argmax is the translation of an English word. This is a simplification, since a position predicts the next target token, not a word-by-word alignment. The explanation of the masking is simplified as "z2 ≈ x1, x2" and does not show the Q K^T scores, softmax or causal mask matrix, or the per-head projections W_Q, W_K, W_V.
- "Hum dost Hai" is the owner's transliteration (standard Hindi would be "hum dost hain"). Harmless.
- Several sub-labels are hard to read (layer-norm symbols, small subscripts).
- Personal info: none on the pages. The filename contains the owner's first name in brackets.

---

---

### GPT 2 Tokenizer BPE Karpathy

File: [GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf](handwritten_notes/GPT-2-Tokenizer-BPE-Karpathy_handwritten-notes_2024-11-10.pdf) · renamed from `Main/3_GPT 2 Tokenizer Andrej 11 Nov 2024.pdf`

**Type and legibility:** Handwritten, blue ink, red/pink "TODO" marks, yellow highlighter. Page 2 has a pasted printed screenshot (the Wikipedia-style BPE worked example) captioned "Picture (upload)". Mostly legible.

**Source:** Written on page 1 as "Video Link:" with printed URL `https://youtu.be/zduSFxRajkE?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ`, titled "Tokenizer - Andrej Karpathy". Also on the pages: `https://tiktokenizer.vercel.app` (p1 says "Tik tokenizer .vercel.app, live tokenizers count" and p5 repeats the URL) and `https://github.com/hrithiksagar/minbpe-exercise-tokenization` (owner's own exercise repo, p5).

**Contents**
- **p1:** Tokenizing: converting every possible character into a token (integer) via an embedding table. Example: if there are 65 possible tokens, the embedding table has 65 rows; rows are trainable parameters (learned by backpropagation) and these vectors are fed into the Transformer. Tokenization is the process of translating strings or text into sequences of tokens and vice versa. Pointer to tiktokenizer live demo. "Encodings are better than Unicodes" (encodings don't change much; Unicode versions change). UTF-8 / UTF-16 / UTF-32: UTF-8 is the most common, variable length, backward compatible with ASCII; UTF-32 is fixed length with many zeros and not desirable.
- **p2:** Byte Pair Encoding algorithm: allows compressing the byte sequence of UTF-8 encodings. The raw byte encoding could be used directly in the Transformer but the sequence would be very long, so attention cost would be large, hence "tokenization free [good]" (owner's mark). Algorithm: (1) find the pair of tokens that occurs most frequently, (2) replace that pair with a single new token, (3) repeat 1 and 2 until the least pairs are found. Pasted worked example: `aaabdaaabac`; "aa" is most frequent, replaced by Z (Z=aa) giving `ZabdZabac`; then "ab" replaced by Y giving `ZYdZYac`; then "ZY" replaced by X giving `XdXac` (X=ZY, Y=ab, Z=aa); decompress by performing replacements in reverse order.
- **p3:** Tokenizer is a completely separate object from the LLM itself. Diagram: stack of LLM, token seq, TOKENIZER (arrows both ways), Raw text (Unicode code point seq). Points: (1) separate independent module from the LLM, with its own training dataset of text on which BPE is applied; (2) translates back and forth between raw text and sequence of tokens; language model is trained later as step 2. Decoding: vocab is a mapping/dictionary in Python from id to bytes object of that token (0 to 255 for raw bytes); tokens at this stage are raw bytes, which need to be decoded using UTF-8 (text to alphabet).
- **p4:** Encoding: (1) get raw bytes of the tokens after merging, (2) get the pair with min merge index (the page says "min merges"). "(CODE the tutorial) TODO". BPE is a practical middle ground between character-level and word-level LMs, interpolating between word-level inputs for frequent symbol sequences and character-level inputs for infrequent sequences (two phrases highlighted). BPE operates on Unicode points, not byte sequences (as written; byte-level BPE in GPT-2 differs, see issues). Tokenizer can both encode and decode. GPT-2: enforces a few rules so that some parts of the vocabulary will not get merged, written in the Encoder class under `self.pat = Regex code`. Regex: an extension of `re`; takes the pattern and tries to match with the string (left to right), gets all occurrences and puts them in a list. "Tokenization in GPT works differently for upper case and lower case."
- **p5:** tiktoken: OpenAI's official tokenization library. Changed the regex in GPT-4 compared to GPT-2 ("equivalent, executes faster"). Vocab size 50K (GPT-2) to 100K (GPT-4). Special token `<|endoftext|>`; special tokens are fully a single token (also `<|im_start|>`, `<|im_end|>`). `cl100k_base` = OpenAI encoding. "Transformer model surgery is required when special tokens are added to the model" (increase vocab size, i.e. resize embedding and output layers). TODO exercise: minBPE exercise in Karpathy's GitHub (BPE algorithm, "Karpathy/minbpe", training a tokenizer), with the owner's repo link. SentencePiece: can train and inference BPE tokenisation (used in Llama, Mistral); runs BPE on Unicode points directly; encodes with UTF-8 and then encodes the raw bytes instead (as written; this is the "byte fallback" description).
- **p6:** Q: why can't vocab size be infinite? A: (1) token embedding table grows, the final linear layer grows, a lot of computation; (2) more parameters means each is trained less, and the model won't have time to "think" per some number of characters in text. "SolidGoldMagikarp": observed that there are a few chunks of tokens that are very weird; output when asked about those tokens leads to weird output such as hallucinations (trigger words). Origin: a Reddit user who used to post a lot; undefined, never-seen data; appeared in the forward pass but never trained in the backward pass (as written).

**Interview questions this helps answer**
1. Explain BPE step by step with an example; how do you train it and how do you encode and decode?
2. Why byte-level BPE (GPT-2), and what is the role of the regex pre-tokenisation pattern? What changed in GPT-4's cl100k_base?
3. What are special tokens and what must be changed in the model when you add them?
4. Why can't the vocabulary be arbitrarily large? What are the cost trade-offs (embedding and softmax size, sequence length)?
5. What are "glitch tokens" such as SolidGoldMagikarp and why do they occur?
6. SentencePiece vs tiktoken: differences (code points vs bytes, training support); why does tokenisation matter for multilingual (Indic) models?

**(f) 30-day plan:** Day 15 (GPT/BERT/tokenisers, BPE).

**(g) Issues**
- Date mismatch (10 Nov on page vs 11 Nov in filename).
- p4 says BPE "operates on Unicode points, not byte sequences" and p5 says SentencePiece "runs BPE on Unicode points directly". These come from the video; GPT-2's tokenizer is byte-level BPE, so p4 is describing the original BPE/SentencePiece contrast and could confuse a reader. Worth double-checking against the video.
- p4 "min merges" vs "min merge index" and "decoding/encoding" steps are terse. Two TODOs are open (code the tutorial, minbpe exercise).
- p2 Wikipedia-style example is a pasted screenshot (its text is not the owner's).
- Personal info: the owner's GitHub handle appears in the minbpe repo URL on p5 (the owner's own public handle; mention only if README links it).

---

---

### GPT 1 Paper Generative Pretraining

File: [GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf](handwritten_notes/GPT-1-Paper-Generative-Pretraining_handwritten-notes_2024-11-11.pdf) · renamed from `Main/5_GPT 1 paper notes hs 11 Nov 2024.pdf`

**Type and legibility:** Handwritten, black/blue ink on plain paper, no ruled lines. Legible, casual script.

**Source:** Title "GPT 1 (Paper)". No URL or full citation written. The content is the OpenAI GPT-1 paper "Improving Language Understanding by Generative Pre-Training" (identification from content; not written on the page).

**Contents**
- **p1:** "Abstract: generative pre-training, then discriminative fine-tuning." While fine-tuning, use task-aware input transformations to achieve transfer while aiming at minimal changes in the model architecture. The model makes use of unlabelled data; evidence = trained word embeddings. **Challenges:** (1) unclear which optimization objectives are most effective, (2) no consensus on the way to transfer these learned representations to the target task. "GPT 1: semi-supervised approach for language understanding tasks using a combination of unsupervised pre-training and supervised fine-tuning."
- **p2:** Training is in 2 stages: (1) a language-modelling objective on unlabelled data to learn the initial parameters of the NN model, (2) adapt those parameters to the target task using the corresponding supervised objective (fine-tuning) on labelled data. **Transformers (why):** perform strongly on machine translation, document generation, syntactic parsing; capture longer-range linguistic structure; provide a structured memory for handling long-term dependencies in text; robust transfer performance across tasks; processes structured text as a single contiguous sequence of tokens. **Unsupervised pre-training:** goal is to find a good initialization point instead of modifying the supervised learning objective. No equations (the LM log-likelihood, 12-layer decoder, hyperparameters are not noted).

**Interview questions this helps answer**
1. What is GPT-1's two-stage recipe (unsupervised LM pre-training, supervised fine-tuning) and why does it help?
2. Why a Transformer decoder rather than an LSTM for pre-training (long-range dependencies)?
3. How does GPT-1 handle different downstream tasks (task-aware input transformations, minimal architecture change)?
4. How does this contrast with ELMo/word embeddings and with BERT (bidirectional) and GPT-2/3 (zero/few-shot)?
5. What is semi-supervised learning in this context?

**(f) 30-day plan:** Day 15 (GPT/BERT/tokenisers).

**(g) Issues:** Very brief. No LM objective, architecture details (12 layers, 768 dims, BPE 40k) or input transformations (entailment, similarity, multiple choice) are written, although the abstract mentions them. Possible mis-scan: none. No personal info beyond initials in the filename.

---

---

### Llama 3.1 Paper Pretraining

File: [Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf](handwritten_notes/Llama-3.1-Paper-Pretraining_handwritten-notes_2024-11-11.pdf) · renamed from `Main/4_llama 3.1 paper notes  11 Nov 2024.pdf`

**Type and legibility:** Handwritten, blue ink with a couple of red annotation boxes. Readable. Page 3 and page 4 are the same notebook page scanned twice (page 3 is a cropped version, page 4 is the full page with spiral binding and is slightly brighter). Page 2 is half-empty.

**Source:** Written only as "Llama 3.1 Paper" (title on p1) and "Llama 3.1 paper (continuation)" on p3/p4. There is a page reference "Pg 12" in a red box on p3/p4. No URL. The paper is Meta's "The Llama 3 Herd of Models" (July 2024); this identification is from the title and content, not stated on the page.

**Contents**
- **p1:** "Pretraining" has four ingredients: (1) filtering of large-scale training corpus, (2) development of model architecture and scaling laws for model size, (3) efficient large-scale pretraining technique development, (4) pretraining recipe development. **Dataset:** data up to end of 2023. Removed domains that have personal info of people, and adult/unsafe content. Used HTML for high-quality diverse text: built a custom parser that extracts HTML content, boilerplate removal, content recall; used an HTML-to-text extractor like "jina.ai" (the owner's example). Found: markdown is harmful to model performance that is trained on web data, compared to plain text. Several rounds of deduplication.
- **p2:** Heuristic filtering: to remove low quality documents. Multilingual data: followed a similar pipeline; added a filter to remove personal data; language identification using fastText (underlined); document and line-level deduplication; applied language-level heuristics and model-based filtering to remove low-quality documents. **Data mix:** knowledge classification: categorise types of info and down-sample data categories that are over-represented. "Scaling laws:" is a heading with nothing under it (left blank).
- **p3 / p4 (duplicates):** To reduce memory cost: deallocate the tensors that will not be used for further computation, including input and output tensors in each pipeline stage. Boxed question in red: "How to figure out which tensors are not being used?" (open question). Developed a memory consumption estimator and performance projection tool to explore parallelism configs and overall training performance and identify memory gaps (red "Pg 12"). **Training:** (1) initial pre-training with Adam, learning rate α = 8x10^-5 (written as "8x10^-5"), (2) long-context pretraining, 800B tokens, 128K context, (3) annealing. Nothing beyond this is written.

**Interview questions this helps answer**
1. Describe the Llama 3 pretraining data pipeline (extraction, boilerplate removal, dedup, heuristic and model-based quality filters, fastText language ID, data mix).
2. Why might markdown in training data hurt a model trained mostly on web data?
3. What are the training stages of Llama 3.1 (initial pre-training, long-context extension to 128K, annealing) and why staged?
4. How do you reduce activation/tensor memory in pipeline-parallel training (deallocating unused tensors)?
5. What is a data mix, and how do you balance over-represented knowledge categories?
6. What are scaling laws used for in picking model size and tokens?

**(f) 30-day plan:** Day 22 (LLM pretraining, Llama 3.1).

**(g) Issues**
- Incomplete: "Scaling laws" section is empty; initial pretraining details (batch size, schedule, 405B/15T tokens) and architecture, post-training are not covered. Pages 3 and 4 are duplicate scans (one can be dropped). The p3/p4 memory bullet is from the paper's training-infrastructure part (pipeline parallelism) and the notes jump there without a heading.
- The α = 8x10^-5 reading is from the handwriting ("8" and the exponent are fairly clear); it matches the 8e-5 peak learning rate in the paper as I recall, but this was not checked against the paper here.
- No personal info on the pages.

---

---

### Qwen2.5 blog summary

File: [Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf](handwritten_notes/Qwen2.5-blog-summary_handwritten-notes_2024-10-11.pdf) · renamed from `Main/15_QWEN2.5 Blog 11 Oct 2024.pdf`

**Type and legibility:** Handwritten, maroon/brown ink, one blue-ish URL annotation. Legible; a few numbers need care.

**Source:** URL written in the top right: `https://qwen2.org/qwen2-5/` (as written; note "qwen2.org" is a third-party blog domain, not Alibaba's official `qwenlm.github.io`; flag).

**Contents** (title "QWEN 2.5")
- Developed by Alibaba; type: decoder-only.
- Parameter range [0.5B, 72B], "7 in this range" (7 sizes). 3B marked "for mobile applications".
- Open source: all versions listed as open source (3B, 14B, 32B called out); a tree compares Qwen2 sizes [0.5, 1.5, 3, 7, 14, 32, 72] billion with Q2.5 (arrows pointing from Qwen2 to Qwen2.5 variants).
- Comparisons: "Qwen2.5 32B > Qwen2 72B" and "Qwen2.5 14B > Qwen2 57B-A14B" (the latter is an MoE model).
- Pretraining dataset: Qwen2.5 = 18 trillion tokens; Qwen2 = 7 trillion tokens.
- Context length: 32K for 0.5B, 1.5B, 3B; 128K for 7B, 14B, 32B, 72B.
- License: Apache 2.0 for [0.5, 1.5, 7, 14, 32]; "Qwen Research" license for [3B]; "Qwen" license for [72B].
- Generation length: 8k for all models.
- "Performance of Qwen2.5 72B is on par with Llama 3 405B" (the "3" is written small as Llama (3) 405B; likely Llama 3.1 405B, guess).

**Interview questions this helps answer**
1. What is the Qwen2.5 family (sizes, decoder-only, context and generation lengths)?
2. How much pretraining data did Qwen2.5 use vs Qwen2 (18T vs 7T) and why does it matter (data scaling vs parameters)?
3. How can a 32B dense model beat a 72B predecessor (data quality/quantity, post-training)?
4. Which Qwen models are Apache 2.0 vs restrictive licenses (practical deployment question)?
5. How do small (0.5-3B) vs large (7-72B) variants differ in context length?

**Plan-day mapping:** Day 22 (LLM pretraining: data scale, context length) and Day 25 (Qwen family, as the LLM backbone of Qwen-VL).

**Issues and flags:** Figures are as copied from a third-party blog and should be verified against the official Qwen2.5 release post (license assignments of 3B/72B in particular). Source is a secondary site. No personal info.

---

---

### Mixture of Experts Explained (article)

File: [Mixture-of-Experts-Explained_saved-article_Hugging-Face_2023-12-11.pdf](saved_articles/Mixture-of-Experts-Explained_saved-article_Hugging-Face_2023-12-11.pdf) · renamed from `Main/23_Mixture of Experts Explained.pdf`

**Type:** web article printed to PDF (20 pages, saved 5 Nov 2024), by Omar Sanseviero, Lewis Tunstall, Philipp Schmid, Pedro Cuenca et al., published 11 Dec 2023 on the Hugging Face blog, written when Mixtral 8x7B came out.

**What is inside:** what a Mixture of Experts is (sparse expert FFN layers plus a learned router), a short history, what sparsity means, **load balancing of tokens** (auxiliary loss), MoEs inside Transformers, **Switch Transformers** (top-1 routing, expert capacity), stabilising training with **router z-loss**, what experts actually specialise in, how scaling the number of experts affects pretraining, fine-tuning difficulties, when to choose sparse vs dense, **"making MoEs go brrr"** (expert parallelism, capacity factor and communication cost, serving techniques, efficient training), open-source MoEs and research directions. The TL;DR: MoEs pretrain faster than dense models and infer faster than a dense model with the same parameter count, but need high VRAM because every expert is loaded.

**Interview use:** explain top-k routing, why load-balancing losses exist, the memory/compute trade-off of MoE, and how expert parallelism differs from tensor parallelism. Pair with the DeepSeek-V2 paper (DeepSeekMoE, MLA) and the expert-parallelism page of the Ultra-Scale notes.

---
