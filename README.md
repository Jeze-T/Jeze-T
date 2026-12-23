# Hi, I'm Jeze-T 👋

## Open Source Contributions

### [RAGFlow](https://github.com/infiniflow/ragflow)

**Wiki full-text search** — Fixed the Go backend for Elasticsearch and OpenSearch, including lexical indexing, partial updates of historical pages, and retry-safe backlink cleanup.

- Reported and reproduced the defect: [Issue #23997](https://github.com/infiniflow/ragflow/issues/23997)
- Implemented the fix with Chinese and English regression tests against both search engines: [Merged PR #24033](https://github.com/infiniflow/ragflow/pull/24033)

**Multilingual structure navigation** — Fixed Chinese and mixed-language queries in the Go Agentic RAG backend, enabling relevant chapter selection and source chunk retrieval through Unicode-aware tokenization and per-request query-term reuse.

- Reported and reproduced the defect: [Issue #24051](https://github.com/infiniflow/ragflow/issues/24051)
- Reused the native tokenizer and added multilingual drill-down and fallback regression tests: [Merged PR #24066](https://github.com/infiniflow/ragflow/pull/24066)
