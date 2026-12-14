# 06 · Vision-Language and Document AI (own notes)

**Hrithik's own notes on document understanding, grounding and VLMs**: the area of his research work (document VLMs, grounded reasoning, synthetic data for documents).
These are the personal layer on top of the papers in [`07_Research_Papers`](../07_Research_Papers/README.md): handwritten notes, an annotated scan and a slide deck.
They map to plan days D25 (VLMs: Qwen-VL, InternVL, Molmo, DeepSeek-VL/OCR) and D26-D27 (the project story for the second interview round).

Reading order: Qwen2-VL notes → DocLLM slides → DOGE notes → MinerU → RoadSocial.

## What is in this folder

| File | Type | What it is | Plan day |
|---|---|---|---|
| [Qwen2-VL_handwritten-notes_2024-10-11.pdf](handwritten_notes/Qwen2-VL_handwritten-notes_2024-10-11.pdf) | ✍️ Handwritten | 2 pages on Qwen2-VL: capabilities and limits, ViT (~600M) + Qwen2, naive dynamic resolution, M-RoPE. [details](#qwen2-vl) | D25 |
| [DOGE-paper_handwritten-notes_2025-02-07.pdf](handwritten_notes/DOGE-paper_handwritten-notes_2025-02-07.pdf) | ✍️ Handwritten | 2 pages on DOGE (document grounding and referring): 1.4M parsing data, 700K instruction data, re-render + pixel-subtraction trick, chart recipe, MinerU vs PyMuPDF. [details](#doge-paper) | D25–D27 |
| [MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf](handwritten_notes/MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf) | ✍️ Annotated scan | The printed MinerU paper (arXiv 2409.18839) scanned with Hrithik's highlights, plus inserted handwritten pages: MinerU steps, synthetic-XML idea, a 'Govt-MinerU for circulars / RAG' idea. [details](#mineru-paper) | D25–D27 |
| [RoadSocial-paper_handwritten-notes_2025-03-30.pdf](handwritten_notes/RoadSocial-paper_handwritten-notes_2025-03-30.pdf) | ✍️ Handwritten | 4 pages on RoadSocial (VideoQA dataset): QA-type taxonomy, prompt/template pipeline and Hrithik's critical questions on ground truth and metrics. [details](#roadsocial-paper) | D25 |
| [DocLLM_literature-review-slides_by-Hrithik-Sagar.pdf](slides/DocLLM_literature-review-slides_by-Hrithik-Sagar.pdf) | 🧑‍🏫 Slides (Hrithik) | 14 Google Slides Hrithik made reviewing DocLLM: layout-aware LLM without an image encoder, disentangled spatial attention. [details](#docllm) | D25–D27 |

_Plan day = day in the 30-day interview plan, see [`00_Interview_Prep`](../00_Interview_Prep/README.md)._

## Primary papers for each note

| Note | Paper (typed copy in the repo) |
|---|---|
| Qwen2-VL notes | [Qwen2-VL, highlighted](../07_Research_Papers/06_Vision_Language_and_Grounding/Qwen2-VL_Alibaba_2024_arXiv-2409.12191_highlighted-by-Hrithik.pdf) |
| DOGE notes | [DOGE, highlighted](../07_Research_Papers/06_Vision_Language_and_Grounding/DOGE_Versatile-Visual-Document-Grounding-and-Referring_Tencent-ARC_2024_arXiv-2411.17125_highlighted-by-Hrithik.pdf) |
| DocLLM slides | [DocLLM, highlighted](../07_Research_Papers/05_Document_AI_and_OCR/DocLLM_Layout-Aware-Generative-LM_JPMorgan_2023_arXiv-2401.00908_highlighted-by-Hrithik.pdf) |
| RoadSocial notes | [RoadSocial, highlighted](../07_Research_Papers/09_Datasets_Benchmarks_and_Other_NLP/RoadSocial_VideoQA-Dataset-for-Road-Event-Understanding_IIIT-Hyderabad_2025_arXiv-2503.21459_highlighted-by-Hrithik.pdf) |
| MinerU | the scan itself is the only copy of the paper |

The date in the old DOGE filename said 2026; the scan's metadata and the git history both say **7 Feb 2025**, so the new name uses 2025.

## In-depth notes on each file

Each entry below was written after opening and reading the file page by page. Handwritten files have no text layer, so these descriptions are the searchable version of them.

### Qwen2 VL

File: [Qwen2-VL_handwritten-notes_2024-10-11.pdf](handwritten_notes/Qwen2-VL_handwritten-notes_2024-10-11.pdf) · renamed from `Main/14_QWEN2 VL 11 Oct 2024.pdf`

**Type and legibility:** Handwritten, purple/maroon ink on plain paper. Neat and legible; a few words slightly ambiguous.

**Source:** No URL. Page 1 says "[Paper submitted on 18 Sept 24]", i.e. the Qwen2-VL paper (and presumably the accompanying Qwen blog, guess; no link written).

**Contents**
- Page 1 "QWEN2 VL" (headline bullets, arrows):
  - SOTA image understanding across various resolutions and aspect ratios.
  - Extended video comprehension: videos over 20 min long, high-quality video-based QA, content creation, dialogue.
  - Can integrate with mobiles (devices) (reading "mobiles", likely phones/robots context).
  - Apache license for 2B and 7B; API for 72B.
  - Image understanding capabilities listed: advanced object recognition, handwritten text recognition, multiple languages, mathematical problem understanding and solving, chart understanding, highly distorted document/image understanding.
  - Limitations: knowledge cutoff "till June 2023"; cannot extract audio from video; complex instructions and scenarios; counting; character recognition; 3D spatial awareness.
- Page 2 "Model Architecture":
  - Vision Transformer (ViT, ~600M parameters, handles image + video) + Qwen2 language model.
  - Innovation 1: "Naive Dynamic Resolution" support: arbitrary image resolution, dynamically mapped into a varying number of visual tokens.
  - Innovation 2: "Multimodal Rotary Position Embeddings (M-RoPE)": decomposes the original rotary embedding into 3 components; diagram shows a line labelled 1D at the ends and 2D in the middle (the third 3D/temporal component is shown as "1D ... 2D ... 3D" on the bracket, hard to tell exactly; guess: temporal/height/width). Note says it "helps simultaneously capture the 3 positional information to understand complex multimodal data".
- Diagram: a brace under "ViT + Qwen2 LM" showing 600M parameters; a number-line style sketch for M-RoPE dimensions.

**Interview questions this helps answer**
1. What is the architecture of Qwen2-VL (ViT encoder + LLM decoder) and how many parameters is the vision tower?
2. What is "naive dynamic resolution" and why is it better than resizing every image to a fixed size?
3. What is M-RoPE and why decompose rotary embeddings into temporal/height/width parts?
4. How does a VLM handle video (frames as visual tokens, long-context video QA)?
5. What are known failure modes of current VLMs (counting, 3D spatial reasoning, audio)?

**Plan-day mapping:** Day 25 (VLMs, Qwen-VL). Secondary link to Day 13 (positional embeddings/RoPE).

**Issues and flags:** The three M-RoPE axes are not named explicitly on the page (only "1D, 2D, 3D"); the 600M figure is per the note. No personal info.

---

---

### DOGE paper

File: [DOGE-paper_handwritten-notes_2025-02-07.pdf](handwritten_notes/DOGE-paper_handwritten-notes_2025-02-07.pdf) · renamed from `Research_Papers/DOGE paper 7 Feb 2026.pdf`

- **Date, and a conflict to resolve:** The existing filename says "7 Feb 2026", but the PDF's own metadata says created 7 Feb 2025 20:38 IST by "Adobe Scan for iOS 25.01.21" (an app build from Jan 2025; it could not have been used to scan in Feb 2026 unless badly out of date), and git shows the file was first committed on 2025-02-07 (the day before "DOGE Paper.pdf" annotated copy was committed on 2025-02-06). So "2026" is almost certainly a typo; use **2025-02-07**.
- **Type:** handwritten notes (blue ink, notebook paper, scanned with Adobe Scan, 2 pages, ~525x842 pt, ~340 KB). Page 2 is mostly empty (spiral-binding shadow at left).
- **Source paper:** "DOGE: Towards Versatile Visual Document Grounding and Referring", Yinan Zhou, Yuxin Chen, Haokun Lin, Shuyu Yang, Li Zhu, Zhongang Qi, Chen Ma, Ying Shan (Xi'an Jiaotong Univ., Tencent ARC Lab, CityU HK, CAS Institute of Automation). arXiv:2411.17125v1 [cs.CV], 26 Nov 2024. The notes match the paper's text (I checked the typed copy).
- **Page by page**
  - **p1** Title "DOGE Paper".
    - *Issues* (the problems the paper targets): (1) suboptimal annotation quality, (2) lack of diversity in task format.
    - *Features*: (1) **1.4M document parsing data**: text-box annotation at word, phrase, line, paragraph level; arrow down to the three document types "Chart, Poster, PDF". (2) **700K instruction-tuning dataset**: "text in, location out" (grounding) and "location in, text out" (referring). Both numbers agree with the paper (1.4M multi-granular parsing, 700K instruction data).
    - *DOGE-Engine*, per document type:
      - (1) **Poster** -> Crello dataset. **Re-rendering** strategy, repeated for every text box: (1) render with the meta-annotation, (2) modify colour and opacity of one text box and re-render, (3) **pixel-wise subtraction** of the two renders to get the exact text-box image/bbox; then normalise the boxes. (Matches Sec. 3.1.1: the Crello bboxes are degraded, so they re-render to get precise ones.)
      - (2) **Chart** -> ChartQA (bar, line("chain"? read as line), pie, etc.) plus JSON/CSV. Use **matplotlib** to recreate the chart image; add **random padding**; **remove text for 1/3 of the data**; **randomly mask half of the text in 2/3** (his "2/3" is a slight mis-paraphrase: the paper says remove all text from one third, randomly mask half of the text in another third); then apply the re-rendering strategy.
    - A small vertical bracket labelled "Repeat for every text box" groups the three re-rendering steps.
  - **p2** (3) **PDF document**: dataset written as "CCMAIN 2021 31 PDF UNTRUNCATED" (= CC-MAIN-2021-31-PDF-UNTRUNCATED); "moderately sized file -> ? (Size?)": he flags a question about what "moderately sized" means (paper does not quantify it in the main text, to my reading). Parsing tools: **PyMuPDF + MinerU**. "MinerU -> problems -> missing tables, footnotes, other elements." "PyMuPDF -> issue -> doesn't provide reading order." This is the motivation for the paper's *Merge Strategy* (ordered MinerU annotations + unordered but more complete PyMuPDF annotations), though he did not write the merge strategy down.
- **Interview questions it helps with**
  1. How would you build grounding/referring data for documents without manual box annotation? (re-render + pixel subtraction trick)
  2. Why remove or mask text in charts? (prevent over-reliance on text, force reading of bars/lines)
  3. What are the failure modes of MinerU vs PyMuPDF and how can you combine them? (completeness vs reading order)
  4. Define grounding vs referring; text-in-location-out vs location-in-text-out.
  5. How do you normalise bounding boxes across resolutions? (normalised coordinates; paper discretises coords as tokens)
  6. What are the data-quality issues in synthetic instruction data and how do you filter? (not in notes; the paper filters defective samples, extend from the typed copy)
- **Flags:** page 2 "(Size?)" is an open question, not an answer; nothing personal; handwriting is mostly legible. "chain" is probably "line" (guess).

---

---

### MinerU paper

File: [MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf](handwritten_notes/MinerU-paper_annotated-printed-scan-with-handwritten-notes.pdf) · renamed from `Research_Papers/MinerU_Scanned.pdf`

- **Type:** annotated printed paper, scanned (11 pages, no text layer, 5.4 MB); blue ink underlines, circles, brackets and margin comments; a few yellow/orange highlighter strokes (p1, p6); one page (p3) is a **full handwritten page** inserted into the scan; page 4 has the heaviest marginalia. No embedded PDF annotations (it is a flat image scan).
- **Source paper:** "MinerU: An Open-Source Solution for Precise Document Content Extraction", Bin Wang, Chao Xu, Xiaomeng Zhao, Linke Ouyang, ... Conghui He (Shanghai AI Laboratory). arXiv:2409.18839v1 [cs.CV], 27 Sep 2024. 10 pages in the printed paper (+1 handwritten page inserted as p3, so the scan's page numbers are offset by one after p2).
- **Page by page (scan page numbers)**
  - **p1** (paper p1: abstract + intro). Blue underlines across abstract; yellow highlight on "PDF-Extract-Kit" and "preprocessing and postprocessing rules"; a large circled marker ("(1)"-like, guess) around the abstract; margin: **"A good library overall"**. Intro lists the "four main technical approaches" and he circles/numbers them: (1) OCR-based text extraction, (2) library-based text parsing (PyMuPDF), next to which he writes **"really?"** (doubting that PyMuPDF is faster and more accurate, as the paper claims, given it fails on formulas/tables), (3) multi-module document parsing. At bottom he writes **"(4) End to End Document Parsing (MLLM)"**: the fourth approach is cut off onto the next page, so he pre-empts it.
  - **p2** (paper p2). Figure 1 (MinerU workflow: preprocessing -> content parsing -> post-processing -> format conversion; checks for language, width/height, page number, encryption, password, scanned?; layout/formula detection, formula recognition, table recognition, OCR; deal with overlapping bbox, crop image/table, delete header/footer, reading order; outputs middle JSON, Markdown, final JSON). Margin comments: **"a very very fair point"** (next to the paragraph saying open-source models do well on academic papers but poorly on textbooks, exam papers, newspapers etc.), and underlines/circled numbers on the End-to-End MLLM paragraph (Donut, Nougat, Kosmos-2.5, Vary, DocOwl, GOT) and on the advantages list (adaptability, content filtering, accurate segmentation, robust page element recognition). Handwritten summary at the bottom: **"MinerU -> low inference cost & high quality doc extraction tool, based on Multi-Module Doc Parsing strategy"** with brace **"using PDF-Extract-Kit"**.
  - **p3** (handwritten page, not from the paper). Ideas for improving quality, my reading: "One theoretical way for good quality may be to force VLMs like GPT-4o (or some reasoning-based model) to generate a large amount of XML files synthetically, and build on top of that. Then employ human annotators to figure out a way to do it on quick docs (guess; 'quiz docs'/'quick docs')." Circled "synthetically" and numbered circles linking the thoughts. The lower half is a clean summary **"MinerU Steps"**: (1) Document Preprocessing (PyMuPDF): filter non-PDF files, extract metadata, language, doc type, table, password...; (2) Doc Content Parsing (PDF-Extract-Kit): layout analysis, table recognition; (3) Doc Content Post-Processing: remove unwanted things, get positional and other info; (4) Format conversion (MD).
  - **p4** (paper p3: section 2 MinerU framework, 2.1 preprocessing, 2.2 content parsing). Heaviest annotation. Top of page: circled **"(8) Another thought could be to: extract all the content from the circulars (guess; 'iinulas') as in MinerU. Could name it as: Govt-MinerU. Could help in RAG. But instead of clinical formulas and all, we could have 'signed:', 'copied to:', 'sent to:' ... as if for digital(isation) ... quick ref(erence) ... could design (a) split like this"** (guess throughout). So he is brainstorming a MinerU-like pipeline for government circulars/orders (relevant to Indian govt docs), with fields like signatory/copied-to/sent-to instead of formulas. Left margin: "What metadata?" (guess) pointing at the preprocessing objectives; "Other han(d)le" (illegible, bottom-left); circled numerals on the language-identification, garbled-content, scanned-PDF-identification and page-metadata bullets; "Quick ref" and circle around "total page count, page dimensions". Also a margin note "but how much?" after "Page Metadata Extraction" (guess), underlines on PDF-Extract-Kit models (layout detection, formula detection, table recognition, formula recognition, OCR).
  - **p5** (paper p4: 2.2.1 layout analysis, Fig. 2 layout results across academic papers, financial report, textbooks EN/ZH, exam papers, slides). Circled marker next to the layout-analysis paragraph; **"how?"** with an arrow beside the "diverse data selection / clustering" bullet (how are samples picked from cluster centres?). Underlines on the 21K annotated layout points, fine-tuning on LayoutLMv3 and iterative data selection.
  - **p6** (paper p5: formula detection, formula recognition with UniMERNet, table recognition with TableMaster and StructEqTable, OCR with PaddleOCR). Orange highlighter on "TableMaster" and "StructEqTable". Small mark next to 2.2.4. Numbers visible in the printed text: 24,157 inline + 1,829 displayed formulas on 2,890 pages for formula detection.
  - **p7** (paper p6: OCR w/o vs with layout (Fig. 3), OCR with inline formulas masked (Fig. 4), 2.3 post-processing, overlapping bbox Fig. 5). Margin: **"Challenge: Overlapping BBoxes"**.
  - **p8** (paper p7: Fig. 6 region sorting; containment and partial-overlap handling; reading-order segmentation top-to-bottom, left-to-right). Margin: **"Very smooth BBoxes"** (guess). Underlines on the segmentation-by-reading-order algorithm sentence.
  - **p9** (paper p8: 2.4 format conversion, Table 1 intermediate JSON fields `pdf_info`, `_parse_type`, `_version_name`; Table 2 categories of documents: research report, textbook, academic paper, picture album, PowerPoint slides, exam paper, historical document, notes, book...). Essentially clean.
  - **p10** (paper p9: Section 3 evaluation; Table 3 layout detection: DocXchain, Surya, 360LayoutAnalysis-Paper/-Report vs LayoutLMv3-finetuned (Ours): 77.6 mAP / 93.3 AP50 / 95.5 AR50 on Academic Papers val, 67.9 mAP on Textbook val; Table 4 formula detection: Pix2Text-MFD 60.1/64.6 vs YOLOv8-finetuned 87.7/89.9 AP50/AR50). A small margin scribble "ok"/"ock" (guess) next to the Surya row.
  - **p11** (paper p10: Table 5 formula recognition: Pix2tex, Texify, Mathpix, UniMERNet CDM 0.636/0.755/0.951/0.968; 3.3 end-to-end results; conclusion and future work). Clean.
- **Interview questions it helps with**
  1. Describe a multi-stage document parsing pipeline (preprocess, layout, formula/table/OCR, post-process, export) and where each stage can fail.
  2. Library parsing (PyMuPDF) vs OCR vs multi-module vs end-to-end MLLM parsing: trade-offs and when to choose which. (His "really?" is a good seed for this.)
  3. How do you resolve overlapping boxes and recover reading order in multi-column pages?
  4. How were the layout/formula detectors trained (data selection by clustering, ~21K layout annotations, iterative sampling by validation score)?
  5. How would you adapt MinerU to a domain such as government circulars for RAG? (his "Govt-MinerU" idea)
  6. How would you use VLM-generated synthetic XML/HTML documents plus human annotation to train/evaluate a parser?
- **Flags:** a number of margin words are illegible (p4 bottom-left and right margin, p3 last line). The "circled numbers" appear to be cross-references between his own thoughts, not paper numbering. No personal information. The scan is slightly skewed with phone-camera shadows.

---

---

### RoadSocial paper

File: [RoadSocial-paper_handwritten-notes_2025-03-30.pdf](handwritten_notes/RoadSocial-paper_handwritten-notes_2025-03-30.pdf) · renamed from `Research_Papers/RoadSocia_paper notes 30 Mar 2025.pdf`

- **Type:** handwritten notes with **two ink colours**: blue = summary of the paper, dark purple/violet = his own questions (marked "(Q)") written as the reading goes on. 4 pages, spiral notebook photo-scans, ~1.1 MB. Note: the folder spelling is "RoadSocia_" (missing "l").
- **Source paper:** "RoadSocial: A Diverse VideoQA Dataset and Benchmark for Road Event Understanding from Social Video Narratives", Chirag Parikh*, Deepti Rawat*, Rakshitha R. T., Tathagata Ghosh, Ravi Kiran Sarvadevabhatla (CVIT & iHub-Data, IIIT Hyderabad). arXiv:2503.21459v1 [cs.CV], 27 Mar 2025 (CVPR-style paper; website roadsocial.github.io). The repo's `RoadSocial.pdf` (74 pages incl. appendix, highlighted) is the same paper.
- **Page by page**
  - **p1** Title "Synthetic Question Answering" (underlined) with two columns. Left: "Depth in Papers" (probably "Different/Depth of QA types", guess) listing 11 QA tasks: 1 Description, 2 Consequence, 3 Key Entity, 4 Where, 5 Why, 6 Temporal Grounding, 7 Viewpoint QA, 8 Adversarial QA, 9 Counterfactual QA, 10 Advisory QA, 11 Introspection QA. (The paper has 12 tasks; the 12th, **Incompatible QA**, appears on his p2 mind-map instead.) Right, headed "RoadSocial": "Prompt -> very simple, straightforward, provided template questions" feeding a **Video LM**; boxed question **"What are those templates?"**; "Refined and annotated those QA pairs ?"; "Video tags: / Prompt: [What is the prompt?]" (boxed question). At the bottom, a purple **(Q)**: "For descriptive/abstract QA pairs, how are you deciding one GT? There can be multiple right (answers). If model gives an answer which does not match the ground truth but meaning is same, does it mean it's a correct answer? What's the metric?" (my reading; lightly edited: "might be like" scribbled in).
  - **p2** Mind-map **"QA Taxonomy"** (centre box) with four branches: **Complex** -> Description (what type / cause), Why (-> Intention), Consequence, Temporal Grounding (-> start time / end time, guess); a purple question "How are you deciding it's complex QA?". **Factual** -> Key Entity, Viewpoint, Where (-> Location, Time?, Road). **Imaginative** -> Counterfactual, Introspection, Advisory (-> Post-event measures, Road-safety advisory). **Hallucination** -> Adversarial ("model's ability to recognize and reject misleading assumption / false details") and Incompatible. This matches the paper's Sec. 3.4: 12 tasks in four categories (Complex, Factual, Imaginative, Hallucination).
  - **p3** Pipeline notes: "Categorized QA into predefined tasks", "Added tagging". Purple **(Q)**: "How did you generalise the 'template based questions'? I mean, every new video can have a new question that is not in the template, so when do you say that the set of template questions is done?" with a small side remark: "As you manually looked/watched 5 videos from each cluster, does this represent the whole data? No, right; so how do you say it's done?" (this is the paper's "top five samples closest to each cluster centre" from hierarchical k-means on GPT-3 text embeddings). Then: "Prompt - Appendix"; "Removed QA pair with names and specifics" (paper: refinement removes names, past encounters, dates not inferable from the video); "Added category score" - purple "How and what are you scoring?"; "Annotators review low score" (paper: expert annotators review low-score pairs); "tagging: text LLM, get top-k most relevant QA task"; "They changed the template to fit any case". Bottom: "Tags: ..."; "Prompt: **Claude 3.5 Sonnet**; Inputs {QA pairs, video caption (from video frames/Qwen? illegible)} -> video description (output)" (a Claude 3.5 Sonnet prompt that turns captions into a cohesive video summary, matches the paper's Text LLM).
  - **p4** "QA Refinement Prompt: input -> QA pair -> filtering criteria -> verify video-centricity." "QA prompt -> Page 25 (of the paper's appendix); template questions -> 18 (written '19' overwritten; the paper says 18 predefined templates in categorisation prompt and a figure mapping 19 template IDs); use of speculative language: likely, potentially..." "QA Categorization: centred along the same 18 question set of template questions (ref pg 34)." "Incompatible QA removal -> giving Claude 3.5 all the QA pairs and removing the incompatible ones (video classification)". Observations: "they have a hard-code of each question type from their set of 18 QA pairs, for which their overall pipeline for QA gen heavily relied on", "Provided many examples in each prompt".
- **Interview questions it helps with**
  1. Walk me through a semi-automatic VideoQA generation pipeline (video LLM captions -> text LLM summary -> template-driven QA -> refinement -> categorisation -> tagging).
  2. How do you validate coverage of template questions and avoid template bias?
  3. How do you evaluate open-ended / descriptive answers when several answers are valid? (his own (Q): LLM-as-judge, semantic metrics vs exact match)
  4. Design a hallucination test for Video LLMs (adversarial and incompatible QA).
  5. Why separate generic vs specific template questions (difficulty control)?
  6. How would you decide which QA task a QA pair belongs to and when to send to human review (category score threshold)?
- **Flags:** a few words illegible ("Depth in Papers", the video-frame input in the p3 prompt line, "Tags: so my"). His purple questions are valuable interview material (critical thinking) but are his reactions, not claims by the paper. Page 1 and 3 have photo glare. No personal info.

---

---

### DocLLM

File: [DocLLM_literature-review-slides_by-Hrithik-Sagar.pdf](slides/DocLLM_literature-review-slides_by-Hrithik-Sagar.pdf) · renamed from `Research_Papers/DocLLM_Presentation.pdf`

- **Type:** slides (Google Slides export, 14 slides, 16:9, text-selectable; author line "- Hrithik Sagar" on slide 1; orange slab-serif headings).
- **Source paper:** "DocLLM: A Layout-Aware Generative Language Model for Multimodal Document Understanding", Dongsheng Wang, Natraj Raman, Mathieu Sibue, Zhiqiang Ma, Petr Babkin, Simerjot Kaur, Yulong Pei, Armineh Nourbakhsh, Xiaomo Liu (JPMorgan AI Research). arXiv:2401.00908v1 [cs.CL], 31 Dec 2023 (the repo also has the full paper `DocLLM.pdf`, 16 pages, annotated).
- **Slide by slide**
  1. Title "DocLLM", subtitle "A layout-aware generative language model for multimodal document understanding - Hrithik Sagar".
  2. **Abstract:** considers spatial layout and textual semantics while *avoiding image encoders*; focus on **bounding boxes** for layout; cross-alignment between text and spatial modalities by decomposing the attention mechanism into a set of disentangled matrices; pretraining objective to infill text segments; covers 4 tasks: VQA, NLI, KIE, CLS. (Typos: "Consideres", "Devices" for "Devises".)
  3. Figure 1 of the paper (OCR'd document -> LLM extension with disentangled spatial attention -> pre-training with blocks + infilling objective -> instruction tuning on KIE/NLI/VQA/classify).
  4. Common characteristics of docs: heterogeneous content, irregular layout, disjoint text segments. Pretraining modifications: issue = preceding tokens may be irrelevant under horizontal/vertical/staggered layouts; modification 1 = cohesive text blocks as context; modification 2 = infilling using surrounding tokens. Covers single and multi-page docs.
  5. **Framework:** five contributions (light-weight extension of LLMs; disentangled spatial attention; infilling pretraining objective for irregular layouts; instruction-tuning dataset for visual-document tasks; comprehensive experiments and insights).
  6. Dense text slide on baselines: (1) UDOP and LayoutLM are multimodal and beat vision-only Donut and Pix2Struct; (2) UDOP/LayoutLM need task- and dataset-specific fine-tuning so the authors exclude them; (3) newer LLM-based models mPLUG-DocOwl and UReader use instruction tuning on a mix of VRDU, visual and textual datasets, hence strong zero-shot generalisation.
  7. Heading only: "docLLM Architecture (Common for LLMs)" (body is empty in the export).
  8. **Two text-art flow diagrams** side by side. Left box is titled "LLM Architecture" but lists text token embedding + **spatial token embedding from OCR bounding boxes**, text-to-text / spatial-to-spatial / text<->spatial cross-attention, and a **text-infilling** output. Right box is titled "DocLLM Architecture" but shows a plain transformer with next-token prediction. **The two titles look swapped** (the left diagram is the DocLLM one). Fix before using in an interview. Also note that real DocLLM does not use a separate image path and its "spatial embedding" is a projection of bbox coordinates; the paper's attention has four terms (text-text, text-spatial, spatial-text, spatial-spatial) with mixing coefficients, so the slide's three-term list is a simplification.
  9. **Why modify the pretraining objective to text infilling?** (1) better context using prefix and suffix, unlike left-to-right; (2) robustness to OCR noise; (3) better handling of structured data (forms, invoices, contracts); (4) more natural completions.
  10. **Template design for KIE and CLS:** extraction instructions (map key names to fields), classification instructions, MCQ instructions (classify extracted values for KIE, whole docs for CLS).
  11. **Instruction-tuning data mix (1/2):** VQA = DocVQA, WTQ, VisualMRC, DUDE, BizDocs2, one SFT template, example "What is the deadline for scientific abstract submission for ACOG - 51st annual clinical meeting?"; NLI = TabFact (only DocAI NLI dataset), example about "UN commission on Korea includes 2 Australians. Yes or No?"
  12. **Data mix (2/2):** KIE = Kleister Charity, CORD, FUNSD, DeepForm, PWC, SROIE, VRDU ad-buy, BizDocs; three templates (extraction, internal classification, MCQ); "None" answer when key absent; example "What is the value for the 'charity number'?". CLS = RVL-CDIP, BizDocs; two templates (internal classification, MCQ); RVL-CDIP downsampled; example "What type of document is this? Possible answers: [budget, form, file folder, questionnaire]".
  13. **Models:** DocLLM-1B (Falcon-1B backbone; 24 layers, 16 heads, hidden 1536) and DocLLM-7B (Llama-2-7B backbone; 36 layers, 32 heads, hidden 4096). Unfinished empty "c." bullets under each.
  14. Image of the paper's **Table 4**: bfloat16, batch size 2 (1B) / 5 (7B), max context 1,024; pre-train LR 2e-4 (1B) / 3e-4 (7B), instruct-tune LR 1e-4; warm-ups 1000 / 500; cosine; weight decay 0.1; Adam betas (0.9,0.96) for 1B and (0.9,0.95) for 7B; epsilon 1e-5 / 1e-6.
- **What is not in the slides (worth adding for interviews):** the paper's headline results (outperforms SotA LLMs on 14 of 16 datasets and generalises to 4 of 5 held-out datasets), the actual attention equations, the block-infilling masking details, and ablations. Slides are summary-level text, no handwriting.
- **Interview questions it helps with**
  1. How does DocLLM add layout without an image encoder? (bbox coords, disentangled spatial attention)
  2. Why text infilling over next-token prediction for documents? (items on slide 9)
  3. What are the pros/cons of OCR+bbox LLMs versus vision-encoder VLMs (cost, OCR-error dependence, no visual cues like logos/colours)?
  4. How were instruction-tuning templates designed for KIE/CLS and why add a "None" answer or MCQ forms?
  5. Which baselines did the paper exclude and why (UDOP/LayoutLM need per-dataset fine-tuning)?
  6. What backbones and hyperparameters were used for 1B and 7B?
- **Flags:** swapped diagram titles (slide 8), empty slide 7 body, empty "c." bullets on slide 13, typos on slide 2. Author name is on the title slide (fine for a README, personal-ish).

---

---
