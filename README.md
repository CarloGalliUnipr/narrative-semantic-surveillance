# SemNet narrative surveillance — corrected longitudinal semantic network pipeline

This repository contains the corrected proof-of-concept pipeline for longitudinal semantic analysis of illness narratives used in the manuscript **Toward Narrative-Based Oral Health Surveillance: A Relational Computational Framework for Longitudinal Analysis of Illness Narratives**.

The pipeline models paired illness narratives as evolving semantic ecologies through two complementary layers:

1. **Associative semantic graphs** based on ontology-guided concept detection, three-sentence sliding context windows, raw co-occurrence filtering, and PPMI weighting.
2. **Contextual semantic drift audit** based on `all-mpnet-base-v2` sentence embeddings, cosine similarity between phase-specific contextual profiles, and explicit sparse-data interpretation gates.

The current package reflects the latest corrected implementation, in which graph edges are retained only when raw co-occurrence count is at least 2, contextual drift is retained as an audit output, and drift findings are not admitted for substantive interpretation unless minimum context-count thresholds are met.

## Repository structure

```text
.
├── notebooks/
│   └── new_semnet_corrected_pipeline.ipynb
├── src/
│   └── semnet_pipeline_extracted.py
├── outputs/
│   └── run_corrected_pipeline/
│       ├── tables/
│       ├── figures/
│       ├── graphs/
│       └── logs/
├── docs/
│   ├── manuscript_current.docx
│   ├── appendix_A_workflow.docx
│   └── appendix_B_results.docx
├── data/
│   └── README.md
├── requirements.txt
├── environment.yml
├── CITATION.cff
└── LICENSE
```

## Main run outputs

The latest corrected run is included under `outputs/run_corrected_pipeline/`.

Important tables include:

- `longitudinal_node_edge_summary.csv`
- `community_migration_table.csv`
- `centrality_migration_table.csv`
- `contextual_drift_corrected.csv`
- `contextual_drift_audit_table.csv`
- `validation_overall_scores.csv`
- `run_summary.csv`
- `output_manifest.csv`

Important figures include:

- `T1_semantic_network.jpeg`
- `T2_semantic_network.jpeg`
- `ego_T1_anxiety.jpeg`
- `ego_T2_anxiety.jpeg`
- `n_confound_diagnostic.jpeg`
- `synthetic_drift_validation.jpeg`

## Reproducing the analysis

Install dependencies:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Then open and run:

```text
notebooks/new_semnet_corrected_pipeline.ipynb
```

The notebook embeds the synthetic T1/T2 interview texts directly, so it can run without uploading additional data. For real patient narratives, replace the embedded texts in the input block and review the ontology before running the pipeline.

## Corrected methodological settings

- Local co-occurrence window: 3 analytical sentences
- Minimum raw edge count: 2
- Edge weighting: positive pointwise mutual information, PPMI
- Community detection: Louvain clustering
- Contextual embedding model: `sentence-transformers/all-mpnet-base-v2`
- Exploratory contextual drift gate: at least 3 contexts in each phase
- Primary contextual drift gate: at least 5 contexts in each phase
- Interpretation of sparse drift: computed values retained for audit, but not admitted as substantive findings

## Epistemic status

The included corpus is synthetic and intentionally small. The repository demonstrates pipeline behavior and interpretive safeguards; it does not provide clinical or anthropological validation of periodontal illness trajectories. Applications to real longitudinal patient narratives require ethical approval, source-text review, clinical/contextual interpretation, and ontology validation.
