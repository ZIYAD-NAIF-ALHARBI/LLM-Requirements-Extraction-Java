# Large Language Models for Requirements Extraction from Source Code

## CCSW 325 — Research Project
### Part 3: Experimental Implementation, Evaluation, and Results

**Project Status:** Experimental implementation and evaluation completed. Research manuscript in preparation.

---

## 1. Project Overview

This project investigates the effectiveness of Large Language Models (LLMs) in extracting functional software requirements from Java source code.

The study compares two language models:

- Claude Opus 5.5
- GPT-OSS-120B

Two prompting strategies are evaluated:

- Basic Prompting
- Structured Prompting

The evaluation focuses on the correctness, completeness, precision, recall, and hallucination of generated functional requirements.

The experiments use the eTour Java benchmark, which provides source code, documented use cases, and traceability links.

## 2. Research Questions

**RQ1:** To what extent can LLMs extract accurate and complete functional requirements from Java source code compared with the original documented requirements?

**RQ2:** How does structured prompting affect the correctness and completeness of extracted requirements compared with basic prompting?

**RQ3:** How does requirements extraction performance differ between the two selected LLMs under the same experimental conditions?

## 3. Project Structure

The replication package is organized into four main stages.

### 01_Dataset_Preparation

Responsible for preparing the experimental dataset and research inputs.

Includes:
- Original eTour dataset
- Selected Java source files
- Pilot and main experiment samples
- Basic and structured prompts
- Original requirements and traceability links
- Reference mapping files
- Python sampling and validation scripts
- Dataset preparation report

Dataset summary:

| Item | Value |
|---|---:|
| Original Java files | 116 |
| Linked Java classes | 89 |
| Traceability links | 308 |
| Main sample | 30 classes |
| Pilot sample | 3 classes |
| Random seed | 42 |

The preparation package passed 61 automated structural checks with zero failures.

### 02_Implementation_Experiments

Responsible for executing the experiments and collecting model outputs.

Includes:
- Python execution scripts
- Model API integration
- Pilot experiment results
- Main experiment results
- Raw model outputs
- Structured requirements CSV files
- Execution summaries and logs
- Error and retry documentation

Execution summary:

| Experiment | Runs |
|---|---:|
| Planned main runs | 120 |
| Successful main runs | 118 |
| Failed main runs | 2 |
| Successful pilot runs | 12 |

The two failed main runs involved GPT-OSS-120B with CardBC.java under both prompting strategies.

Claude Opus 5.5 was used instead of the originally proposed Gemini model.

Python direct API calls were used for the experiments.

Original model outputs were preserved separately from processed requirements.

### 03_Human_Evaluation

Responsible for independently assessing the generated requirements.

Two reviewers participated in the evaluation.

The evaluation used four categories:

- **Match:** Code-supported requirements matching the reference documentation.
- **Extra:** Code-supported requirements not documented in the reference.
- **Wrong:** Requirements not supported by the analyzed source code.
- **Missing:** Documented behaviors supported by the source code but not recovered by the models.

Evaluation summary:

| Item | Value |
|---|---:|
| Classified generated requirements | 1,085 |
| Initial reviewer disagreements | 54 |
| Initial agreement | 95.02% |
| Cohen's Kappa | 0.9094 |
| Recorded missing behaviors | 32 |

All initial classification disagreements were resolved through reviewer reconciliation.

Original requirements and traceability links were reserved for evaluation and were not provided to the models as extraction inputs.

### 04_Metrics_Results_Analysis

Responsible for calculating and analyzing the experimental results.

Includes:
- Python metric calculation scripts
- Evaluation input CSV files
- Computed metrics and summary tables
- Comparison charts
- Results analysis report
- Supporting documentation

Five evaluation metrics were calculated:

1. Precision
2. Recall
3. F1-Score
4. Hallucination Rate
5. Code-Supported Correctness

The final comparison uses the 29 Java classes successfully processed under all four experimental conditions.

## 4. Experimental Results

The following results are based on the final reconciled human-evaluation dataset.

| Metric | Claude Basic | Claude Structured | GPT-OSS Basic | GPT-OSS Structured |
|---|---:|---:|---:|---:|
| Precision | 38.58% | 49.75% | 33.53% | 52.13% |
| Recall | 100.00% | 94.39% | 90.32% | 88.71% |
| F1-Score | 55.67% | 65.16% | 48.91% | 65.67% |
| Hallucination Rate | 4.75% | 0.00% | 13.77% | 1.90% |
| Code-Supported Correctness | 95.25% | 100.00% | 86.23% | 98.10% |

### Key Findings

- Structured prompting improved Precision and F1-Score for both models.
- Claude Opus 5.5 achieved an F1-Score of 65.16% with structured prompting.
- GPT-OSS-120B achieved an F1-Score of 65.67% with structured prompting.
- Structured prompting reduced hallucination rates for both models.
- Recall decreased under structured prompting for both models.

These findings indicate that prompt structure can substantially influence the quality and reliability of LLM-generated functional requirements.

## 5. Experimental Reproducibility

The replication package preserves the main experimental materials, including:

- Dataset preparation files
- Original experimental inputs
- Prompt templates
- Python execution scripts
- Raw model outputs
- Human evaluation records
- Reconciliation materials
- Metrics calculation scripts
- Supporting reports and documentation

The experiment followed these reproducibility principles:

- Fixed Java-class sample and random seed.
- Consistent prompt templates within each experimental condition.
- Independent extraction requests.
- Preservation of raw model outputs.
- Documentation of API failures.
- Independent human evaluation.
- Final comparison using common successfully processed classes.

API credentials are not included in the package.

For detailed execution instructions, refer to the README files in the corresponding project folders.

## 6. Limitations

The study has several limitations:

- Two GPT-OSS-120B requests failed due to API usage limits.
- CardBC.java was excluded from the final common-class comparison.
- The evaluation relies on human classification, which may involve subjective judgments.
- The experiments use one Java benchmark and a limited class sample.
- The findings are specific to the selected models, prompts, and experimental conditions.

Original raw outputs and execution logs are retained to support reproducibility.

## 7. Dataset Source

The experiments use the eTour dataset from the Fine-Grained Traceability Repository.

**Dataset Repository:**

https://github.com/tobhey/finegrained-traceability/tree/main/datasets/eTour

## 8. Complete Replication Package

The complete research replication package is available below.

[Download the Complete Replication Package](./LLMs_Requirements_Extraction_Final_Project.zip)

The ZIP archive contains the organized project materials for dataset preparation, experimental implementation, human evaluation, and metrics analysis.

## 9. Project Purpose

This repository supports the research study by providing the experimental implementation, evaluation materials, quantitative results, and supporting documentation.

The research manuscript is being developed based on the completed experimental work and its findings.

---
