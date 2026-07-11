# Hi, I'm Anam Ashraf

I build LLM agents, RAG pipelines, and AI-powered products that ship — not just prototypes.

Software Developer at Xavier AI, working on AI-powered data and document pipelines.

## Building

- **[mirror](https://github.com/Anam-Ashraf7/mirror)** — *a living memory of a person.* Three years of my meditation journals, turned into a temporal knowledge graph of the self that I can actually ask: *how much have I changed? what did I struggle with most — and how is it now? what patterns am I too close to see?* Entries come in by photo, text, or voice, pass a proofread gate, and become a bi-temporal graph (Graphiti + FalkorDB, Gemini extraction). Every answer is narrated by an LLM but **grounded in — and cited back to — what I actually wrote**, so the memory stays trustworthy across years. A background reflection engine surfaces the patterns I'm too close to see myself.

## Built

- **PPT-transformation agent** — a Lambda-backed multi-stage AI agent pipeline transforming PowerPoint (as JSON) from user prompts: Gemini analyzes layout/intent to generate transform instructions, Claude executes and self-verifies against JSON + slide image, auto-retrying with feedback on failure; cut processing time from 2–3 min to under 50 sec, with parallel sampling + LLM-as-judge to reduce hallucinations.
- **Multi-hypothesis research agent (MCP)** — takes an ambiguous query, generates competing hypotheses, and researches each in parallel, rendering results as an expandable tree-connected card UI with sources attached to every branch.
- **60M+ record RAG/semantic search pipeline** on Qdrant — embedding, quantization, and hybrid vector+SQL retrieval, in production.
- **LLM data-processing pipeline** — processing 17M+ records via SERP API, translation, Groq batching, and MySQL writes, with Redis-based fault-tolerant state tracking and 24/7 VM orchestration.
- **[Lua](https://github.com/tryLua/lua)** — AI web builder that learns design and style from real websites and generates production-ready React components. Built the Chrome extension that captures design tokens from live sites, the extraction/embedding pipeline, and the retrieval/agent logic behind the generated components.
- **[Refiner AI](https://github.com/abrahamjeron/Refiner.AI)** — analyzes GitHub repos and returns contextual code feedback and quizzes with an interactive rewrite-feedback loop. [Live](https://refiner-ai-261v.vercel.app)
- **[Scout AI](https://github.com/mugilan-sakthivel/ScoutAI)** — agentic hiring assistant that scrapes, dedupes, researches, and outreaches to candidates automatically.

## Stack

**Models** — OpenAI, Claude, Groq, Gemini

**Agents / Retrieval** — MCP, Qdrant, Pinecone, tool calling, claude code

**Infra** — AWS (Lambda, EC2, S3, RDS), Redis, Docker, GCP

**Foundations** — Python, MySQL
