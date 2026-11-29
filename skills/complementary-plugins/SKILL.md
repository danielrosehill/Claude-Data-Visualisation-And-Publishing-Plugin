---
name: complementary-plugins
description: List and install plugins that complement data-visualisation-and-publishing: data-utils, document-to-markdown.
---

# Complementary plugins

Plugins that split a job with `data-visualisation-and-publishing` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `data-utils` | `danielrosehill` | Data cleaning, enrichment, restructuring, packaging, documentation and first-pass analysis (correlations, PII flagging, anomalies, dictionaries) for tabular and JSON datasets (no visualisation) | https://github.com/danielrosehill/Data-Utils-Plugin |
| `document-to-markdown` | `danielrosehill` | Convert PDFs to clean Markdown, chunk into logical sections (chapters, indexes, appendices), and extract embedded tables to CSV | https://github.com/danielrosehill/document-to-markdown-plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install data-utils@danielrosehill
   claude plugins install document-to-markdown@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- document-to-markdown extracts tables from documents, data-utils cleans and analyses them, data-visualisation-and-publishing charts the findings.
