# Graph RAG examples

Two hands-on notebooks that go from **graph basics** to a working **hybrid GraphRAG** system: a Neo4j knowledge graph and a vector index in the same database, queried together and answered by an LLM that may only use the retrieved context.

| # | Notebook | Level | What you learn |
|---|----------|-------|----------------|
| 1 | [`01_Neo4j_Knowledge_Graph_Basics.ipynb`](01_Neo4j_Knowledge_Graph_Basics.ipynb) | Beginner | Nodes, relationships, properties and Cypher queries driven from Python |
| 2 | [`GraphRAG_Neo4j_Groq_Hybrid.ipynb`](GraphRAG_Neo4j_Groq_Hybrid.ipynb) | Intermediate | End-to-end hybrid GraphRAG with LangChain, Neo4j and Groq |

Start with notebook 1 if Cypher is new to you, then move to notebook 2.

---

## Notebook 1: Neo4j knowledge graph basics

Connects Python to a local Neo4j database (`Neo4jGraph` from `langchain-neo4j`) and builds a small people-and-companies graph.

**Covered**
- Connecting and refreshing the schema; why you target a named database
- `CREATE` nodes with properties and **multiple labels** (`Company:TechCompany`)
- Relationships with properties (`KNOWS`, `WORKS_AT`)
- `MERGE` with `ON CREATE SET` / `ON MATCH SET` (create-or-match, no duplicates)
- Querying: `WHERE` filters, multiple conditions, filtering on relationship properties
- Aggregation (`COUNT`, `AVG`, `MIN`, `MAX`), grouping, `ORDER BY`, `SET` updates
- Querying nodes connected by relationships

**Tip:** `CREATE` adds a new node every time it runs. Run creation cells once, or use `MERGE`, otherwise you get duplicates.

---

## Notebook 2: Hybrid GraphRAG with Neo4j, LangChain and Groq

Answers multi-fact policy questions over three rule-heavy business documents (pharma cold chain, SaaS contract and revenue recognition, trade-finance letter of credit).

### Architecture

```mermaid
flowchart TD
    A[Policy documents] --> B[Chunking<br/>TokenTextSplitter]
    B --> C[Entity and relation extraction<br/>LLMGraphTransformer + Groq]
    B --> D[Embeddings<br/>local sentence-transformers]
    C --> E[(Neo4j knowledge graph)]
    D --> F[(Neo4j vector index)]
    Q[Question] --> G[Entity extraction<br/>structured LLM output]
    G --> H[Fuzzy fulltext lookup<br/>+ 1-hop traversal]
    E --> H
    Q --> I[Vector similarity search]
    F --> I
    H --> J[Hybrid context]
    I --> J
    J --> K[Groq LLM<br/>answers only from context]
    K --> L[Answer]
```

### Why hybrid?
- **Graph path:** precise links between entities (batch, courier, report, form, contract clause).
- **Vector path:** the full wording, numbers and conditions that a bare relationship cannot hold.
- The LLM receives both, so it can follow a chain of facts *and* quote the exact rule.

### Sections

| # | Section | What it does |
|---|---------|--------------|
| 0-1 | Prerequisites, configuration | Packages, `.env`, fail-fast config check |
| 2-4 | Imports, database, connections | Creates the Neo4j database, connects Groq + embeddings + graph |
| 5-6 | Corpus, chunking | 3 policy documents split into token chunks |
| 7 | Build the knowledge graph | `LLMGraphTransformer` triples written to Neo4j (robust `safe_convert`) |
| 8 | Vector index | Chunk embeddings stored in the same database |
| 9-10 | Question to entities, fulltext index | Typed entity extraction, Lucene fuzzy matching (`MedFridge~2`) |
| 11-12 | Graph and hybrid retrievers | Structured + unstructured context |
| 13-16 | QA chain, demo questions, smoke test, full run | Grounded answers for 4 questions |
| Recap | Exercises with solutions | New document, structured vs unstructured, temperature, model comparison |

### Differences from the original tutorial
- **Groq instead of OpenAI** for the LLM (model set in `.env`, default `openai/gpt-oss-120b`).
- **Local embeddings** (`sentence-transformers/all-MiniLM-L6-v2`): Groq has no embedding endpoint, so no second API key is needed.
- **`.env` is never overwritten** by the notebook, and the cell opens it for you to fill in.
- **`safe_convert`**: per-chunk extraction with a plain-JSON fallback, rate-limit waits and a clear "skipped" message instead of a crash.
- Detailed comments on every code cell, and solved exercises.

---

## Setup

