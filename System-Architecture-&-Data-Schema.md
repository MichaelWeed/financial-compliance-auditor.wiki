---
title: System Architecture & Data Schema
type: wiki
last_updated: 2026-01-20
status: stable
---

# Architecture & Engineering Specification

This document details the internal data schemas, agentic workflows, and component interactions of the Financial Compliance Auditor.

## 1. System Context (C4 Level 1)

The system functions as a local bridge between the auditor and raw SEC data.

* **User (Auditor)**: Uploads PDFs, selects scope, and queries documents.
* **System Core**: The Agentic AI system for sovereign financial analysis.
* **External System (EDGAR)**: Automated scaffolding fetches 10-K/10-Q filings directly from the SEC repository.
* **Inference Tier**: A local LLM server (MLX) running on localhost:8080 receives prompts and context.

## 2. Agentic Reasoning Workflow

The Reasoning Engine is orchestrated using **LangGraph**, forming a Directed Acyclic Graph (DAG) to ensure verifiable outputs.

### Node Logic
1. **Retrieve Node**: Performs a hierarchically scoped vector search (Ticker → Industry → Year) using LanceDB.
2. **Grade Node**: A dedicated LLM pass evaluates retrieved chunks for relevance. Irrelevant noise is purged before generation.
3. **Reflect Node**: If zero relevance is found, the system self-corrects the query to locate better evidence.
4. **Generate Node**: Produces the final report with `[REF_XXX]` markers mapped to coordinate metadata.

## 3. Database Schema

We utilize **LanceDB** for vector storage due to its low overhead and high performance on local disk.

### Table: `compliance_audit`

| Field         | Type           | Description                                      |
|---------------|----------------|--------------------------------------------------|
| `vector`      | Vector (384)   | Sentence transformer embedding (`all-MiniLM-L6-v2`) |
| `ticker`      | String         | Stock ticker symbol for scope isolation          |
| `section`     | String         | Document type (e.g., Table, Text, Header)        |
| `bbox`        | String         | 4-point polygon `[[x0,y0], [x1,y1]...]` for visual grounding |
| `table_json`  | HTML/String    | Sanitized HTML for tabular data rendering        |
| `risk_flag`   | Boolean        | Marker for elevated scrutiny items                |

## 4. Visual Citation System

Visual RAG capability relies on transforming coordinates between different layout systems:

1. **Source Parsing**: Unstructured.io parses PDFs and extracts normalized coordinates.
2. **Persistence**: Coordinates are stored as JSON polygons in the `bbox` field.
3. **Frontend Rendering**: The `pdf_viewer.py` component uses `pdf.js` to render pages and overlays an SVG/Canvas highlight by scaling normalized bboxes to the viewport.

## 5. Security Architecture

* **0-Telemetry**: No data is sent to OpenAI, Anthropic, or third parties.
* **Local Bind**: The system binds strictly to `localhost:8080`.
* **Statelessness**: LangGraph state is in-memory only; query history is purged on restart to maintain privilege.