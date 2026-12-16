# Soham Panchal

[Portfolio](https://sohampanchal.dev) · [LinkedIn](https://linkedin.com/in/soham-panchal/) · [Résumé](https://sohampanchal.dev/resume.pdf) · [work.panchalsoham@gmail.com](mailto:work.panchalsoham@gmail.com)

I build backend systems and AI infrastructure in Java and Python. I like figuring out where systems slow down, why they slow down and whether making them faster changes the results. Lately, I’ve been spending a lot of time on inference scheduling, memory management and performance profiling. I’d also like to explore distributed systems further.

I study Computer Science at the University of Texas at Arlington with a minor in Mathematics. I expect to graduate in May 2028 (GPA 3.8/4.0). I’m on the Highest Honors Track and made the President’s List in Fall 2026. I also tutor math at UTA and have been named Tutor of the Month twice.

## Featured projects

### [LLM Inference Engine](https://github.com/SohamxP/llm-inference-engine)

[Live demo](https://inference.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/llm-inference-engine) · [Benchmarks](https://github.com/SohamxP/llm-inference-engine#reproduce-measurements) · [Article](https://sohampanchal.dev/writing/building-an-llm-inference-engine)

I built an inference server for DistilGPT2, an 82M-parameter language model, using PyTorch and FastAPI. Hugging Face Transformers provides the pretrained model and tokenizer. I wrote the autoregressive decoding loop, continuous batching scheduler, KV cache management and streaming logic.

One question I found particularly interesting was how long a fifth request should have to wait if three of the four requests ahead of it were already done.

In my December 13, 2026 benchmarks on an Apple M4 using MPS:

- KV caching reduced median generation latency by **78%**, from 703 to 152 ms, for a 192-token prompt and 32 generated tokens.
- Continuous batching reduced median request completion latency by **67%**, from 350 to 116 ms, across a mixed-length workload.
- Fixed batching increased aggregate throughput by **2.9×**, from 210 to 616 tokens/s.
- A memory-bounded LRU prefix cache reduced warm-prefix time to first token by **84%** for a shared 768-token prefix.

I also implemented bounded request admission, backpressure, disconnect cancellation, rate limiting and Prometheus metrics.

The public demo runs in a Docker container on Google Cloud Run with 2 vCPUs and 2 GiB of memory. Across ten warm requests with six input tokens and 16 generated tokens, median time to first token was **97 ms**, with an overall throughput of **27 tokens/s**.

### [PlySense](https://github.com/SohamxP/chess-engine) · Chess improvement platform

[Live demo](https://plysense.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/plysense) · [Performance report](https://github.com/SohamxP/chess-engine/blob/main/docs/performance/phase05/FINAL_REPORT.md)

I’ve played enough chess to know how easy it is to understand a mistake once someone shows you the right move. Finding that move yourself a week later is a different story. That’s what I wanted PlySense to help with.

I built a Java chess engine with iterative deepening, negamax, alpha-beta pruning, quiescence search and history-aware transposition tables. I verified legal move generation against canonical perft counts.

Using Java Flight Recorder, I traced a significant amount of allocation to board copies during search. Reusing a scratch board, making and undoing moves, and improving move ordering resulted in:

- **5.41×** geometric mean search speedup.
- **90.4%** fewer bytes allocated during search.
- Identical moves and evaluation scores across **102/102 benchmark cases** against the corrected baseline.

I also wrote a Node.js load test for five Spring Boot endpoints. With 16 concurrent local clients, throughput increased from **4,448 to 11,782 requests/s**, while p99 latency fell by **79%**, from 39.7 to 8.2 ms.

Stockfish runs separately in a browser Web Worker and caches evaluations in IndexedDB. PlySense uses recurring mistakes across games to generate personalized practice positions.

### [CampusAI](https://github.com/SohamxP/campus-ai) · AI academic productivity platform

[Live demo](https://campusai.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/campusai) · [Evaluation](https://github.com/SohamxP/campus-ai/blob/main/docs/release-verification.md)

I wanted to be able to ask questions about my course material, see where an answer came from and turn it into something I could practice later.

I built an asynchronous document ingestion pipeline and combined keyword and semantic search using PostgreSQL and pgvector. Reciprocal rank fusion merges the rankings before a cross-encoder reranks the most promising passages.

Halving the reranking candidates from 20 to 10 reduced warm median retrieval latency by **43%**, from 99.2 to 56.4 ms, while preserving **100% Recall@5** across 24 labeled queries over 48 synthetic chunks.

I also implemented cancellable SSE streaming, bounded concurrency and rate limiting. Across 270 simulated requests, 51 succeeded and 219 received controlled HTTP 429 responses, with no unexpected statuses.

Moving dashboard aggregation into SQL reduced API requests from **11 to 1** for five courses. A reference CI run passed **86 backend tests**.

### [Hotel Management Platform](https://github.com/SohamxP/hotel-management-app)

[Case study](https://sohampanchal.dev/work/hotel-management-platform)

I built a hotel reservation platform to explore how backend systems handle competing requests for the same resource.

To prevent conflicting bookings, I check for overlapping stays inside a serializable PostgreSQL transaction. Integration tests cover authentication, role-based permissions, booking conflicts and transaction rollbacks. I also verified Stripe Checkout and payment webhooks end to end in test mode.

### [RideWise](https://github.com/SohamxP/RideWise)

[Case study](https://sohampanchal.dev/work/ridewise)

I built a Java Android app that compares pickup points and departure times using traffic-aware routes and NYC taxi zones.

The FastAPI backend uses XGBoost models trained on roughly **1.5 million historical NYC trips**. Using a chronological train-test split, the models achieved R² scores of **0.835 for Uber** and **0.894 for Lyft** on approximately 299,000 held-out records.

The predictions are historical base fare estimates. RideWise doesn’t provide live Uber or Lyft quotes.

## Experience

### Software Developer Intern — Backend & Platform Engineering
**E-Sutra Technologies** · Mumbai, India · June–August 2026

I worked on backend services for search, inventory and order management using Node.js, Express.js and PostgreSQL.

- Built 10 REST API endpoints and reduced p99 latency by **63%** while increasing throughput by **3.2×** through asynchronous processing and more efficient data access.
- Used PostgreSQL execution plans, schema normalization and indexing to reduce catalog query latency by **45%** and redundant queries by **50%**.
- Implemented row-level locking, atomic transactions and idempotency for concurrent inventory updates, observing **zero duplicate transactions** across 3,000+ simulated operations.
- Validated recovery across 12 failure scenarios using bounded retries, exponential backoff and transaction rollbacks.
- Added 40 automated unit and integration tests, increasing module-level test coverage from **70% to 80%**.

## Tools I use

| Area | Technologies |
| --- | --- |
| Primary languages | Java, Python |
| Additional languages | SQL, TypeScript, JavaScript |
| Backend | Spring Boot, FastAPI, Node.js, Express.js, REST APIs |
| Systems & performance | Concurrency, caching, scheduling, Java Flight Recorder, Prometheus |
| AI & ML | PyTorch, Hugging Face Transformers, XGBoost, RAG, semantic search |
| Databases | PostgreSQL, pgvector, Prisma, Supabase |
| Infrastructure | Docker, Google Cloud Run, GitHub Actions, Git |
| Testing | pytest, JUnit, Playwright |
| Frontend | React, Next.js, Vue.js, React Native |
