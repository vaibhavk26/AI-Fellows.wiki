
## 6 Projects by Aish Reganti
* YouTube: https://www.youtube.com/watch?v=jOF-AhGIP4Q
* Resources: https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/youtube/ai-engineer-projects.md

> Project 1: Document intelligence pipeline
Difficulty 1 of 5. Takes messy documents in on one end and returns clean structured records as JSON on the other. Document processing is one of the most common workflows inside any company.

> Project 2: Enterprise search
Difficulty 2 of 5. A question answering system with a citation back to the document each answer came from, built for company scale instead of as a generic RAG chatbot. Ingestion, chunking, embeddings, a vector database, keyword, semantic and hybrid retrieval, reranking, and enforced citations.

> Project 3: Conversation intelligence system
Difficulty 3 of 5. Takes a conversation and generates a structured summary with the decisions and action items. Covers transcription, diarization (who spoke when), a structured record, and optional real-time processing and speech synthesis.

> Project 4: Sovereign AI engine
Difficulty 4 of 5. A summarization or question answering system that runs on an open-weight model on your own hardware. You baseline a small open model against a frontier API, then decide between fine-tuning, quantization, and inference optimization.

> Project 5: Multi-step autonomous agent
Difficulty 5 of 5. A ReAct-style agent that reasons, calls a tool, reads the result, and decides again over multiple steps, with tracing, guardrails, and a human sign-off before irreversible actions.

> Project 6: Working backwards (Optional)
You pick 2 or 3 companies you are targeting and build something specific for them, using their public job listings and published engineering work to work out what they are likely building. It takes more effort than the other 5, and it is how you stand out among candidates who all built the same thing.

***

## 5 Projects by Aishwarya Srinivasan
* YouTube: https://www.youtube.com/watch?v=9WIsvEswZTk
* Resources: https://docs.google.com/document/d/1z74i4w0Nv9beVxCrxX_7syCEX6mxFRB7zfuUZ4uMZPE/edit?tab=t.0

> Project 1: Production RAG Application
Build a domain-specific "Ask My Docs" system with hybrid retrieval (BM25 + vector search), cross-encoder reranking, citation enforcement, and a CI-gated evaluation pipeline. This is the most common pattern in enterprise AI right now.

> Project 2: Local SLM App with Ollama
Run models entirely offline. Benchmark inference performance. Compare 3 models on the same hardware. Document the quality-vs-speed tradeoffs. Privacy, latency, and cost constraints are real- show you understand them.

> Project 3: Monitoring & Observability
Add tracing, latency tracking (p50/p95), cost-per-request, and quality metrics to your RAG system. Build regression gating into CI. This is 70% of production AI work that nobody puts in their portfolio.

> Project 4: Fine-Tuning with LoRA & DPO
Fine-tune for a specific task (JSON extraction or tool-calling). Use LoRA/QLoRA for efficient training. Add preference tuning with DPO. Show before-and-after metrics with actual numbers.

> Project 5: Real-Time Multimodal Application
Build a voice assistant or streaming pipeline. Decompose end-to-end latency into a detailed budget. Add graceful degradation and timeout handling. Show you understand real-time systems.