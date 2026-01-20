# Financial Compliance Auditor

**Sovereign, local-first SEC filing intelligence for institutional auditors**  
Every statement is coordinate-grounded in the original PDF — no cloud egress, no probabilistic hallucination, no external telemetry.

## One-line mission
Accelerate substantive testing, risk flagging, and disclosure consistency analysis using a fully on-premises agentic RAG system optimized for Apple Silicon (MLX + local model, e.g. Qwen 2.5 72B).

## Core Differentiators

- **Verifiable provenance** — every claim links to a precise bounding box highlight in the source filing (visual RAG via pdf.js overlay)  
- **Substantiated retrieval** — hierarchical vector search → relevance grading → self-reflection loop (LangGraph DAG) eliminates ungrounded output  
- **Zero trust architecture** — localhost-bound inference, in-memory state only, no internet calls after model download  
- **Production-grade hygiene** — clean shutdowns, metadata validation, digital-native PDF requirement, warm-up protocol

## Quick Navigation

| Section                        | Purpose                                                                 | When to read first                          |
|--------------------------------|-------------------------------------------------------------------------|---------------------------------------------|
| [System Overview](System-Overview)              | High-level value proposition, capabilities, target personas, tech stack | New users, stakeholders, demo audiences     |
| [System Architecture & Data Schema](System-Architecture-&-Data-Schema) | C4 context diagram, agentic workflow (Retrieve → Grade → Reflect → Generate), LanceDB schema, visual citation mechanics, security model | Engineers, contributors, deep integrators   |
| [Operations & Troubleshooting](Operations-&-Troubleshooting) | Hardware constraints (64 GB barrier), warm-up & clean-deck protocols, ingestion best practices, common failure modes & fixes, maintenance | Daily operators, anyone hitting perf / lock issues |

## Status (2026-01-20)

- Inference: Qwen 2.5 72B 4-bit via MLX (~10 tok/s clean, 0.5 tok/s swapping)  
- Storage: LanceDB on local disk  
- Parsing: unstructured.io (HTML/table preservation critical)  
- UI: Streamlit + pdf.js viewer with SVG highlights  
- Branch: main (stable)

## First Actions After Clone

1. Verify Apple Silicon + ≥64 GB unified memory  
2. Follow setup in README (conda env, model download, MLX server launch)  
3. Run warm-up query immediately after server start  
4. Ingest only native EDGAR PDFs; validate year/ticker metadata before indexing  
5. Use **Graceful Shutdown** button — never force-quit during writes

Read [Operations & Troubleshooting](Operations-&-Troubleshooting) **before** your first real audit run.

Questions / issues → open an issue with logs + hardware spec.