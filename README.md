# AqVault

**Private document AI that runs on your own computer. Answers from your case files, with the passage behind every point — and nothing ever uploaded.**

Website: **[aqvault.ch](https://aqvault.ch)** · Case study: **[cpojha.com/case-study/aqvault](https://cpojha.com/case-study/aqvault)** · Built by **[Chandra Prakash Ojha](https://cpojha.com)**

> This repository is an architecture overview. AqVault is a commercial product; the source code is private. It is currently in early access with Swiss law firms, by invitation.

---

## The problem

Lawyers and anyone bound by professional secrecy can't paste client files into ChatGPT or other cloud AI tools. And general AI tools invent facts and citations. AqVault answers both: everything runs locally, and every answer shows its evidence.

## How it works

```mermaid
flowchart LR
    F[Your files<br/>PDF · DOCX · XLSX · images] --> X[Extraction + OCR<br/>Tesseract]
    X --> I[Index<br/>SQLite FTS5 + embeddings]
    Q[Question] --> R[Hybrid retrieval<br/>Reciprocal Rank Fusion]
    I --> R
    R --> L[Local LLM<br/>llama.cpp, in-process]
    L --> A[Answer with citations]
    A --> V[Precision mode<br/>statement-level checks]
    V --> C[Ed25519-signed certificate]
    subgraph Device["Your computer — no network needed"]
        X
        I
        R
        L
        V
    end
```

## What's inside

- **100% on-device.** Extraction, OCR, embeddings, retrieval and the language model run inside the app. The model is llama.cpp embedded in the Rust binary. There is no cloud AI API in the codebase and no analytics or crash-reporting SDK.
- **Cited answers.** Hybrid retrieval — keyword search on SQLite FTS5 fused with semantic search via Reciprocal Rank Fusion. Every answer cites the exact passages it relies on.
- **Precision mode.** Splits an answer into statements and checks each against the documents. Figures, dates and the order of events are recomputed in code instead of trusted to the model; a small local NLI model and an evidence-quoting second pass handle the rest. Doubtful statements are flagged, not hidden.
- **Signed certificates.** A completed Precision run can produce an Ed25519-signed certificate.
- **Encrypted at rest.** The local store uses SQLCipher; licence keys are signed and verify offline.
- **Model choices on evidence.** Models are chosen against pre-registered criteria, and licences are checked for commercial use.

## Stack

**App:** Rust · Tauri 2 · React · Vite
**AI:** llama.cpp (via `llama-cpp-2`) · local embedding model · NLI model · Tesseract OCR
**Data:** SQLite FTS5 · SQLCipher
**Security:** Ed25519 · Argon2 · no telemetry
**Platforms:** Windows first

---

### About the builder

I'm **Chandra Prakash Ojha**, founder and sole engineer of AqVault. I also work as a fractional tech partner for startups — [cpojha.com](https://cpojha.com).

**Want early access?** → [aqvault.ch](https://aqvault.ch) · [hello@cpojha.com](mailto:hello@cpojha.com)
