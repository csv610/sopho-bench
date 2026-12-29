# SophoBench

![SophoBench title](images/sophotitle.png)

SophoBench is a benchmark integration and dataset standardization framework for evaluating large language models (LLMs) and vision-language models (VLMs). It adapts heterogeneous existing datasets, primarily from Hugging Face, into common evaluation inputs rather than claiming authorship of the original questions.

## Objectives

- Normalize dataset-specific columns into canonical question, choices (where applicable), image (where applicable), and reference answer fields.
- Present multiple-choice options using consistent alphabetical labels while preserving the correct answer mapping.
- Exclude unnecessary source columns from model inputs.
- Support a common evaluation workflow across medical, mathematical, scientific, general reasoning and multimodal datasets.

## Benchmark inventory

The repository contains **51 benchmark adapter scripts** across four categories, excluding shared utilities, configuration files and execution scripts. This is a source-code inventory, not a claim that every adapter has been independently validated or that all source datasets are distinct.

| Category | Directory | Adapters |
| --- | --- | ---: |
| Text multiple-choice (L-MCQ) | [LLM/MCQ](LLM/MCQ) | 10 |
| Text open-ended (L-OEQ) | [LLM/OEQ](LLM/OEQ) | 16 |
| Visual multiple-choice (V-MCQ) | [VLM/MCQ](VLM/MCQ) | 8 |
| Visual open-ended (V-OEQ) | [VLM/OEQ](VLM/OEQ) | 17 |
| **Total** | | **51** |

### Text multiple-choice

AI2 ARC, BIG-Bench Hard, Medical Meadow MedQA, MedMCQA, MedQA, MedQA USMLE (4 options), MMLU, MMLU-Pro, SciQ, WinoGrande.

### Text open-ended

GPQA, GSM8K, GSM-Plus, IMO Geometry, MathQA, Medical Meadow Flashcards, Medical Meadow WikiDoc Patient, MedicalQuestions, MedicationQA, MedQnA Version 3, MedQuAD, MetaMathQA, MetaMathQA40K, SciBench, SimpleQA, TruthfulQA.

### Visual multiple-choice

AI2D, BLINK, Cauldron, MathV360K, MMMU, NEJM, ScienceQA, WorldMedQA.

### Visual open-ended

Animals, Camaou, CAPTCHA, KvasirVQA, MathVision, MathVista, MedTrinity25M, OlympiadBench, OlympicArena, PD12M, RealWorldQA, ROCO Radiology, SLAKE, TheoremQA, VisIT-Bench, VLMsAreBlind, VQA-RAD.

Names and categories reflect the repository's adapter filenames and directory organization, not necessarily the original datasets' native task formats.

## Canonical evaluation interface

The intended logical fields are:

| Field | Purpose |
| --- | --- |
| Question | Text supplied to the model |
| Choices | Ordered answer options for multiple-choice tasks |
| Image | Visual input for multimodal tasks |
| Answer | Reference answer used for evaluation, not included in the model prompt |

Source dataset identifiers, original record IDs, revisions, splits and licenses should be retained as provenance metadata where available. Exact output fields and supported splits may vary by adapter.

## Repository structure and workflow

The four benchmark directories contain dataset-specific adapters, shared settings and category-level runner scripts. Common modules include `dataset_handler.py`, `dataset_run_util.py`, `task_list.py`, `model_query.py` and `llmjudge.py`.

The task interface supports saving normalized questions with reference answers and generating model answers. Dependencies are listed in [requirements.txt](requirements.txt). Review the relevant adapter and category settings before execution.

## Validation and reproducibility

Before reporting benchmark scores, verify source dataset revisions and splits, question and image preservation, answer-option alignment, missing-value handling and the scoring method. Open-ended reference answers may require semantic evaluation and independent review. Adapter correctness, source licensing and runtime compatibility have not been established by this inventory alone.

## Attribution and licensing

Original datasets remain attributable to their respective creators. Each dataset's original license and access conditions apply; inclusion of an adapter does not imply permission to redistribute its data. Consult the original dataset card before reuse or publication.

![SophoBench overview](images/sopho.png)

## Dataset licensing audit

| Dataset | Declared license | Can modify? | Can redistribute modified data? | Conditions |
| --- | --- | --- | --- | --- |
| [AI2 ARC](https://huggingface.co/datasets/allenai/ai2_arc) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Yes | Yes | Attribution, indicate changes, share alike; commercial use permitted. |
| [BIG-Bench Hard](https://huggingface.co/datasets/maveriq/bigbenchhard) | MIT (declared) | Yes | Yes, subject to upstream rights | Retain copyright and license notices; check underlying task rights and upstream Apache-2.0 obligations where applicable. |
| [Medical Meadow MedQA](https://huggingface.co/datasets/medalpaca/medical_meadow_medqa) | Not explicitly declared on dataset card | Unclear | Not verified | Derived from MedQA; confirm upstream data rights before redistribution. |

Audit progress: 3 of 51 adapters reviewed (2026-12-29). Remaining adapters are unverified. Permissions summarize declared licenses, not independent clearance of third-party content rights.
