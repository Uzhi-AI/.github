# Kingdom AI

Open-source Document Intelligence & High-Precision OCR research and engineering, built for verifiable financial, scientific, and enterprise document parsing.

## Upcoming Open-Source Release (Apache-2.0)

We are preparing to open-source our compact **1.2B** end-to-end visual document parsing model, alongside vLLM serving support and full evaluation reproduction scripts.

### Official OmniDocBench v1.6_full Preview (1,651 Pages)

Evaluated with the official frozen scorer (`opendatalab/OmniDocBench@3a104526`, page-level macro average, single A10 GPU via vLLM 0.11.2, 0 empty outputs):

| Variant | Params | Overall ↑ | Text Edit ↓ | Formula CDM ↑ | Table TEDS ↑ | Table TEDS-S ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.2B Single-Model** | **1.2B** | **97.91** | **0.0263** | **98.04** | **98.33** | **98.94** |
| **1.2B + Dual-Scale Layout** | **1.2B + 66M** | **97.88** | 0.0271 | **98.13** | 98.21 | **99.00** |

> Pre-release contamination & leakage audits are currently being finalized. Model weights, official model naming, and full reproduction recipes will be published under **Apache-2.0**.

## Links

- **Hugging Face**: https://huggingface.co/YouZhi-AI
- **Organization**: Maintained by Shenzhen Kingdom YouZhi Technology Co., Ltd. (深圳市金证优智科技有限公司), Shenzhen, China.
