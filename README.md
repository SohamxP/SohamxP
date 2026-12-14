# Soham Panchal

[Portfolio](https://sohampanchal.dev) · [LinkedIn](https://linkedin.com/in/soham-panchal/) · [work.panchalsoham@gmail.com](mailto:work.panchalsoham@gmail.com)

I build backend systems and AI infrastructure in Java and Python. I like tracking down bottlenecks and checking that faster code still gives the same answers. Lately I’ve been exploring inference scheduling, and I’d like to learn more about distributed systems.

I study Computer Science at the University of Texas at Arlington and am pursuing a minor in Mathematics. I expect to graduate in May 2028 (GPA 3.75/4.00). I also tutor math at UTA and have been named Tutor of the Month twice.

## Featured projects

### [LLM Inference Engine](https://github.com/SohamxP/llm-inference-engine)

[Live demo](https://inference.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/llm-inference-engine) · [Benchmark methodology](https://github.com/SohamxP/llm-inference-engine#reproduce-measurements)

I wrote an autoregressive decoder in PyTorch using pretrained DistilGPT2 weights. The scheduler manages each request’s KV cache and fills open batch slots between tokens. A bounded queue provides backpressure, and the server cancels generation when a client disconnects. The public demo streams tokens from a Docker container on Google Cloud Run.

In my December 13, 2026 rerun on Apple M4 (MPS), KV caching cut median generation latency by **78%** for a 192-token prompt and 32 new tokens. Processing four prompts in a fixed batch delivered **2.9×** the median aggregate throughput of serial decoding.

### [PlySense](https://github.com/SohamxP/chess-engine) · Chess improvement

[Live demo](https://plysense.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/plysense)

I built the Java opponent with iterative deepening, negamax, alpha-beta pruning, quiescence search and a history-aware transposition table. I validated move generation against canonical perft counts. Reusing move lists cut median search latency by **24–29%** across three depth-2 positions without changing moves or scores.

Stockfish analyzes games separately in the browser. PlySense turns recurring mistakes into personalized practice.

### [CampusAI](https://github.com/SohamxP/campus-ai) · Study tools for course materials

[Live demo](https://campusai.sohampanchal.dev) · [Case study](https://sohampanchal.dev/work/campusai)

Students can ask questions about uploaded PDFs and cancel answers as they stream. I built an asynchronous ingestion pipeline and combined keyword and semantic search in PostgreSQL with pgvector. Reciprocal rank fusion merges the rankings before a cross-encoder reranks the shortlist.

Halving the shortlist from 20 to 10 cut warm median retrieval latency by **43%** while preserving **100% Recall@5** on 24 labeled queries over 48 synthetic chunks. SQL aggregation also reduced dashboard requests from **11 to 1** for five courses.

### [Hotel Management Platform](https://github.com/SohamxP/hotel-management-app) · [Case study](https://sohampanchal.dev/work/hotel-management-platform)

To prevent conflicting bookings, I check for overlapping stays inside a serializable PostgreSQL transaction. Backend integration tests cover authentication, role-based permissions, booking conflicts and rollbacks. I verified Stripe Checkout and payment webhooks end to end in test mode.

### [RideWise](https://github.com/SohamxP/RideWise) · [Case study](https://sohampanchal.dev/work/ridewise)

I built a Java Android app that compares pickup points and departure times using traffic-aware routes and NYC taxi zones. The FastAPI backend uses XGBoost models to estimate base fares from roughly 1.5 million historical NYC trips. RideWise doesn’t provide live Uber or Lyft prices.

## Experience

**Software Developer Intern · E-Sutra Technologies** · June–August 2026

I built REST APIs and tuned PostgreSQL queries. Asynchronous processing and more efficient data access reduced p99 latency by **63%** and increased throughput to **3.2×** its previous level. For inventory updates, I used row locks, atomic transactions and idempotency. I automated failure recovery tests and observed **zero duplicate transactions** across 3,000+ simulated operations.

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages | Java, Python, SQL, TypeScript, JavaScript |
| Backend & systems | Spring Boot, FastAPI, Node.js, Express.js, REST APIs, concurrency, caching |
| AI & ML | PyTorch, Hugging Face Transformers, XGBoost, information retrieval, RAG |
| Databases | PostgreSQL, pgvector, Prisma, Supabase |
| Infrastructure & testing | Docker, Google Cloud Run, GitHub Actions, Git, pytest, JUnit |
| Frontend | React, Next.js, Vue.js, React Native |
