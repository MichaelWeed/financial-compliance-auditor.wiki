---
title: Operations & Troubleshooting
type: wiki
last_updated: 2026-01-20
status: stable
---

# Operational Guide - Best Practices & Troubleshooting

[cite_start]This guide consolidates field notes and known constraints for running the Financial Compliance Auditor on local hardware[cite: 297].

## Hardware Constraints

### The 64GB Memory Barrier
Running Qwen 2.5 72B locally is resource-intensive.
* [cite_start]**Observation**  System swapping to disk causes inference speed to drop from ~10 tokens/sec to 0.5 tokens/sec[cite: 303].
* **Protocol**  Adopt a "Clean Deck" policy. [cite_start]Close browser tabs, Slack, and Docker containers before launching the reasoning node[cite: 304].

### Model Warm-Up
[cite_start]The first query after launch is significantly slower as model weights load into Metal (GPU) memory[cite: 306].
* [cite_start]**Recommendation**: Execute a "warm-up shot" (e.g., "Summarize business overview") immediately after launch[cite: 307].

## Ingestion Hygiene

### Metadata Accuracy
The `ingest.py` script relies on user-provided metadata for scoping.
* [cite_start]**Risk**  Incorrectly tagging a 2022 filing as 2023 will permanently corrupt the audit trail for that document[cite: 327].
* [cite_start]**Protocol**  Verify the PDF cover page before clicking **Index Document**[cite: 327].

### PDF Source Quality
* [cite_start]**Constraint**  Scanned PDFs (images of text) degrade the performance of the `unstructured.io` parser[cite: 329].
* [cite_start]**Requirement**  Always use native, digital SEC-generated PDFs from EDGAR to ensure table structures are parsed as HTML[cite: 330].

## Troubleshooting

### "Reasoning Node Offline"
* **Symptom**: Sidebar shows red status.
* [cite_start]**Fix**  Verify the MLX inference server is running on port 8080[cite: 292].

### "LanceDB Lockfile Error"
* [cite_start]**Cause**  Force-quitting the terminal (Ctrl+C) while the database is writing[cite: 339].
* [cite_start]**Fix**  Always use the **Graceful Shutdown** button in the UI header to close connections cleanly[cite: 341].

### "Extraction Failure" vs. "Data Absence"
* **Symptom**: AI returns "I cannot find this information."
* [cite_start]**Context**  The system cannot analyze data that does not exist (e.g., Apple omitting specific warranty lines)[cite: 357].
* [cite_start]**Verification**  Use `Cmd+F` in the raw PDF to confirm data absence before assuming retrieval failure[cite: 359].

## Maintenance

### Resetting Preferences
[cite_start]To restore the "First Run" experience (e.g., for demos), delete the `auditor_preferences.json` file in the root directory[cite: 350].

### Purging the Vault
To remove all indexed documents and reset the manifest, use the **Purge Audit Vault** button in the sidebar. [cite_start]This action is irreversible[cite: 1950].