# Soham Panchal

I build backend systems and AI infrastructure in Java and Python. I’m interested in what happens when requests compete for the same resource, from GPU memory during inference to inventory in a database transaction.

[Portfolio](https://sohampanchal.dev) · [Résumé](https://sohampanchal.dev/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/soham-panchal/) · [work.panchalsoham@gmail.com](mailto:work.panchalsoham@gmail.com)

## Featured projects

### [LLM Inference Engine](https://github.com/SohamxP/llm-inference-engine)

On two local Apple M4 CPU replicas under deliberately uneven load, routing to the least-loaded replica cut **p95 time to first token from 158 to 43 ms** versus round robin (median of two trials). [Routing trials](https://github.com/SohamxP/llm-inference-engine/blob/4e40f876f7c557ca696c5ff49845bf6eef2ef7b2/benchmarks/routing-m4-cpu.json)

I wrote a PyTorch Transformer decoding loop and scheduler around pretrained weights. Continuous batching, chunked prefill and paged KV caching let requests share compute and memory. Grouped-query attention avoids expanding KV heads during single-token decode. Each replica bounds admission. The router can fail over before the first token is streamed. Prometheus metrics and traces show which requests meet their latency targets.

[Live playground](https://inference.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/llm-inference-engine)

### [PlySense](https://github.com/SohamxP/chess-engine)

My Java bitboard engine searched **38.5× faster** than baseline `c8ee578` by median depth-4 time across 32 positions on Apple M4. Its legal moves matched python-chess on **all 1,310 sampled positions**. [Benchmark forks and move checks](https://github.com/SohamxP/chess-engine/tree/e35e158d00ab209519dd63a31e67f4efdf61fdf3/docs/benchmarks/milestone-m10)

Alpha-beta pruning and move ordering reduce the search tree. Java Flight Recorder helped me remove scratch allocations from the hot loop. Lazy SMP workers share a transposition table with striped locks so readers can discard inconsistent entries. The Spring Boot API bounds the search queue and sheds overload so it can recover as demand falls.

[Play](https://plysense.sohampanchal.dev) · [Search lab](https://plysense.sohampanchal.dev/lab/search) · [Case study](https://sohampanchal.dev/work/plysense)

### [CampusAI](https://github.com/SohamxP/campus-ai)

Combining BM25 and dense retrieval with weighted reciprocal rank fusion scored **0.7080 nDCG@10** on 300 held-out, independently labeled SciFact queries. Reranking ten candidates lowered that score to **0.6843**. [Ranking results](https://github.com/SohamxP/campus-ai/blob/c53a3e9ff39e3c792607b488106ff6ab09626c72/benchmarks/eval_m3/retrieval_optimization_report.json)

For course-document search, I compared HNSW and IVFFlat indexes in pgvector against exact nearest neighbors. In a local PostgreSQL setup, I tested worker crash recovery with synthetic ingestion jobs, atomic document replacement, and tenant isolation across pooled connections. Durable queues and row-level security require backend migrations. Per-user admission limits protect retrieval under load.

[Live app](https://campusai.sohampanchal.dev) · [Vector search lab](https://campusai.sohampanchal.dev/engineering-lab/vectors) · [Case study](https://sohampanchal.dev/work/campusai)

## Other projects

- [RideWise](https://github.com/SohamxP/RideWise) compares pickup locations and departure times using NYC taxi zones, routing data and XGBoost fare estimates trained on historical trips.
- [Hotel Management Platform](https://github.com/SohamxP/hotel-management-app) checks overlapping stays inside a serializable PostgreSQL transaction and handles signed Stripe webhooks in test mode.
- [CounterSign](https://github.com/SohamxP/countersign) uses agents to draft sponsorship counteroffers and follow-ups for manager approval. The hosted demo uses scripted conversations.

## Background

**Software Developer Intern, E-Sutra Technologies** · June–August 2026. I built search, order and inventory APIs with Node.js and PostgreSQL. I used query plans to tune catalog lookups and row locks and idempotent writes to handle competing inventory updates.

**University of Texas at Arlington** · B.S. in Computer Science, Mathematics minor, expected May 2028. GPA 3.8/4.0, Highest Honors Track, President’s List (Fall 2026). I tutor mathematics at UTA and was named Tutor of the Month twice.

## Tools I use

- **Languages:** Java and Python for most projects, plus SQL and TypeScript.
- **Services and storage:** FastAPI, Spring Boot, Node.js, PostgreSQL and pgvector.
- **Models and measurement:** PyTorch, Hugging Face Transformers, XGBoost, Java Flight Recorder and Prometheus.
