# Jafar Mahmoud | Research and Engineering

I develop AI applications and research multimodal evaluation. I completed an M.Eng. in Computer Science and Technology at Central China Normal University, where I studied how text and visual layout can be combined to assess student presentation slides.

[Research website](https://ijafarx.github.io/research-portfolio/) · [Engineering case studies](projects/README.md) · [ORCID](https://orcid.org/0009-0001-7609-0343)

## Start here

| If you want to see | Open |
| --- | --- |
| Runnable Python and tests | [Grouped Evaluation Lab](https://github.com/iJAFARx/grouped-evaluation-lab) |
| A browser demo of a human review workflow | [Reply review](https://ijafarx.github.io/research-portfolio/projects/reply-review-demo.html) |
| Public web projects and my contribution | [Engineering case studies](projects/README.md) |

## Research

### Multimodal assessment of presentation slides

**Robust Multimodal Assessment of Academic Presentation Slides with Token–Patch Cross-Attention**

Jafar Mahmoud and Xinguo Yu · IEEE IEIR 2026, Kuala Lumpur, Malaysia · pp. 1–6 · Supported by NSFC grant 62277022.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11839227) · [DOI 10.1109/IEIR71002.2026.11839227](https://doi.org/10.1109/IEIR71002.2026.11839227)

My master's thesis evaluated DeBERTa-v3-large and ViT-L/16 with token–patch cross-attention against a linear fusion baseline. I kept each of the 50 presentations in one split to reduce leakage across the 623 annotated slides. The training, validation and test sets contained 498, 62 and 63 slides, respectively. I ran five seeds, grouped five-fold cross-validation and paired bootstrap analyses.

| Evaluation set | Slides | Overall MAE | Pearson r |
| --- | ---: | ---: | ---: |
| Held-out test | 63 | 0.0188 | 0.9721 |
| External test | 24 | 0.0227 | 0.901 |

On the held-out set, cross-attention reduced overall mean absolute error by 21.3% relative to matched linear fusion. The external test covered six unseen presentations. Its small size limits conclusions about generalization. [Thesis summary and results](https://ijafarx.github.io/research-portfolio/#thesis)

### SlideAI and presentation feedback

I built SlideAI, a Flask prototype that combined Sentence-BERT for semantic analysis and YOLOv11 for layout detection, with slide-level feedback and report export.

[Try the synthetic slide feedback demo](https://ijafarx.github.io/research-portfolio/slide-feedback-demo.html). It shows how feedback changes between two versions of a fictional research slide using three transparent checks.

### Literature discovery and knowledge mapping

“AI Augmented Research Task Computing: Automating Literature Discovery and Knowledge Mapping,” IEEE IEIR 2025. [Paper record](https://doi.org/10.1109/IEIR67391.2025.11491242)

## Engineering

| Project | Contribution |
| --- | --- |
| [PixiPet AI](projects/README.md#pixipet-ai) | AI Product Manager · Product positioning, roadmap and React/FastAPI integration |
| [WhatsApp reply workflows](projects/README.md#whatsapp-reply-workflows) | Context-based draft generation and staff review |
| [Cascade Motors](projects/README.md#motorcycle-storefront) | WooCommerce catalog, product pages and quotation flow · [Live storefront](https://cascade-bike.store/) |
| [HIZETE product catalog](projects/README.md#hizete-product-catalog) | Searchable WordPress catalog, collection navigation and enquiries · [Live catalog](https://hizetegroup.com/materials/) |
| [Job Portal System](projects/README.md#job-portal-system) | MySQL-backed job listings, applicant profiles and administration |
