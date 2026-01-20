---
title: System Overview
type: wiki
last_updated: 2026-01-20
status: stable
---

# Financial Compliance Auditor: System Overview

The Financial Compliance Auditor is a sovereign, local-first document intelligence platform designed for high-stakes financial auditing. Unlike probabilistic Large Language Models (LLMs) that generate unverified text, this system utilizes a **Substantiated Retrieval** architecture to anchor every output to specific coordinates within SEC filings.

## Core Capabilities

The platform provides three primary functions for institutional auditors:

1. **Sovereign Analysis**: Operates entirely on-premises using Apple Silicon (MLX), ensuring sensitive financial data never leaves the local infrastructure.
2. **Verifiable Provenance**: Every claim is mapped to a bounding box on the original PDF. Users can click a citation to visualize the source text immediately.
3. **Agentic Reasoning**: Utilizes a Directed Acyclic Graph (DAG) to orchestrate retrieval, grading, and self-reflection loops, minimizing hallucinations.

## Technical Stack

The system is built on a high-performance local stack optimized for Mac Silicon:

| Component          | Technology              | Purpose                              |
|--------------------|-------------------------|--------------------------------------|
| **Reasoning Engine**   | Qwen 2.5 72B (4-bit)    | Financial logic and synthesis        |
| **Inference Runtime**  | MLX                     | Apple Metal hardware acceleration    |
| **Orchestration**      | LangGraph               | Multi-step reasoning and state management |
| **Vector Storage**     | LanceDB                 | Local, zero-management vector database |
| **Parsing**            | Unstructured.io         | Layout-aware PDF extraction (HTML/Table preservation) |

## Persona-Based Utility

* **Auditors**: Accelerate substantive testing and risk assessment with citation-backed evidence.
* **Compliance Officers**: Monitor disclosure consistency across fiscal periods.
* **Risk Teams**: Conduct forensic reviews of 10-K/10-Q filings without exposing data to cloud providers.