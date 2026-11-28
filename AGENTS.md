# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A plain-Markdown knowledge base about MediCapture (medical imaging company) and its devices, mainly the MVR/MTR medical video recorders, plus MSP smart panels, MTS monitors, MVC410 converter and MVX441 video matrix. There is no code, build, lint or test. The content is written to be retrieved by an AI support/sales assistant (see the `> Audience:` header in `matrix-mvx441.md`). Each file is fetched raw from GitHub:

`https://raw.githubusercontent.com/medicapture-europe/smartai-content/refs/heads/main/<file>`

## How the pieces fit

- `content.txt` is the routing index. It has one paragraph per document: the raw URL plus a keyword-dense summary of what the document covers. The assistant uses it to pick which file to fetch, so **when you add a topic to a document, or add, rename or remove a document, update its paragraph in `content.txt` too** (past commits do this, e.g. `dc11913`). Renaming a file breaks its published URL.
- `MVR_Shortcut_keys.md` currently has no entry in `content.txt`. Its shortcut-key content is covered by `recorder-features.md`.
- `tmp/` holds drafts that are not indexed (`recorders.md`, `study-timeline.md`).
- `Physical Properties and Device Packaging Specifications-metric.csv` stores the per-model physical, packaging, GTIN, GMDN and EMDN data. Rows are attributes and columns are models. `company.md` refers to it.

## Content conventions

- The model lineup and its marketing names (MVR400 = "MVR Lite", MVR409 = "MVR Pro", MVR420 = "MVR", MTR133/156/245W, MSP156/245W, MTS101/156, MVC410 = "MVC Pro SDI to HDMI") appear in several files. A fact such as monitor compatibility or the PHI return policy often lives in more than one document (for example, the MTS101 change in `99ad363` touched both `MVR_MTR_MSP_phisical.md` and `otherProducts.md`). Grep the whole repo before you change a spec, so the documents stay consistent.
- Documents are self-contained, so a retriever can answer from a single file: numbered `##` sections, bold key terms, and explicit model applicability ("MTR133, MTR156, MVR436 only").
- Files mix CRLF and LF line endings. Keep each file's existing endings when you edit it.
- Commit messages are short topic slugs (`mvx441`, `matrix_latency`) or one-line summaries.
