# Discord Activities & Tutorials Guide Agent

A Retrieval-Augmented Generation (RAG) assistant that helps developers find information in the official Discord Activities and Tutorials documentation. The project uses LangChain, LangGraph, ChromaDB, BGE embeddings, BM25 hybrid retrieval, Ollama/Qwen3, and CLIP for documentation images.

## Project notebook

Open the project `.ipynb` notebook included in this repository in Google Colab. It contains the implementation, evaluation examples, execution traces, graph visualization, and bonus implementations.

## Architecture

### Text RAG pipeline

1. Collect selected Markdown/MDX files from the official `discord/discord-api-docs` repository (14 Activity documents and 4 Tutorial documents).
2. Parse front matter and clean MDX/JSX while preserving relevant links, images, and fenced code examples.
3. Split by Markdown heading hierarchy, then use token-aware recursive chunking with a 500-token target and 80-token overlap.
4. Generate normalized 384-dimensional embeddings with `BAAI/bge-small-en-v1.5`.
5. Store text chunks in ChromaDB using cosine distance.
6. Retrieve with BGE semantic search and BM25 keyword search, combined using Reciprocal Rank Fusion (RRF), with neighboring context expansion.

### Agent

LangGraph manages the tool-calling cycle. The final agent has four tools:

- `search_discord_docs` — search the indexed Discord Activities and Tutorials content.
- `get_time` — return the current date and time in the Africa/Cairo timezone.
- `get_discord_gateway_info` — query Discord's public Gateway endpoint.
- `get_discord_status` — query Discord's public service-status endpoint.

The notebook displays the final graph and includes traces showing tool selections, arguments, tool results, and final answers.

## Assignment deliverables

| # | Deliverable | Implementation |
|---|---|---|
| 1 | Chunking method and rationale | Markdown heading splitting followed by token-aware recursive splitting; 500-token target and 80-token overlap. |
| 2 | Chunk cleaning and rationale | MDX front-matter/JSX cleanup, link and image handling, with fenced code preservation validation. |
| 3 | Embedding model | `BAAI/bge-small-en-v1.5`, normalized 384-dimensional vectors. |
| 4 | Vector database and metric | ChromaDB with cosine distance. |
| 5 | Sample questions and returned context | Evaluation cases for CSP, Gateway Invalid Shard, time-only, Linked Roles plus time, and a no-tool greeting. Retrieved context and tool outputs are printed in the notebook. |
| 6 | LangGraph agent and graph | LangGraph agent with documentation and time tools, extended with two live Discord API tools; final graph visualization is included. |
| 7 | Agent traces | Traces include selected tool names, arguments, tool outputs, and final answers. |

## Bonuses

### Bonus 1 — Multimodal image embeddings

The notebook extracts local images referenced by the selected documentation, preprocesses supported image formats, generates CLIP image embeddings with `openai/clip-vit-base-patch32`, and stores them in a separate ChromaDB collection. Text-to-image retrieval is implemented. Retrieval ranking is a prototype and is not guaranteed to place the most relevant image first for every query.

### Bonus 2 — FastAPI application

The notebook creates a FastAPI application with:

- `GET /health` — service health check.
- `POST /chat` — sends a question to the LangGraph agent and returns its answer.

The service is started and tested inside the Colab runtime. It is not exposed publicly by a tunnel in this project.

### Bonus 3 — Live public API agent

The agent can fetch current public information from:

- Discord Gateway: `GET https://discord.com/api/v10/gateway`
- Discord Status: `GET https://discordstatus.com/api/v2/summary.json`

Both tools are tested directly through the agent, and the live-status tool is also tested through FastAPI.

## Run in Google Colab

1. Open the notebook in Google Colab.
2. Select a GPU runtime when available (the notebook falls back to CPU for supported embedding steps).
3. Run all cells from top to bottom.
4. Allow dependency installation, the Ollama installation/model download, and the first model initialization to complete.
5. Review the printed retrieval contexts, agent traces, graph visualization, image-search examples, and FastAPI tests.

The notebook installs `zstd` before Ollama when needed and uses an asyncio-based Uvicorn server startup pattern compatible with the tested Colab runtime. Internet access is required for repository cloning, package/model downloads, and live Discord API calls.

## Evaluation notes and limitations

The indexed RAG corpus is deliberately scoped to 18 selected Activity and Tutorial MDX documents. Consequently, not every Discord API reference topic is guaranteed to be present. In particular, the selected corpus does not contain the Gateway Close Events / Invalid Shard close-code entry used in one sample question. The expected safe behavior is to report that the retrieved documentation does not contain enough evidence, rather than guess a code or reconnection rule.

The Linked Roles tutorial page points to a companion sample repository; the selected MDX corpus itself may not include every environment-variable detail from that sample project. The notebook's evaluation trace exposes the retrieved context so this coverage limitation can be assessed.
