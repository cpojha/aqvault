# AqVault

**Legal AI for Swiss law firms that runs on your own computer. Every statement checked against the file. Every answer signed.**

Website: **[aqvault.ch](https://aqvault.ch)** · Contact: **[support@aqvault.ch](mailto:support@aqvault.ch)** · AqVault by Aq Labs

> This repository is an architecture overview. AqVault is a commercial product; the source code is private. It is in early access with Swiss law firms, by invitation.

---

## The problem

Lawyers bound by professional secrecy can't paste client files into cloud AI tools, and general AI tools invent facts and citations. AqVault runs on the lawyer's own computer, answers from the client's own files, and shows the passage behind every point. Your documents never leave the computer.

## How it works

```mermaid
flowchart LR
    F[Your files<br/>PDF · DOCX · XLSX · images] --> X[Extraction + OCR<br/>ocrs, in-process]
    X --> I[Index<br/>SQLite FTS5 + embeddings]
    Q[Question] --> R[Hybrid retrieval<br/>Reciprocal Rank Fusion]
    I --> R
    R --> L[Local language model<br/>llama.cpp, in-process]
    L --> A[Answer with citations]
    A --> V[Precision mode<br/>statement-level checks]
    V --> C[Ed25519-signed certificate]
    subgraph Device["Your computer"]
        X
        I
        R
        L
        V
    end
```

## What's inside

- **On-device processing.** Extraction, OCR, embeddings, retrieval and the language model run inside the app (llama.cpp embedded in the Rust binary). There is no cloud AI API in the codebase and no analytics or crash-reporting SDK. The network is used only to download models you choose.
- **Cited answers.** Keyword search on SQLite FTS5 fused with semantic search via Reciprocal Rank Fusion. Every answer cites the passages it relies on, labelled by page.
- **Precision mode.** Splits an answer into statements and labels each one against the client's file. Figures, dates and the order of events are recomputed in code rather than trusted to the model; a small local verifier and an evidence-quoting second pass handle the rest. Doubtful statements are flagged, not hidden.
- **Signed certificates.** A completed Precision run produces an Ed25519-signed certificate that can be checked later.
- **Encrypted at rest.** The local library uses SQLCipher; licence keys are signed and verify on the device.
- **Swiss Law Pack.** OR, ZGB, StGB, DSG, BankG and FinfraG, cited beside the client's own documents.
- **Model choices on evidence.** Models are chosen against pre-registered criteria, and licences are checked for commercial use.

## Stack

**App:** Rust · Tauri 2 · React · Vite
**AI:** llama.cpp (via `llama-cpp-2`) · local embedding model · local verifier model · ocrs
**Data:** SQLite FTS5 · SQLCipher
**Security:** Ed25519 · Argon2 · no telemetry
**Platforms:** Windows first; macOS (Apple Silicon) and Linux in early access
**Languages:** German, French and English documents

---

**Early access for Swiss law firms:** [aqvault.ch](https://aqvault.ch) · [support@aqvault.ch](mailto:support@aqvault.ch)
