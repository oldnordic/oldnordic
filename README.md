# Luiz Cesar Spies

Systems engineer. I build developer tools and databases in Rust.

Current focus: compiler-grade code intelligence, embedded graph databases, and LLM inference tooling.

[![AI-Atlas](https://getaiatlas.com/api/badge/oldnordic)](https://getaiatlas.com/u/oldnordic)

---

## Projects

**Code intelligence**

- [magellan](https://github.com/oldnordic/magellan) — Deterministic code intelligence engine. Compiler-grade symbol, call-graph, and CFG extraction from LLVM IR, Java bytecode, and tree-sitter. SQLiteGraph-backed graph store for grounded LLM coding workflows.
- [llmgrep](https://github.com/oldnordic/llmgrep) — Semantic and structural code search against magellan graphs. Docs, facts, and vector search modes.
- [mirage](https://github.com/oldnordic/mirage) — CFG analysis: blast zones, dominance trees, refactor risk scoring, inter-procedural paths.
- [forge](https://github.com/oldnordic/forge) — Rust SDK for code intelligence and AI agent workflows. Graph queries, CFG analysis, span-safe edits, ReAct agent loop, DAG workflow engine, Ollama/OpenAI/Anthropic backends.

**Databases**

- [sqlitegraph](https://github.com/oldnordic/sqlitegraph) — Embedded graph database on SQLite. HNSW vector search, Cypher-like queries, graph algorithms (BFS, A\*, SCC, dominance), ACID + WAL + MVCC delta log, Python bindings.
- [geographdb-core](https://github.com/oldnordic/geographdb-core) — Geographic graph database.

**Agent infrastructure**

- [atheneum](https://github.com/oldnordic/atheneum) — Agent coordination graph DB. Session memory, knowledge persistence, task tracking, decision threading, cross-project routing.
- [envoy](https://github.com/oldnordic/envoy) — HTTP bridge for multi-agent coordination. Message routing, agent identity, pub/sub.

---

## Published crates

20 crates on [crates.io/users/oldnordic](https://crates.io/users/oldnordic) — 8.5k+ downloads.

---

## Stack

Rust · SQLite · Graph databases · HNSW · LLM inference · Code intelligence · LLVM IR · Tree-sitter · ROCm/HIP

---

## Writing

- [Technical X-ray: Attention Mechanisms Across 6 Architectures](https://huggingface.co/blog/luizspies/technical-xray) — deep-dive into attention patterns across Qwen3, Gemma4, Mistral, DeepSeek, LLaMA, and Phi architectures

---

Open to work. **luiz.spies@gmail.com**
