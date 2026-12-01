# Enterprise Document Intelligence Platform (EDIP) — notebook summary
 
Deliverable: `Enterprise_Document_Intelligence_Agentic_RAG.ipynb` (55 cells, ~2,800 lines of code, executed end to end, all harness tests passing).
 
## Design decisions
- Runs fully offline by default with a deterministic extractive generator. Hosted LLMs are opt-in via `EDIP_LLM_PROVIDER=anthropic|openai` + `EDIP_LLM_MODEL`, wrapped in `ResilientGenerator` (fallback + circuit breaker). All LLM output goes through the same verifier.
- Roles: guest (PUBLIC), user (INTERNAL), analyst (CONFIDENTIAL, upload/delete own), admin (RESTRICTED, all). Guest and user have no write permission; a startup invariant enforces this.
- Every public method goes through the `@enforce` Policy Enforcement Point: authenticate → re-load role from DB → rate-limit → authorize → execute → audit.
- Hallucination control: ACL-filtered hybrid retrieval (BM25 + hashing vectors, RRF, MMR) → relevance and coverage gates → generation → per-sentence verification (citation required and valid, support ≥ 0.6, numeric consistency, answer/query coverage) → bounded refine → abstain.
- Integrity: frozen HMAC-signed responses; SQLite triggers make the responses and audit_log tables append-only; HMAC hash-chained audit log.
- Agent tools are read-only by construction (registry refuses write tools); each tool call is schema-validated and permission-checked before it runs.
## AI Harness
Seven suites (quality, hallucination, rbac, security, integrity, performance, runtime), 46 cases, with a release gate: zero critical failures, accuracy ≥ 0.9, recall@k ≥ 0.9, abstention = 1.0, hallucination rate = 0, leakage rate = 0, p95 < 1 s.
Last run: all passed. p95 is about 8 ms on the offline backend.
 
## Next steps (production)
FastAPI wrapper, SSO/OIDC role mapping, vault-managed `EDIP_SECRET_KEY`, PostgreSQL + pgvector with row-level security, antivirus and sandboxed parsing, SIEM export, and a larger golden set built from real traffic.
 