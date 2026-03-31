# PDF Scanner Benchmark

This project evaluates different document parsing tools using a consistent, cost-aware, and performance-based framework. The goal is to support tool selection and reusable workflows for broader GenAI/parsing/RAG initiatives.

---

# Project Structure

```
/PDF-scanner-benchmark/
│
├── notebooks/
│   ├── 00_setup_and_config
│   ├── 01_load_documents
│   ├── 02_run_databricks_parser
│   ├── 03_run_azure_parser
│   ├── 04_run_textract_parser
│   ├── 05_run_tesseract_parser
│   ├── 06_run_unstructured_parser
│   ├── 07_normalize_outputs
│   ├── 08_score_metrics
│   ├── 09_compare_results
│
├── configs/
│   ├── parser_settings.yaml
│   ├── file_manifest.yaml
│   ├── metric_settings.yaml
│
├── data/
│   ├── raw_pdfs/
│   ├── ground_truth/
│   ├── manifests/
│
├── outputs/
│   ├── raw_parser_outputs/
│   ├── normalized_outputs/
│   ├── metrics/
│   ├── comparison_tables/
│
├── utils/
│   ├── config_loader.py
│   ├── timing_helpers.py
│   ├── schema_helpers.py
│   ├── logging_helpers.py
│
└── README.md
```

---

# Folder Descriptions

## notebooks/

Contains the main workflow notebooks for running parsing tools, normalizing outputs, computing metrics, and comparing results.

## configs/

Holds configuration files for parser settings, file paths, and evaluation parameters.

## data/

Stores input documents and ground truth labels.

* `raw_pdfs/`: Source PDF documents
* `ground_truth/`: Labeled extraction results
* `manifests/`: Metadata about document set

## outputs/

Stores results generated during evaluation.

* `raw_parser_outputs/`: Direct outputs from each tool
* `normalized_outputs/`: Standardized outputs for comparison
* `metrics/`: Computed evaluation metrics
* `comparison_tables/`: Final comparison summaries

## utils/

Shared helper functions for configuration loading, timing, schema handling, and logging.

---

# Workflow Overview

1. Load and register documents
2. Run each parsing tool on the same dataset
3. Normalize outputs into a common schema
4. Compare outputs against ground truth
5. Compute evaluation metrics
6. Aggregate and compare results across tools

---

# Key Evaluation Metrics

## Parsing

* Header Extraction Accuracy
* Line Item Accuracy
* Parse Success Rate
* Latency per Document
* Cost per Document

---

# Owner

Hira Stanley
West Monroe
