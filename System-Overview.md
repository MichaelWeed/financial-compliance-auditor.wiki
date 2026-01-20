---
title: System Overview
type: wiki
last_updated: 2026-01-20
status: stable
---

# Financial Compliance Auditor - System Overview

[cite_start]The Financial Compliance Auditor is a sovereign, local-first document intelligence platform designed for high-stakes financial auditing[cite: 83, 86]. [cite_start]Unlike probabilistic Large Language Models (LLMs) that generate unverified text, this system utilizes a **Substantiated Retrieval** architecture to anchor every output to specific coordinates within SEC filings[cite: 108, 109].

## Core Capabilities

The platform provides three primary functions for institutional auditors:

1.  [cite_start]**Sovereign Analysis**  Operates entirely on-premises using Apple Silicon (MLX), ensuring sensitive financial data never leaves the local infrastructure[cite: 86].
2.  **Verifiable Provenance**  Every claim is mapped to a bounding box on the original PDF. [cite_start]Users can click a citation to visualize the source text immediately[cite: 126].
3.  [cite_start]**Agentic Reasoning**  Utilizes a Directed Acyclic Graph (DAG) to orchestrate retrieval, grading, and self-reflection loops, minimizing hallucinations[cite: 19, 96].

## Technical Stack

The system is built on a high-performance local stack optimized for Mac Silicon:

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Reasoning Engine** | Qwen 2.5 72B (4-bit) | [cite_start]Financial logic and synthesis[cite: 165]. |
| **Inference Runtime** | MLX | [cite_start]Apple Metal hardware acceleration[cite: 166]. |
| **Orchestration** | LangGraph | [cite_start]Multi-step reasoning and state management[cite: 167]. |
| **Vector Storage** | LanceDB | [cite_start]Local, zero-management vector database[cite: 168]. |
| **Parsing** | Unstructured.io | [cite_start]Layout-aware PDF extraction (HTML/Table preservation)[cite: 169]. |

## Persona-Based Utility

* [cite_start]**Auditors**  Accelerate substantive testing and risk assessment with citation-backed evidence[cite: 185].
* [cite_start]**Compliance Officers**  Monitor disclosure consistency across fiscal periods[cite: 186].
* [cite_start]**Risk Teams**  Conduct forensic reviews of 10-K/10-Q filings without exposing data to cloud providers[cite: 85].