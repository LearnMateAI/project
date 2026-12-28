# Data licence

The source code in this repository is released under the MIT License (see `LICENSE`).

The **generated pairs and annotations** listed below are released under the
**Creative Commons Attribution 4.0 International licence (CC BY 4.0)**:
<https://creativecommons.org/licenses/by/4.0/>. You may share and adapt them for any
purpose, provided you give appropriate credit, link to the licence and indicate changes.

## What CC BY 4.0 covers

| Material | Location |
|---|---|
| Generated legal question-answer pairs and summaries | `model-Thevindu/02_finetuning/sample_data/` |
| Model predictions on the held-out test splits | `model-Thevindu/03_testing_and_versioning/eval_predictions/` |
| Pipeline reports, manifests and the model version registry | `model-Thevindu/01_dataset_pipeline/reports/`, `model-Thevindu/01_dataset_pipeline/manifests/`, `model-Thevindu/03_testing_and_versioning/version_registry.csv` |
| Benchmark result files | `integrated-backend/data/eval_results/` |

## What it does not cover

- **Source text quoted inside those files.** Many records quote an excerpt of the statute
  they were generated from. Official Sri Lankan legislative texts are excluded from copyright
  by section 8(b) of the Intellectual Property Act, No. 36 of 2003. Text taken from secondary
  transcriptions (CommonLII, LankaLaw, SriLankaLaw.lk) may also be subject to those sites'
  terms of use; check them before redistributing the excerpts in bulk. The sources are listed
  in `model-Thevindu/01_dataset_pipeline/manifests/target_corpus_manifest.csv`.
- **The evaluation textbook.** `integrated-backend/eval/corpus.py` downloads *Business Law I
  Essentials* (OpenStax, LibreTexts edition), which is CC BY-NC-SA 4.0. It is not
  redistributed here and keeps its own licence.
- **Course documents, notes, papers and screenshots** (`paper/`, `screenshots/`,
  `integrated-backend/data/Company-law-part1-notes.pdf`, and the synthetic sample PDFs under
  `model-Thevindu/01_dataset_pipeline/data/sample_pdfs/`). All rights reserved by their authors.
- **Model weights.** Base models are used under their own licences (Qwen, Llama 3.2
  Community License, Apache-2.0 sentence-transformers models). Adapter configuration files
  follow the licence of their base model.
- **Third-party components** bundled or downloaded at build time keep their own licences.

## How to cite

> The LearnMate AI authors (2026). LearnMate AI generated legal study pairs and evaluation
> results. Licensed under CC BY 4.0.

The legal pairs were written by gpt-4o-mini from statute excerpts; see
`model-Thevindu/README.md` for how every file was produced. Nothing in these files is legal
advice.
