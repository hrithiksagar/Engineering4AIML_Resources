# 05 · RAG, Evaluation and MLOps

**Engineering around the model**: retrieval-augmented generation, embeddings, evaluation cost, containers, Git and async Python.

These topics are **not** in the 30-day maths-first plan, but the interview checklist ([`00_Interview_Prep`](../00_Interview_Prep/README.md)) has an entire RAG/IR block (BM25, dense retrieval, ColBERT, FAISS/HNSW, chunking, HyDE, rerankers, MRR/NDCG),
and the Round-2 style questions about pipelines usually touch deployment and evaluation. The paper that ties this folder together is
[RAG Best Practices (Fudan, 2024)](../07_Research_Papers/08_Evaluation_Hallucination_and_RAG/RAG-Best-Practices_Searching-for-Best-Practices-in-RAG_Fudan_2024_arXiv-2407.01219.pdf).

## What is in this folder

| File | Type | What it is | Plan day |
|---|---|---|---|
| [MemoRAG-Teaching-RAG-to-Remember_saved-article_Florian-June_Towards-AI_2024-09.pdf](saved_articles/MemoRAG-Teaching-RAG-to-Remember_saved-article_Florian-June_Towards-AI_2024-09.pdf) | 🌐 Saved web article | MemoRAG (Florian June, Towards AI, Sep 2024): long-term memory for RAG, how the memory module guides retrieval clues. [details](#memorag-article) | extra |
| [Vector-Embeddings-Are-Lossy_saved-article_Brian-Godsey_Towards-Data-Science_2024-09.pdf](saved_articles/Vector-Embeddings-Are-Lossy_saved-article_Brian-Godsey_Towards-Data-Science_2024-09.pdf) | 🌐 Saved web article | Brian Godsey (Towards Data Science, Sep 2024): why vector embeddings are lossy, with a worked example, and what to do about it. [details](#vector-embeddings-are-lossy-article) | D12 (embeddings) |
| [Reducing-the-Cost-of-Evaluating-LLM-Applications_saved-article_Thuwarakesh-Murallie_Towards-Data-Science_2024.pdf](saved_articles/Reducing-the-Cost-of-Evaluating-LLM-Applications_saved-article_Thuwarakesh-Murallie_Towards-Data-Science_2024.pdf) | 🌐 Saved web article | Thuwarakesh Murallie (Towards Data Science): how to budget LLM evaluation. Shared by Ravi Kiran sir. [details](#cost-of-evaluating-llm-applications-article) | extra |
| [Git-SSH-keys-inside-Docker-containers_saved-guide_2025-02-22.pdf](guides/Git-SSH-keys-inside-Docker-containers_saved-guide_2025-02-22.pdf) | 🛠️ Saved guide | Step-by-step: set up Git inside a Docker container, generate SSH keys, add them to GitHub, commit and push (Feb 2025). [details](#git-and-ssh-keys-inside-docker-guide) | infra |
| [Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf](handwritten_notes/Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf) | ✍️ Handwritten | 2 pages: `docker run --gpus all -v …`, `docker ps -a`, `docker start`, `docker exec -it … /bin/bash` for a Qwen experiment container. (No Dockerfile is written in it, despite the old filename.) [details](#docker-gpu-container-workflow-qwen-experiments) | infra |
| [Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf](handwritten_notes/Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf) | ✍️ Handwritten | 6 pages: threads vs processes vs asyncio, `async`/`await`, event loop, I/O-bound vs CPU-bound. [details](#python-asyncio-asynchronous-programming) | infra |

_Plan day = day in the 30-day interview plan, see [`00_Interview_Prep`](../00_Interview_Prep/README.md)._

## In-depth notes on each file

Each entry below was written after opening and reading the file page by page. Handwritten files have no text layer, so these descriptions are the searchable version of them.

### MemoRAG (article)

File: [MemoRAG-Teaching-RAG-to-Remember_saved-article_Florian-June_Towards-AI_2024-09.pdf](saved_articles/MemoRAG-Teaching-RAG-to-Remember_saved-article_Florian-June_Towards-AI_2024-09.pdf) · renamed from `Main/12_Teaching RAG to “Remember”_ How MemoRAG Enhances Question-Answering Through Memory _ by Florian June _ Sep, 2024 _ Towards AI.pdf`

**Type:** Towards Data Science/Towards AI article (Florian June, Sep 2024; member-only story, printed 27 Sep 2024, 19 pages). **Contents:** why standard RAG struggles when the query is implicit or the information need is ambiguous; MemoRAG's idea of building a *global memory* over the whole database that first recalls 'clues' relevant to the query and then guides retrieval; code walk-through of the principle, the training process, evaluation and a case study; the author's opinion including a comparison with GraphRAG. **Use:** a concrete example of memory-augmented retrieval for long-context RAG questions.

---

### Vector embeddings are lossy (article)

File: [Vector-Embeddings-Are-Lossy_saved-article_Brian-Godsey_Towards-Data-Science_2024-09.pdf](saved_articles/Vector-Embeddings-Are-Lossy_saved-article_Brian-Godsey_Towards-Data-Science_2024-09.pdf) · renamed from `Main/16_Vector Embeddings Are Lossy. Here’s What to Do About It. _ by Brian Godsey _ Sep, 2024 _ Towards Data Science.pdf`

**Type:** Towards Data Science article by Brian Godsey (Sep 2024, 17-minute read, printed 1 Oct 2024, 24 pages). **Contents:** vector stores plus LLMs do not behave like a database or exact-match search engine; embeddings discard information, so queries that need exact facts, counts or filters can fail even in RAG systems that keep the full text. Proposed answer: identify use cases that need specific information preserved and deliberately add deterministic, structured, non-AI components. Uses a real worked example rather than theory. **Use:** answers 'what are the failure modes of dense retrieval?' and motivates hybrid (BM25 + dense) retrieval.

---

### Cost of evaluating LLM applications (article)

File: [Reducing-the-Cost-of-Evaluating-LLM-Applications_saved-article_Thuwarakesh-Murallie_Towards-Data-Science_2024.pdf](saved_articles/Reducing-the-Cost-of-Evaluating-LLM-Applications_saved-article_Thuwarakesh-Murallie_Towards-Data-Science_2024.pdf) · renamed from `Main/18_How to Reduce the Cost of Evaluating LLM Applications. _ Towards Data Science.pdf`

**Type:** Towards Data Science article (Thuwarakesh Murallie; member-only, printed with comments, 62 pages) shared by Ravi Kiran sir. **Contents:** treat evaluation as the first step of an LLM app (the 'draw the fortress before building it' analogy); why LLM evaluation is not like unit testing because the same answer can be worded in countless ways; the techniques the community uses (reference metrics, LLM-as-judge, human review) and how to spend the evaluation budget without waste. **Use:** supports questions on evaluation design and cost for generative systems; pair with the BLEURT, MetaMetrics and RefChecker papers.

---

### Git and SSH keys inside Docker (guide)

File: [Git-SSH-keys-inside-Docker-containers_saved-guide_2025-02-22.pdf](guides/Git-SSH-keys-inside-Docker-containers_saved-guide_2025-02-22.pdf) · renamed from `Main/11_working with git on multiple folders inside docker and managing ssh keys.pdf`

**Type:** a step-by-step guide exported to PDF (10 pages, dated 22 Feb 2025). **Contents:** build and run a Docker image with the host UID/GID, mount a project folder, install and configure Git (user name/email), generate an RSA SSH key and add it to GitHub, start `ssh-agent` and `ssh-add` after every container restart (containers are stateless), verify with `ssh -T git@github.com`, then commit and push. It also shows a custom `~/.ssh/config` host alias with a dedicated identity file for a second GitHub account, and a one-line `.bashrc` trick to auto-load the key. **Use:** practical infra recipe for cluster work. Note: it contains example host paths from a lab server; no keys or tokens.

---

### Docker GPU container workflow Qwen experiments

File: [Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf](handwritten_notes/Docker-GPU-container-workflow-Qwen-experiments_handwritten-notes_2025-02-07.pdf) · renamed from `Main/10_dockerfile creating in yotta  7 Feb 2025.pdf`

**Type and legibility:** Purely handwritten, blue ballpoint on plain/ruled paper, large loose cursive. Mostly legible; one strike-through and a few scribbled-out words. Short (2 sparse pages).

**Source:** None written. It reads as the author's own working procedure for setting up a GPU container on a remote server (the filename says "yotta", which I take to be the cluster/provider, a guess). Title written on page: "QWEN 2.5 V2" (the "V2" may be "VL", guess).

**Contents**
- Page 1, title "QWEN 2.5 V2" (underlined). Steps as written:
  - `login to ssh`
  - `dir : qwen-experiments`
  - `docker run --gpus all -it <name> -v (dir)` with annotations: container name example "Qwen-Exp" written above `<name>`; "mounting all folder" pointing at `-v (dir)` (i.e. `-v` bind-mounts a host directory into the container); the image is noted in brackets as "(Python ~~and~~ Nvidia img)" with some words struck out, i.e. use a Python/NVIDIA base image. The exact image name is not written.
  - `screen` (the GNU screen terminal multiplexer, listed as a step; presumably to keep sessions alive after SSH disconnect, guess)
  - `docker ps -a` with arrow "shows all containers, closed ones also"
  - `docker start Qwen_Exp` (the word "start" is partly struck/overwritten; container name written "Qwen_Exp")
- Page 2:
  - `docker exec -it Qwen-Exp /bin/bash`
  - Bullet: "Now this is a very basic barebone terminal has started, where we have to install all the libraries that we need."
  - Bullet: "The python version has very old version, need to upgrade it." (the word "small" was struck out and replaced with "old")
- Commands verbatim (as best readable):
  ```
  docker run --gpus all -it <name> -v (dir)
  screen
  docker ps -a
  docker start Qwen_Exp
  docker exec -it Qwen-Exp /bin/bash
  ```
- No Dockerfile contents, no pip/apt commands, no diagrams.

**Interview questions this helps answer**
1. How do you give a container access to all GPUs (`--gpus all`) and persist data (`-v` bind mount)?
2. Difference between `docker run`, `docker start` and `docker exec -it ... /bin/bash`?
3. How do you find stopped containers (`docker ps -a`) and reattach to them?
4. How do you keep long training/experiment jobs alive on a remote machine (screen/tmux + container)?
5. Why do you mount a host directory instead of baking data/code into the image?

**Plan-day mapping:** infra/other (not tied to a specific day; supports running Qwen/VLM experiments, tangentially Day 25).

**Issues and flags:** Very thin; the image name, library install steps and python-upgrade command are missing. Title ambiguity ("V2" vs "VL"). Container name written inconsistently (`Qwen-Exp` vs `Qwen_Exp`). No credentials, hostnames, IPs or keys visible (only the generic words "login to ssh").

---

---

### Python Asyncio Asynchronous Programming

File: [Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf](handwritten_notes/Python-Asyncio-Asynchronous-Programming_handwritten-notes_2024-10-30.pdf) · renamed from `Main/21_Asychronous function python  31 Oct 2024.pdf`

**Type and legibility:** Handwritten, blue ink, a few red/purple underlines and brackets. Printed red YouTube URLs have been pasted (typed text overlay) onto pages 1 and 4. Very legible.

**Source:** Typed overlay on page 1: `https://youtu.be/Qb9s3UiMSTA`. Page 4 has timestamped links to the same video: `https://youtu.be/Qb9s3UiMSTA?t=787` (marked "see example in youtube video; link for youtube current time") and `https://youtu.be/Qb9s3UiMSTA?t=876`. The video title and channel are not written on the pages.

**Contents**
- **p1:** "Asynchronous Programming". Multiple tasks can be done simultaneously without the waiting. Introduces `asyncio` as one of several options: Threads, Processes, asyncio. Tasks that wait a lot (network requests, reading files, etc.) suit asyncio: it does multiple tasks at a time without using much CPU power. Threads: for tasks that need to wait but also share data; can be run in parallel within the same app, useful for IO-bound but less CPU-intensive work. For CPU-heavy tasks use Processes (maximising CPU usage).
- **p2:** "Key concepts". (1) The event loop: each task waiting to be executed; the event loop is the core that manages and distributes these tasks. Side note "[Python 3.11 ?]" (version tag, hard to read). (2) Coroutines: coroutine function vs coroutine object (calling the function returns a coroutine object); pass the coroutine object to run. Code on the page: `import asyncio`, `async def main(): ...`, `asyncio.run(main())`. Steps: import the module, define some asynchronous function, call the function and pass that to `asyncio.run`. Simply calling the async function without `asyncio.run` gives "RuntimeError: coroutine 'function name' was never awaited" because calling it only generates a coroutine object.
- **p3:** The coroutine object must be awaited to actually execute. `await` is a keyword to await a coroutine, usable only inside an async function or coroutine. How to identify a coroutine function: `async def <function_name>:` with `print("fetching data...")`, `await asyncio.sleep(delay)`, `print("data fetched")`, `return {"data": "some data"}`. For a coroutine to be executed, it needs to be awaited. When an async function is called it returns a coroutine that needs to be awaited to actually start executing.
- **p4:** (3) Tasks: way to schedule a coroutine to run as soon as possible and to run multiple coroutines simultaneously. `task1 = asyncio.create_task(function_call())`. `await asyncio.gather(fn_call1(), fn_call2(), fn_...)` automatically gathers all the coroutine results in a list. Caveat: "Not that great at error handling; if one coroutine has an error then the code doesn't stop" (as written).
- **p5:** Task Group: has inbuilt error handling; if one fn has an error then it automatically cancels all other tasks. Code: `async with asyncio.TaskGroup() as tg:` with a loop inside. (4) Future: not code we write, typically used by lower-level libraries; promise of a future result. Code: `loop = asyncio.get_running_loop()`, `future = loop.create_future()`, `result = await future`; "not the code that is generally used, just to understand". (5) Synchronization: allows synchronising the execution of coroutines. Tools: Lock: `lock = asyncio.Lock()`; we have something and we want to lock it off and only be using it from one coroutine at a time.
- **p6:** (2) Semaphore: similar to lock, but allows multiple coroutines to access the same object at the same time; `asyncio.Semaphore(n)` where n = number of coroutines allowed to access. (3) Event: simple synchronization, acts as a simple boolean operator (True/False) that blocks the code until we set the flag to true, in an asynchronous way. (4) Condition: "complicated" (no further detail).

**Interview questions this helps answer**
1. Difference between threads, processes and asyncio; when to use each (IO-bound vs CPU-bound) and the effect of the GIL.
2. What is a coroutine, why does calling an `async def` function without `await` or `asyncio.run` fail ("never awaited")?
3. `asyncio.gather` vs `TaskGroup` vs `create_task`: scheduling and error-handling differences.
4. What are Lock, Semaphore, Event in asyncio? How would you rate-limit concurrent API/LLM calls (Semaphore)?
5. How do you speed up many remote inference/embedding calls from a Python data pipeline?

**(f) 30-day plan:** other (Python engineering for ML systems; not in the day list).

**(g) Issues:** Date mismatch between filename (31 Oct) and page (30 Oct). The Python version tag on page 2 is hard to read. The statement about `gather` error handling is brief, and the claim that "code doesn't stop" is the owner's wording (in fact the first exception propagates unless `return_exceptions=True`). Page 6 Condition is empty. Personal info: none.

---

---
