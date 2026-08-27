# GraphRAG Financial Report Q&A

GraphRAG question-answering over Chinese financial annual reports: LLM-driven triple extraction, Neo4j knowledge graph construction, Leiden community detection, and Local/Global dual-path retrieval.

## Key Results

| Metric | Value |
|--------|-------|
| Annual reports processed | 15 (5 companies × 3 years) |
| Triples extracted | 1,153 (3.07 per chunk) |
| Knowledge graph | 649 nodes / 681 edges / 7 entity & 7 relation types |
| Communities detected | 13 (Leiden, max modularity) |
| GraphRAG answer hits | 14/15 |
| Context recall | 14/14 |
| Latency advantage | 1.76s vs 6.02s vector RAG (**3.4× faster**) |
| Extraction time | 11 min (375 chunks) |

## Highlights

- **Zero-annotation triple extraction** with DeepSeek structured output; entity normalization resolves aliases (e.g. "茅台" vs "贵州茅台酒股份有限公司") that fragment the graph.
- **Leiden community detection** via networkx + leidenalg (local fallback without Neo4j GDS), producing 13 company-boundary communities with LLM summaries for Global Search.
- **Local Search**: embedding entity-linking + metric-prioritized subgraph truncation. **Global Search**: community-summary Map-Reduce.
- **vs vector RAG baseline**: 14/15 answer hits, 1.76s end-to-end latency (3.4× faster), 14/14 context recall — GraphRAG wins on multi-hop relational queries.

## Tech Stack

Neo4j 4.4 · DeepSeek · DashScope · networkx · leidenalg · FastAPI · vanilla JS force-graph

## Quick Start

```bash
pip install -r requirements.txt
export DASHSCOPE_API_KEY="sk-xxx"

# Extract triples from annual reports
python src/extract_triples.py

# Build Neo4j graph + communities
python src/build_graph.py

# Serve Q&A
python src/serve.py
```

## Project Structure

```
├── src/           # extraction, graph build, retrieval, FastAPI service
├── outputs/       # triples.jsonl, communities.json, eval_compare.json
├── evaluation/    # GraphRAG vs vector RAG comparison
├── static/        # force-graph visualization (no CDN, offline)
├── ARCHITECTURE.md
└── USAGE_GUIDE.md
```

## License

MIT
