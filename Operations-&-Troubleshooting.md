---
title: Operations & Troubleshooting
type: wiki
last_updated: 2026-01-20
status: stable
---

# Operational Guide: Best Practices & Troubleshooting

This guide consolidates field notes and known constraints for running the Financial Compliance Auditor on local hardware.

## Hardware Constraints

### The 64GB Memory Barrier
Running Qwen 2.5 72B locally is resource-intensive.
* **Observation**: System swapping to disk causes inference speed to drop from ~10 tokens/sec to 0.5 tokens/sec.
* **Protocol**: Adopt a "Clean Deck" policy. Close browser tabs, Slack, and Docker containers before launching the reasoning node.

### Model Warm-Up
The first query after launch is significantly slower as model weights load into Metal (GPU) memory.
* **Recommendation**: Execute a "warm-up shot" (e.g., "Summarize business overview") immediately after launch.

## Ingestion Hygiene

### Metadata Accuracy
The `ingest.py` script relies on user-provided metadata for scoping.
* **Risk**: Incorrectly tagging a 2022 filing as 2023 will permanently corrupt the audit trail for that document.
* **Protocol**: Verify the PDF cover page before clicking **Index Document**.

### PDF Source Quality
* **Constraint**: Scanned PDFs (images of text) degrade the performance of the `unstructured.io` parser.
* **Requirement**: Always use native, digital SEC-generated PDFs from EDGAR to ensure table structures are parsed as HTML.

## Troubleshooting

### "Reasoning Node Offline"
* **Symptom**: Sidebar shows red status.
* **Fix**: Verify the MLX inference server is running on port 8080.

### "LanceDB Lockfile Error"
* **Cause**: Force-quitting the terminal (Ctrl+C) while the database is writing.
* **Fix**: Always use the **Graceful Shutdown** button in the UI header to close connections cleanly.

### "Extraction Failure" vs. "Data Absence"
* **Symptom**: AI returns "I cannot find this information."
* **Context**: The system cannot analyze data that does not exist (e.g., Apple omitting specific warranty lines).
* **Verification**: Use `Cmd+F` in the raw PDF to confirm data absence before assuming retrieval failure.

## Maintenance

### Resetting Preferences
To restore the "First Run" experience (e.g., for demos), delete the `auditor_preferences.json` file in the root directory.

### Purging the Vault
To remove all indexed documents and reset the manifest, use the **Purge Audit Vault** button in the sidebar. This action is irreversible.