# KingdomAI (优智科技)

**Open-Source Document Intelligence & High-Precision OCR Model Family (Apache-2.0)**

KingdomAI builds compact, verifiable, production-ready document intelligence models and SDKs — delivering traceable structured Markdown and JSON with block- and cell-level visual grounding for LLMs, RAG knowledge bases, and agentic applications across **NVIDIA GPUs (CUDA)** and **Huawei Ascend & domestic AI accelerators**.

## Open-Source Model Family

| Model | Architecture | Positioning | Status |
| :--- | :--- | :--- | :---: |
| **[Uzhi-OCR-Prism 3.2](https://github.com/Uzhi-AI/uzhi-ocr-prism)** ([Weights](https://huggingface.co/Uzhi-AI/Uzhi-OCR-Prism-3.2)) | Unified Two-Stage VLM (`1.2B`) | **Peak Complex-Table & Born-Digital Precision**: ultra-dense merged tables, **cell-level pixel coordinates & 14-class semantics**, formulas, chemical SMILES & domain customization | **Released Now** |
| **[Uzhi-OCR-Luma 3.1](https://github.com/Uzhi-AI/uzhi-ocr-luma)** ([Weights](https://huggingface.co/Uzhi-AI/Uzhi-OCR-Luma-3.1)) | Innovative `1.5-Stage` VLM (`0.85B`, Single-Model) | **Speed, Anti-Degradation, Finance, Chart & Value Champion**: up to `10×+` faster than 2-stage (`1.00×` VLM call on routine pages, switchable `pure_1pass`), mobile photos, skewed/blurry/red-stamped scans, charts & high-throughput RAG | **Released Now** |
| **Uzhi-OCR-Zero** | Pure-CPU / Zero-GPU Engine | Zero-GPU cross-platform parser natively supporting **both born-digital PDFs and scanned documents** | *Coming Soon* |

> **Twin-Star Selection**: Default to **[Uzhi-OCR-Luma 3.1](https://github.com/Uzhi-AI/uzhi-ocr-luma)** for high-throughput RAG, mobile camera photos, blurred/stamped financial scans, charts, and long PDFs; use **[Uzhi-OCR-Prism 3.2](https://github.com/Uzhi-AI/uzhi-ocr-prism)** for ultra-dense merged tables, chemical SMILES, and **cell-level pixel traceability**.

## Links

- **GitHub Organization**: [https://github.com/Uzhi-AI](https://github.com/Uzhi-AI)
- **Hugging Face**: [https://huggingface.co/Uzhi-AI](https://huggingface.co/Uzhi-AI)
- **Official Website**: [https://uzhi-ocr.kingdomai.com](https://uzhi-ocr.kingdomai.com)
- **Company Website**: [https://www.kingdomai.com](https://www.kingdomai.com)
- **Maintained by**: KingdomAI (优智科技)
