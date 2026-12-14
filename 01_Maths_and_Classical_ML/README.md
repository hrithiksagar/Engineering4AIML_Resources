# 01 · Maths and Classical ML

**Week 1 of the interview plan: maths toolkit and classical ML.** Linear algebra (eigenvalues, SVD, PSD, matrix calculus), probability (Bayes, MLE vs MAP, CLT), information theory,
regression and its probabilistic derivations, optimisation, SVM, trees/ensembles, unsupervised learning (k-means, GMM-EM, PCA), evaluation metrics.

The anchor resource here is the CS229 handwritten set. It is derivation-heavy, which is exactly the style of "derive it on the board" questions.
It does **not** cover kNN, decision trees, bagging/boosting/XGBoost, LDA, t-SNE/UMAP/DBSCAN or HMMs, so use the external resources listed below for those days.

## What is in this folder

| File | Type | What it is | Plan day |
|---|---|---|---|
| [Stanford-CS229_complete-handwritten-notes_by-Devansh-Chaudhary_third-party.pdf](handwritten_notes/Stanford-CS229_complete-handwritten-notes_by-Devansh-Chaudhary_third-party.pdf) | ✍️ Handwritten (third-party) | 184-page, 23-lecture handwritten cheat-sheet of Stanford CS229 (linear algebra to RL to VAE) by Devansh Chaudhary. Page-range index in [`Stanford-CS229_lecture-index.md`](handwritten_notes/Stanford-CS229_lecture-index.md). | D1–D6, D8, D16, D20 (partial) |
| [Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf](handwritten_notes/Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf) | ✍️ Handwritten | Cornell bias-variance notes: expected label, expected test error, decomposition under squared loss. Page 4 drifts into L2 regularisation, Newton's method and QuickProp. [details](#bias-variance-decomposition-cornell) | D2 |
| [EDA-guidelines_Itai-Yanai-tweet-screenshot_shared-by-Ravi-Kiran-sir.png](images/EDA-guidelines_Itai-Yanai-tweet-screenshot_shared-by-Ravi-Kiran-sir.png) | 🖼️ Image | Screenshot of a tweet by Itai Yanai with 10 guidelines for exploratory data analysis, shared by Ravi Kiran sir. [details](#eda-guidelines) | D6 (practice) |

_Plan day = day in the 30-day interview plan, see [`00_Interview_Prep`](../00_Interview_Prep/README.md)._

## Gaps in this folder and where to fill them

| Plan day | Topic not covered by the files here | Suggested source (from the plan) |
|---|---|---|
| D3 | Momentum/Adam-level optimisation, KKT worked examples | Stanford CS229 lecture notes (Andrew Ng) |
| D4 | kNN, decision trees (entropy, Gini, pruning), bagging, random forests, AdaBoost, gradient boosting, XGBoost second-order trick | ISLR ("An Introduction to Statistical Learning"), StatQuest |
| D5 | LDA, t-SNE/UMAP, DBSCAN, hierarchical clustering | StatQuest, CampusX *100 Days of Machine Learning* |
| D6 | HMMs and graphical models | CS229 notes, StatQuest |

## Related material elsewhere in the repo

- Starter syllabus with Andrew Ng's ML lectures, cs231n and PyTorch tutorials: [`02_Deep_Learning_Foundations/Starter-Syllabus_ML-and-Neural-Networks`](../02_Deep_Learning_Foundations/Starter-Syllabus_ML-and-Neural-Networks/README.md)
- Interview topic checklist (fundamentals block): [`00_Interview_Prep`](../00_Interview_Prep/README.md)

## In-depth notes on each file

Each entry below was written after opening and reading the file page by page. Handwritten files have no text layer, so these descriptions are the searchable version of them.

### Bias Variance Decomposition Cornell

File: [Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf](handwritten_notes/Bias-Variance-Decomposition-Cornell_handwritten-notes_undated.pdf) · renamed from `Main/9_Cornell Univ Bias Variance tradeoff.pdf`

**Type and legibility:** Handwritten, blue ink with yellow highlighting, a red box and red annotations. Pages are spiral-bound notebook pages. Legible; maths is neat.

**Source:** Page-1 title "Cornell Bias Variance Tradeoff". No URL. The notation (h_D, h-bar, y-bar, A(D), D ~ P^n) matches the Cornell CS4780 (Machine Learning) lecture notes on the bias-variance tradeoff; this is a guess from the title and notation, not written on the page. Page 4 content (regularisation, Newton, QuickProp) has no source written.

**Contents**
- **p1:** Setup. Joint distribution P(x,y) = P(y|x) P(x). Expected label: y-bar(x) = E_{y|x}[y] = ∫ y P(y|x) dy ("given x, we need to find y"). D = data set, algorithm A(D) takes data D and outputs h_D = outcome of the ML algorithm (the learned hypothesis). **Expected test error given h_D** (highlighted), using squared loss ("for regression it's easy loss"): E_{(x,y)~P}[(h_D(x) - y)^2] (boxed in red) = ∫∫ (h_D(x) - y)^2 P(x,y) dy dx, called the generalization error given h_D. Expected classifier: h-bar = E_{D~P^n}[A(D)] = ∫ h_D P(D) dD. **Expected error of A:** E_{(x,y)~P, D~P^n}[(h_D(x) - y)^2] = ∫∫∫ (h_D(x) - y)^2 P(x,y) P(D) dy dx dD.
- **p2:** **Decomposition.** E[(h_D(x) - y)^2] = E[((h_D(x) - h-bar(x)) + (h-bar(x) - y))^2], with A = h_D - h-bar and B = h-bar - y; expands to E[A^2] + E[B^2] + 2E[AB]. The cross term is shown to vanish because E_D[h_D(x)] - h-bar(x) = h-bar(x) - h-bar(x) = 0. Result (boxed): E[(h_D(x) - h-bar(x))^2] + E[(h-bar(x) - y)^2]. Annotations: first term is the variance ("random variable", "mean for value^2", "avg prediction"); second term is bias plus label noise ("label"). **2nd term:** add and subtract the mean label y-bar: E[(h-bar - y)^2] = E[((h-bar - y-bar) + (y-bar - y))^2] = E[(h-bar - y-bar)^2] + E[(y-bar - y)^2] + 2E[(h-bar - y-bar)(y-bar - y)], and the cross term is 0 "same argument as before".
- **p3:** Final: **MSE = E[(h-bar - y-bar)^2] (Bias^2) + E[(y-bar - y)^2] (Noise) + E[(h_D - h-bar)^2] (Variance)**, in a red box, "finally it decomposes to these three values". "Noise doesn't matter" (irreducible). Bias says "how much error could I still get?"; "always makes some mistake as data is biased over something". "Ultimate error = Bias + Variance + Noise" (boxed; this is shorthand, bias is squared in the equation). 2x2 bullseye grid: columns low/high variance, rows low/high bias. Low bias + low variance: tight cluster at centre. Low bias + high variance: scattered crosses around centre ("no bias"). High bias + low variance: tight cluster off-centre ("variance is low but the target miss is high"). High bias + high variance: scattered off-centre.
- **p4:** Different topic (optimization / regularization), looks like a separate lecture or continuation. **L2 regularization = loss + (1/2) α ||w||^2** (the denominator glyph is ambiguous: could be read "α"; zoomed, it appears to be "2"). Two linear regression forms: Size = (slope x weight) + y-intercept; Size = (slope1 x weight) + (slope2 x age) + y-intercept (example of a regression with more features, looks like a ridge-regression illustration; guess). **Newton's method:** w^{k+1} = w^k - η H_E(w^k)^{-1} ∇_w E(w^k)^T, with η = 1. Red notes: Hessian is very difficult to calculate, even harder to invert; learning-rate issue; Hessian = second-order derivative (corrected/crossed-out words next to it). **QuickProp:** w^{k+1} = w^k - [ (E'(w^k) - E'(w^{k-1})) / Δw^{k-1} ]^{-1} E'(w^k); Δw^k = Δw^{k-1} / (Err'(w^k) - Err'(w^{k-1})) x Err'(w^k) ("Err'(w^k) computed using backprop"); w^{k+1} = w^k - Δw^k. This replaces the Hessian by a finite-difference (secant) estimate.

**Interview questions this helps answer**
1. Derive the bias-variance-noise decomposition of expected squared error. Why does the cross term vanish?
2. Define bias, variance and irreducible noise; give examples of high-bias and high-variance models; what does the bullseye picture show?
3. How do model complexity, regularisation (L2), more data and ensembling (bagging) move the bias/variance balance?
4. Why is noise "irreducible" and how does it set the floor on test error?
5. Newton's method vs gradient descent: update rule, why the Hessian is costly (O(d^2) memory, O(d^3) inversion), and how QuickProp/quasi-Newton methods approximate it.
6. What is the effect of L2 regularisation on the weights (shrinkage, bias increase and variance decrease)?

**(f) 30-day plan:** Day 2 (regression / bias-variance) for pages 1 to 3 (Day 1 maths/probability also supports the expectation algebra). Page 4 maps to Day 9 (training/optimisation) and Day 2 (L2).

**(g) Issues**
- Undated, source not written.
- Page 3: "Ultimate error = Bias + Variance + Noise" omits the square on bias (equation just above has Bias^2). Page 2 labels the (h-bar - y) term "bias" before it is split into bias^2 and noise, which could confuse. The "no bias" annotation on the low-bias/high-variance plot is fine.
- Page 4 is not about bias-variance; its L2 formula's constant (1/2 vs 1/alpha) is ambiguous and the QuickProp formulas are written loosely (the matrix-inverse notation is applied to a scalar quotient). Treat as unverified.
- No personal info on these pages.

---

---

### EDA guidelines

File: [EDA-guidelines_Itai-Yanai-tweet-screenshot_shared-by-Ravi-Kiran-sir.png](images/EDA-guidelines_Itai-Yanai-tweet-screenshot_shared-by-Ravi-Kiran-sir.png) · renamed from `Main/JPG_2. EDA Article from RaviKiran sir..png`

- Type: typed, screenshot of an X/Twitter post (588x673 px, 233 KB). Author shown: Itai Yanai (@ItaiYanai), text "My guidelines for exploratory data analysis". Not an "article" despite the filename: a 10-point list. README #41 says it was shared by Ravi Kiran sir (title wording "EDA Article from RaviKiran sir").
- Content (summarised, paraphrased): 1) explore and plot intermediate steps, do not rely on standard pipelines or averages of averages; 2) do not wait for a perfect dataset; 3) learn the dataset's limitations first; 4) if lost, make a map, explorer mindset; 5) look for patterns and imagine explanations (hypothesis birth); 6) discovery is creative and cannot be automated; 7) consider what is ABSENT versus your expectations; 8) EDA has no fixed protocol, only tools; 9) following the data means losing control of initial direction; 10) you never finish analysing a dataset, you decide to stop.
- Interview relevance: soft; useful as talking points for "how do you approach a new dataset" questions (D26-27, grounded-HTML pipeline and DoCoG/Patram dataset audits). No plan day covers EDA directly.

---
