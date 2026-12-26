# Selected engineering projects

[Portfolio website](https://ijafarx.github.io/research-portfolio/) · [Research and publications](../README.md)

| Project | Evidence |
| --- | --- |
| [WhatsApp reply workflows](#whatsapp-reply-workflows) | [Interactive demo](https://ijafarx.github.io/research-portfolio/projects/reply-review-demo.html) |
| [HIZETE product catalog](#hizete-product-catalog) | [Live catalog](https://hizetegroup.com/materials/) |
| [Cascade Motors](#motorcycle-storefront) | [Live storefront](https://cascade-bike.store/) |
| [PixiPet AI](#pixipet-ai) | AI product management and prototype integration |
| [Local project search](#local-project-search) | Codex-assisted integration case study |
| [Job Portal System](#job-portal-system) | Undergraduate application case study |

## PixiPet AI

**AI Product Manager · Hangzhou Bailing Technology · October 2025 – May 2026**

PixiPet AI helps people turn a pet photo into a stylized image or short video. Starting with a photo and a template lets users specify the scene without writing a prompt from scratch.

I led problem definition, product positioning and the initial roadmap. I compared more than ten AI products to decide which features to prioritize. I contributed to technical planning for diffusion models, LoRA and cloud GPU inference and worked with the engineering team on React and FastAPI integration.

[Academic portfolio entry](https://ijafarx.github.io/research-portfolio/#projects)

## WhatsApp reply workflows

**Business automation · Assisted drafting and review**

Customer inquiries often depend on earlier messages and product or order context. I worked on an internal workflow that brings the conversation and relevant references together so staff can prepare a reply and review it before sending.

The project covers draft generation, a review queue and account-scoped storage. Staff can check product details and adjust wording before a customer sees the reply.

[Try the reply review demo](https://ijafarx.github.io/research-portfolio/projects/reply-review-demo.html). Two fictional conversations show how a reviewer checks a suggested reply against available records, edits the wording, and marks it reviewed.

## Motorcycle storefront

**Cascade Motors · WordPress, WooCommerce, PHP and JavaScript**

Vehicle buyers need to compare models and request a quote before committing to an order. I worked on the WooCommerce catalog and customer-facing theme, including category pages, image galleries and product specifications. A companion plugin supports the quotation list and staff tools. Editors can update catalog content in WordPress.

Follow a listing from the storefront to the LX250R product page to see how the catalog, gallery and specifications fit together. Local development checks also covered responsive layouts and product routes.

[Live storefront](https://cascade-bike.store/) · [Example product page](https://cascade-bike.store/product/lx250r-motocross/)

## HIZETE product catalog

**Catalog engineering · WordPress and PHP**

I worked on a WordPress catalog that helps buyers find architectural materials by family, collection, or model. My contribution covered catalog organization, searchable product pages, and responsive navigation. I worked with structured product and category records so collection pages and search could point to the same product page.

The live catalog supports search, comparison, and a quotation list. For a concrete example, search for **40 Corrugated Grating** and open its product page to find the specifications and technical sheets.

[Public catalog](https://hizetegroup.com/materials/) · [Example product page](https://hizetegroup.com/fluted-wall-panels/FlutedWallPanel/115.html)

## Local project search

**Developer tooling · Python, SQLite full-text search, and Graphify**

I built a local search workspace with Codex to make it easier to find decisions and source material across software projects. The integration brings together a SQLite full-text index, project graphs, a local viewer, and read-only MCP tools. It uses [Graphify](https://github.com/Graphify-Labs/graphify) for graph extraction.

The search layer returns excerpts with a source location and keeps the current revision in search results. That matters when an old draft and its replacement both exist. I reran 11 search tests with fixtures covering revised documents, missing source files, and source locations in different formats. The integration and indexed workspace remain local.

## Job Portal System

**Undergraduate project · Web application and MySQL**

I developed an application with applicant profiles, searchable job listings and administrative functions. I also documented the requirements and user roles. This project was completed at Rathinam College of Arts & Science.
