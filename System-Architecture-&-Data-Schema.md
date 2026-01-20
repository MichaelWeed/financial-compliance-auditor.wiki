---
title: System Architecture & Data Schema
type: wiki
last_updated: 2026-01-20
status: stable
---

# Architecture & Engineering Specification

[cite_start]This document details the internal data schemas, agentic workflows, and component interactions of the Financial Compliance Auditor[cite: 4].

## 1. System Context (C4 Level 1)

The system functions as a local bridge between the auditor and raw SEC data.

* [cite_start]**User (Auditor)**  Uploads PDFs, selects scope, and queries documents[cite: 11, 15].
* [cite_start]**System Core**  The Agentic AI system for sovereign financial analysis[cite: 12].
* [cite_start]**External System (EDGAR)**: Automated scaffolding fetches 10-K/10-Q filings directly from the SEC repository[cite: 13, 16].
* [cite_start]**Inference Tier**  A local LLM server (MLX) running on localhost:8080 receives prompts and context[cite: 14, 17].

## 2. Agentic Reasoning Workflow

[cite_start]The Reasoning Engine is orchestrated using **LangGraph**, forming a Directed Acyclic Graph (DAG) to ensure verifiable outputs[cite: 18, 19].

### Node Logic
1.  [cite_start]**Retrieve Node**  Performs a hierarchically scoped vector search (Ticker → Industry → Year) using LanceDB[cite: 39].
2.  **Grade Node**: A dedicated LLM pass evaluates retrieved chunks for relevance. [cite_start]Irrelevant noise is purged before generation[cite: 40].
3.  [cite_start]**Reflect Node**  If zero relevance is found, the system self-corrects the query to locate better evidence[cite: 41].
4.  [cite_start]**Generate Node**  Produces the final report with `[REF_XXX]` markers mapped to coordinate metadata[cite: 42].

## 3. Database Schema

[cite_start]We utilize **LanceDB** for vector storage due to its low overhead and high performance on local disk[cite: 44].

### Table: `compliance_audit`

| Field | Type | Description |
| :--- | :--- | :--- |
| `vector` | Vector (384) | [cite_start]Sentence transformer embedding (`all-MiniLM-L6-v2`)[cite: 46]. |
| `ticker` | String | [cite_start]Stock ticker symbol for scope isolation[cite: 46]. |
| `section` | String | [cite_start]Document type (e.g., Table, Text, Header)[cite: 46]. |
| `bbox` | String | [cite_start]4-point polygon `[[x0,y0], [x1,y1]...]` for visual grounding[cite: 46]. |
| `table_json` | HTML/String | [cite_start]Sanitized HTML for tabular data rendering[cite: 46]. |
| `risk_flag` | Boolean | [cite_start]Marker for elevated scrutiny items[cite: 2267]. |

## 4. Visual Citation System

Visual RAG capability relies on transforming coordinates between different layout systems:

1.  [cite_start]**Source Parsing**  Unstructured.io parses PDFs and extracts normalized coordinates[cite: 56].
2.  [cite_start]**Persistence**  Coordinates are stored as JSON polygons in the `bbox` field[cite: 52].
3.  [cite_start]**Frontend Rendering**  The `pdf_viewer.py` component uses `pdf.js` to render pages and overlays an SVG/Canvas highlight by scaling normalized bboxes to the viewport[cite: 57].

## 5. Security Architecture

* [cite_start]**0-Telemetry**  No data is sent to OpenAI, Anthropic, or third parties[cite: 68].
* [cite_start]**Local Bind**  The system binds strictly to `localhost:8080`[cite: 69].
* [cite_start]**Statelessness**  LangGraph state is in-memory only; query history is purged on restart to maintain privilege[cite: 70].