### Daniel Yarmoluk

**Forward-deployed / applied AI engineer and solutions architect, Minneapolis, MN.**
I build Compressed Knowledge Graphs (CKGs): verifiable context for AI agents, served over MCP.
Small, typed graphs an agent traverses, with quoted facts in many of them. Source-cited graphs carry
a source URL and SHA-256 hash for their nodes. The model handles language; the graph handles facts.
Patent pending.

[LinkedIn](https://www.linkedin.com/in/danyarmoluk) · [Book a call](https://cal.com/daniel-yarmoluk-sjmnub) · [daniel.yarmoluk@gmail.com](mailto:daniel.yarmoluk@gmail.com) · [Hugging Face](https://huggingface.co/danyarm)

---

## What I build

Everything below resolves today.

- **[langchain-ckg](https://github.com/Yarmoluk/langchain-ckg)** - a LangChain retriever (`pip install langchain-ckg`), listed in the [official LangChain integrations docs](https://docs.langchain.com/oss/python/integrations/retrievers). 11 agent-stack graphs ship in the wheel and run offline.
- **[ckg-nvidia-ai](https://pypi.org/project/ckg-nvidia-ai/)** - the NVIDIA AI developer stack as 20 graphs (1,006 nodes), served over MCP. Live demo: [Hugging Face Space](https://huggingface.co/spaces/danyarm/ckg-nvidia-nemoclaw).
- **[glp1-pa-copilot](https://yarmoluk.github.io/glp1-pa-copilot/)** ([source](https://github.com/Yarmoluk/glp1-pa-copilot)) - healthcare prior-authorization draft gate on synthetic data. The model cannot add a fact: it verbalizes what the policy graph returns, a named reviewer accepts or edits, and every action lands in an append-only audit log.
- **[ckg-strands-showcase](https://github.com/Yarmoluk/ckg-strands-showcase)** - CKG with Strands Agents: a one-model-call cap and a 55-test suite. The repo is an overview with reported results; the implementation is private.
- **CKG library** - 387 domain graphs, 41,862 nodes and 63,334 edges, counted from the graph files on 2026-11-30, excluding a merged index of the other graphs. Access is by key.
- Six production MCP services (design, auth, license gating, metering, telemetry, operations) and 80+ Claude Code skills, some public in [skills-1](https://github.com/Yarmoluk/skills-1).

Try an agent card that states its own economics, including when not to call it:

```bash
curl -s https://ckg-nvidia-ai.onrender.com/.well-known/agent-card.json | jq .economics
```

---

## How I work

I treat evaluation as the product. Frozen corpora, SHA-256 manifests, paired runs, controls.
I publish null results and limits: a LongMemEval-V2 run reported as the tie it was, graph-relative
scores labeled as graph-relative, and a correction to my own earlier cost figures.

Benchmark, one locked run (v0.6.2), 44 hand-curated domains, 7,758 queries:

| | CKG | RAG | GraphRAG |
|:--|--:|--:|--:|
| macro-F1 | 0.471 | 0.123 | 0.120 |
| tokens per query | 269 | 2,982 | - |

Read it with its limits: the queries, the answers and the graphs come from the same curated files, and
the RAG baseline is a simple one (MiniLM embeddings, 512-token chunks, top 5, no reranker, no hybrid
search). It measures structural lookup, not open question answering. On a separate 40-question test
over the PostgreSQL 19 release notes (2026-11-22, one run), retrieval answered 39 to 40 and the best
CKG setup 34. On a 10-task page-routing test (2026-11-30, two runs), question-only graph routing covered 42
of 50 facts; an earlier run of keyword and embedding search covered 46 to 48, with more tokens. Dataset:
[huggingface.co/datasets/danyarm/ckg-benchmark](https://huggingface.co/datasets/danyarm/ckg-benchmark).

---

## Background

- **Slalom** - Solution Owner / AI and Digital Transformation Architect: UnitedHealthcare, Best Buy, Cargill. Discovery, build-versus-buy, production-readiness and evaluation requirements.
- **West Monroe** - Lead Solution Architect.
- **ATEK Access Technologies** - built the IoT and data science practice from zero.
- **University of St. Thomas** - Adjunct Professor, Graduate AI Systems (2018-present).

Fifteen-plus years of enterprise delivery.

---

## Open to

Forward-deployed, applied AI, and solutions architecture roles where agents must be grounded,
auditable, and deployed into real enterprise environments. Remote US; open to relocation.

[LinkedIn](https://www.linkedin.com/in/danyarmoluk) · [cal.com/daniel-yarmoluk-sjmnub](https://cal.com/daniel-yarmoluk-sjmnub) · [daniel.yarmoluk@gmail.com](mailto:daniel.yarmoluk@gmail.com)
