# MosiPay Cross-Border Analytics Challenge
## ICD 5021 – Big Data Privacy

**Student:** Kampamba Nsofu  
**Programme:** MSc Data Science and Big Data  
**Institution:** Mulungushi University

This repository contains the reproducible Google Colab implementation and supporting academic evidence for the MosiPay assessment. The work is organised around Questions 1–6 (Q1–Q6).

## Repository contents

```text
.
├── README.md
├── .gitignore
├── notebook/
│   └── 202609988_Kampamba_Nsofu_ICD_5211.ipynb
├── report/
│   └── MosiPay_ICD5021_Consolidated_Assessment_Report.docx
└── submission/
    └── Kampamba_Nsofu_ICD5021_Final_Q1_Q6_20261123_140546.zip
```

The final ZIP contains the selected Q1–Q6 evidence, together with its manifest and exclusion report. The archive is a supporting evidence package; the notebook is the executable implementation.

**Public GitHub repository:**  
https://github.com/ictnsofu/202609988_Kampamba_Nsofu_ICD_5211_Big_Data_Privacy

## Reproducing the notebook in Google Colab
**Direct Google Colab link:**

[Open the ICD 5211 assessment notebook in Google Colab](https://colab.research.google.com/github/ictnsofu/202609988_Kampamba_Nsofu_ICD_5211_Big_Data_Privacy/blob/main/notebook/202609988_Kampamba_Nsofu_ICD_5211.ipynb)

The notebook is publicly accessible through the GitHub repository.
1. Open the notebook in this repository.
2. Select **Open in Colab** (or download the `.ipynb` file and upload it to Google Colab).
3. Select **Runtime → Run all**.
4. When prompted by the notebook's data-ingestion cell, upload the assessment-supplied CSV using this exact filename:

   `Synthetic_TymeBank_Host_Data_500_Rows.csv`

5. Allow the notebook to execute from the first cell to the final cell. The notebook creates its working directories and derived outputs under `/content/mosipay_q1/output`.
6. Review the printed test results and generated evidence folders after execution.

The source CSV is not included in this repository by default. The lecturer should use the original assessment-supplied file. The notebook validates the expected filename and is designed to preserve the original source while creating separate derived outputs.

## Environment

The implementation is designed for Google Colab. The notebook uses Python, pandas and NumPy, and installs the Python `graphviz` package in the notebook where required. Colab provides the interactive file-upload mechanism used by the ingestion cell.

For reference, the principal Python packages used include:

- `pandas`
- `numpy`
- `graphviz`
- Python standard-library modules including `pathlib`, `hashlib`, `json`, `csv`, and `datetime`

The notebook itself is the authoritative record of setup and execution steps.

## Scope and interpretation

- The dataset is a synthetic teaching dataset.
- HMAC tokenisation, AES-GCM encryption, access-control/DLP/audit experiments, de-identification, synthetic-data evaluation and differential-privacy mechanisms are implemented as local coursework exercises.
- The Q6 masked-sum and dropout exercises are pedagogical simulations. They are not production secure-aggregation or SMPC implementations.
- The Q1 architecture and Q6(e) PET controls are design proposals. No production cloud platform or production PET protocol is claimed to have been deployed.
- A successful notebook test demonstrates the behaviour tested under the stated assumptions; it is not a general security certification or proof of anonymity.
- Restricted account-level partitions, detailed disclosure-risk records, secrets and credentials must not be committed to this repository.

## Evidence and report

The consolidated report explains the methods, results, assumptions, limitations and distinction between implemented coursework experiments and proposed production architecture. The evidence archive contains selected artefacts for Q1–Q6. Its structural verification was completed in the Colab workflow. The archive contains selected assessment evidence and excludes identified restricted account-level partitions and other designated restricted artefacts..

## Academic integrity

This repository is submitted for academic assessment. The student remains responsible for understanding and being able to explain the notebook, its design decisions, test cases, results and limitations, including any permitted external assistance in accordance with the University's academic-integrity requirements.