### 1. Requirements
- Python 3.10+
- [Neo4j Desktop](https://neo4j.com/download/) (Neo4j 5+) with a running instance
- A free [Groq API key](https://console.groq.com/keys)

### 2. Environment

```bash
conda create -n graphrag python=3.11 -y
conda activate graphrag
pip install jupyterlab ipywidgets
```

The notebooks install the rest themselves in their first cell.

### 3. Neo4j
1. Create and start an instance in Neo4j Desktop (note the password you set).
2. Notebook 2 creates its own database `hybrid-graphrag-demo`. That needs Desktop or Enterprise: **Community edition has a single database**, so there set `NEO4J_DATABASE=neo4j`.
3. Notebook 1 uses a database named `graphrag-demo`. Create it the same way, or change the name in the connection cell.

### 4. Secrets: the `.env` file

Create `.env` **next to the notebook** (the notebook can create a template and open it for you):

```
GROQ_API_KEY=your_groq_key_here
GROQ_MODEL=openai/gpt-oss-120b
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_neo4j_password
NEO4J_DATABASE=hybrid-graphrag-demo
```

No quotes, no spaces around `=`. **Never commit this file:**

```bash
echo ".env" >> .gitignore
```

### 5. Run
Open the notebook and run the cells **in order** (or *Kernel > Restart Kernel and Run All*). After editing `.env`, restart the kernel.

---

## Findings from the experiments

Exercise 4 compares two Groq models on the same chunks:

| | `gpt-oss-120b` | `gpt-oss-20b` |
|---|---|---|
| Native tool calling | worked on 3 of 3 chunks | failed on 3 of 3, needed the JSON fallback |
| Node style | short entities (`Apex Cold`, `Clause 14(B)`) | long phrases (`excursion >20 minutes above 8 deg C`) |
| Fact coverage (13 key facts) | 10 / 13 | 11 / 13 |

**Conclusion:** keep the larger model for graph building. Extraction only runs when the corpus changes, so its extra cost is small, and short entity names match better in the fulltext lookup.

Other lessons learned:
- On Groq's free tier the request check counts the prompt **plus `max_tokens`**, so `max_tokens=8192` failed with a 413 error. `4096` works.
- `node_properties` / `relationship_properties` cannot be combined with the plain-JSON fallback (`ignore_tool_usage=True`). Using both left chunks skipped, so the default is no properties.
- Numbers and thresholds ("at most 25 minutes") often do not reach the graph; the vector chunks carry them. This is exactly why the retriever is hybrid.

---

## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| `label Person does not exist` warnings | The notebook is on another database. Check `kg._database`, and make sure no later cell redefines `kg`. |
| Neo4j Browser shows nothing | Browser is on `neo4j`, not your database. Switch it at the top of the window. |
| Duplicate nodes | A `CREATE` cell ran twice. Wipe with `MATCH (n) DETACH DELETE n` and rerun once, or use `MERGE`. |
| `Missing in .env: ...` | File not next to the notebook, or empty values. Print `Path(".env").resolve()` to see where Jupyter looks. |
| `tool_use_failed` / `Tool choice is required` | The model produced broken JSON or no tool call. `safe_convert` retries in JSON mode; otherwise raise `max_tokens` slightly. |
| `413 Request too large` (TPM) | Prompt + `max_tokens` is above your per-minute limit. Lower `EXTRACTION_MAX_TOKENS` (try 3000). |
| `429 rate_limit_exceeded` | Wait a minute, or raise `pause` in `safe_convert`. |
| `Failed to parse tool call arguments` | Output cut off mid-JSON. Raise `max_tokens` within your limit. |
| `IProgress not found` warning | `pip install ipywidgets` and restart the kernel. Harmless otherwise. |
| `langchain-experimental is being sunset` | Deprecation warning only. Pin the working version in `requirements.txt`. |
| `CALL subquery ... deprecated` | Neo4j notice. The query still runs. |
| `NameError: name '...' is not defined` | A defining cell was not run after a restart. *Restart and Run All*. |

---

## Tech stack

Neo4j 5 (graph + vector index + fulltext index), LangChain (`langchain-neo4j`, `langchain-groq`, `langchain-huggingface`, `langchain-experimental`), Groq (`openai/gpt-oss-120b`), sentence-transformers, Pydantic, python-dotenv, JupyterLab.

## Possible next steps
- Replace the demo corpus with your own documents or a public dataset.
- Constrain the graph with an explicit schema (`allowed_nodes`, `allowed_relationships`) and measure the effect.
- Add an evaluation set: run each demo question on a graph built by each model and compare answers.
- Add a reranker or expand traversal to 2 hops for longer rule chains.

## Credits
The structure of notebook 2 follows a public video tutorial on hybrid GraphRAG with Neo4j and LangChain. This version was adapted to Groq with local embeddings, extended with robust extraction, detailed comments and solved exercises.
