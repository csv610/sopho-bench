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

| Benchmark | Can modify? | License restrictions |
| --- | --- | --- |
| [AI2 ARC](https://huggingface.co/datasets/allenai/ai2_arc) | Yes | Attribution; indicate changes; share modified versions under compatible terms. |
| [BIG-Bench Hard](https://huggingface.co/datasets/maveriq/bigbenchhard) | Yes, provisionally | Retain copyright and license notices; check upstream task rights. |
| [Medical Meadow MedQA](https://huggingface.co/datasets/medalpaca/medical_meadow_medqa) | Unclear | Confirm original dataset permissions before redistribution. |
| [MedMCQA](https://huggingface.co/datasets/openlifescienceai/medmcqa) | Yes | Retain notices; indicate changes. |
| [MedQA](https://huggingface.co/datasets/bigbio/med_qa) | Unclear | Source declares unknown license; obtain permission. |
| [MedQA USMLE (4 options)](https://huggingface.co/datasets/GBaker/MedQA-USMLE-4-options) | Yes, provisionally | Attribute and indicate changes; verify upstream exam rights. |
| [MMLU](https://huggingface.co/datasets/cais/mmlu) | Yes | Retain copyright and license notices; check third-party rights. |
| [MMLU-Pro](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) | Yes | Retain copyright and license notices; check third-party rights. |
| [SciQ](https://huggingface.co/datasets/allenai/sciq) | Yes | Noncommercial only; attribution required. |
| [WinoGrande](https://huggingface.co/datasets/automated-research-group/winogrande) | Unclear | Exact source does not declare a license; verify upstream and wrapper rights. |
| [GPQA](https://huggingface.co/datasets/Idavidrein/gpqa) | Yes, restricted | Private use only for examples under access agreement; do not reveal examples online; attribution required. |
| [GSM8K](https://huggingface.co/datasets/openai/gsm8k) | Yes | Retain copyright and license notices. |
| [GSM-Plus](https://huggingface.co/datasets/qintongli/GSM-Plus) | Yes | Attribute, indicate changes, and share alike. |
| [IMO Geometry](https://huggingface.co/datasets/theblackcat102/IMO-geometry) | Yes, provisionally | Retain notices; verify original olympiad question rights. |
| [MathQA (MATH source)](https://huggingface.co/datasets/lighteval/MATH) | Unclear | Exact source license not verified. |
| [Medical Meadow Flashcards](https://huggingface.co/datasets/medalpaca/medical_meadow_medical_flashcards) | Unclear | Creative Commons variant unspecified; verify original flashcard rights. |
| [Medical Meadow WikiDoc Patient](https://huggingface.co/datasets/medalpaca/medical_meadow_wikidoc_patient_information) | Unclear | Creative Commons variant unspecified; check WikiDoc terms. |
| [MedicalQuestions](https://huggingface.co/datasets/fhirfly/medicalquestions) | Yes, provisionally | Retain copyright and license notices. |
| [MedicationQA](https://huggingface.co/datasets/truehealth/medicationqa) | Unclear | Source terms not verified. |
| [MedQnA Version 3](https://huggingface.co/datasets/joseagmz/MedQnA_version3) | Unclear | Source terms not verified. |
| [MedQUAD](https://huggingface.co/datasets/lavita/MedQuAD) | Unclear | Exact source and underlying medical content terms not verified. |
| [MetaMathQA](https://huggingface.co/datasets/meta-math/MetaMathQA) | Yes, provisionally | Retain notices; verify upstream question rights. |
| [MetaMathQA40K](https://huggingface.co/datasets/meta-math/MetaMathQA-40K) | Yes, provisionally | Retain notices; verify upstream question rights. |
| [SciBench](https://huggingface.co/datasets/xw27/scibench) | Unclear | Source permissions not verified. |
| SimpleQA (local JSON) | Unclear | Verify original source and license. |
| [TruthfulQA](https://huggingface.co/datasets/truthfulqa/truthful_qa) | Unclear | Exact source terms not verified in this review. |
| [AI2D](https://huggingface.co/datasets/lmms-lab/ai2d) | Unclear | Verify original diagram rights. |
| [BLINK](https://huggingface.co/datasets/BLINK-Benchmark/BLINK) | Unclear | Verify component dataset and image rights. |
| [Cauldron](https://huggingface.co/datasets/HuggingFaceM4/the_cauldron) | Conditional | Each component dataset has separate terms; attribute prompts. |
| [MathV360K](https://huggingface.co/datasets/Zhiqiang007/MathV360K) | Conditional | Mixed source licenses; verify each component before modification or redistribution. |
| [MMMU](https://huggingface.co/datasets/MMMU/MMMU) | Unclear | Verify original dataset and textbook image rights. |
| NEJM (local JSON) | Unclear | Verify publisher permissions for questions and images. |
| [ScienceQA](https://huggingface.co/datasets/derek-thomas/ScienceQA/blob/main/README.md) | Yes, restricted | Noncommercial research only; attribution and share-alike; card text is more restrictive than metadata. |

Audit progress: 33 of 51 recorded; remaining 18 unreviewed. Entries marked unclear require further verification. Modification permission does not automatically imply redistribution permission.
