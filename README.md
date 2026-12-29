## Anurag Shre

I work on systems for local LLM inference in Rust: agent runtimes, retrieval, and model execution under tight memory limits. I'm a Software Development Engineer at Geobucket Solutions.

Most of this work starts from a fixed hardware budget: a laptop with an RTX 3050 and 4 GB of VRAM. I care about where memory goes, what can run on the CPU instead, and how a system behaves when a model fails.

### Nyxia: local-first agent runtime (private)

Nyxia is an agent runtime I wrote in Rust, about 15K lines, that runs its models on my own machine. It answers questions from a local knowledge base and carries out multi-step tasks using file, shell, browser, PDF, and MCP tools. The same core serves a terminal REPL, one-shot CLI goals, and an Axum server with streamed responses.

```mermaid
flowchart LR
    UI["CLI / Axum server"] --> Core["Agent core (Rust, Tokio)"]
    Core --> Mem["Retrieval (CPU)"]
    Mem --> DB[("SQLite: graph, FTS5, embeddings")]
    MD["Markdown memory"] -->|"indexed into"| DB
    Core -->|"HTTP, SSE"| LLM["llama-server (GPU, 4 GB)"]
    Core --> Gate["Permission gate"]
    Gate --> Tools["Files, shell, browser, MCP"]
```

**Inference within 4 GB**

- Qwen3.5-4B in Q4_K_M runs in a separate `llama-server` process bound to localhost, so the model can be swapped without touching the runtime.
- The text profile uses flash attention, a Q8_0 KV cache, and a single slot to hold 16K context.
- A second profile loads the vision projector and drops to 4K context, with a more compact prompt to match.
- Reasoning mode is off by default. It can be requested, and the critic turns it on after a failed or aborted run.

**Retrieval and memory**

- Markdown files are the source of truth. SQLite holds a derived index of chunks, links, tags, and embeddings.
- Embeddings come from MiniLM-L6 on the CPU, which leaves all VRAM for the language model.
- The ranking score is 55% cosine similarity, 30% FTS5 BM25, and 15% recall frequency and memory tier. If that returns nothing, retrieval falls back to cosine similarity alone.
- Documents are split on headings, and sections longer than 1,800 characters are chunked further. For long PDFs only the opening pages and outline are indexed, and dedicated tools read the rest on demand.

**Execution loop**

- **Act:** up to 8 tool steps per attempt, and most tool output is truncated to 1,500 characters to protect the context window.
- **Assess:** deterministic checks plus a structured verdict from a model critic.
- **Adapt:** each run is logged, partial and failed runs produce a reusable rule, and the loop retries up to 5 times with the failure in context.
- A small compiler turns Markdown skills and playbooks into rules, tool recipes, and checks, each citing its source.
- An offline mode synthesizes stored notes in stages. Its output enters memory only after I review it.

**Control**

- Shell, file writes, web access, and MCP tools require approval and a stated hypothesis before they run.
- A loop breaker stops a run when a tool call is more than 0.92 similar to either of the previous two.
- MCP servers connect over stdio or streamable HTTP. Guest sessions get no memory or tools.

### [gentle-man](https://github.com/Sovereign-Immortal/gentle-man): transformers from scratch in Rust

A training, inference, and benchmarking pipeline built on Burn.

- A BPE tokenizer with a 3,000-token vocabulary, a 0.66M-parameter encoder, and a 1.07M-parameter causal decoder, trained on Parquet data loaded through Polars.
- In retrieval mode the encoder finds related context and the decoder continues from it, using temperature, top-k sampling, and repetition penalties.
- The benchmark reports latency, throughput, memory, and estimated cost. Generating 64 tokens took 320 ms on CPU and 192 ms on CUDA.
- This is an experiment in building the full pipeline. The encoder's reply-matching head is still near chance, and the repo records that alongside earlier tokenizer and decoding iterations.

### Currently studying

- **Hybrid sequence models:** how Mamba and Gated DeltaNet layers trade exact recall for fixed-size state.
- **KV-cache compression:** the effect of quantization and eviction on memory use and long-context quality.

### Stack

- **Language:** Rust
- **Inference and ML:** llama.cpp, GGUF quantization, Burn, CUDA, fastembed
- **Runtime and storage:** Tokio, Axum, SQLite FTS5, Polars, MCP
- **Environment:** Linux, Docker

### Contact

[Email](mailto:anuragshre2005@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anuragshre/)
