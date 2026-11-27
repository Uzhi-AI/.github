# YouZhi AI · KiDOP

Open-source Document Intelligence & High-Precision OCR Models, built for verifiable financial, scientific, and enterprise document parsing.

## Featured Project: KiDOP (Coming Soon · Apache-2.0)

**KiDOP** is a dual-path document parsing engine combining a compact **1.2B** end-to-end visual OCR model (**K-OCR-v3**) with a zero-GPU CPU native PDF engine (**Fitz + KTable**), delivering cell-level traceable Markdown, HTML TableGraph, and normalized bounding boxes.

### Official OmniDocBench v1.6_full Benchmark (1,651 Pages)

Evaluated with the official frozen scorer (`opendatalab/OmniDocBench@3a104526`, page-level macro average, single A10 GPU via vLLM 0.11.2, 0 empty outputs):

| Model | Params | Overall ↑ | Text Edit ↓ | Formula CDM ↑ | Table TEDS ↑ | Table TEDS-S ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **KiDOP (K-OCR-v3)** | **1.2B** | **97.91** | **0.0263** | **98.04** | **98.33** | **98.94** |
| **KiDOP Hybrid Dual-Scale** | **1.2B + 66M** | **97.88** | 0.0271 | **98.13** | 98.21 | **99.00** |

> Pre-release contamination & leakage audits are currently being finalized. Model weights, vLLM serving scripts, and full reproduction recipes will be published under **Apache-2.0**.

## Links

- **Hugging Face**: https://huggingface.co/YouZhi-Kingdomai
- **Organization**: Maintained by Shenzhen Kingdom YouZhi Technology Co., Ltd. (深圳市金证优智科技有限公司), Shenzhen, China.
