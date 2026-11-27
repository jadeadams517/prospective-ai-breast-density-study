# Prospective AI Breast Density Classification Study

<img width="615" height="341" alt="Captura de pantalla 2026-11-27 a la(s) 5 30 16 p m" src="https://github.com/user-attachments/assets/ad12e205-ddfe-4dac-9cb2-c39a6aa4e867" />


## Overview

This project proposes a prospective study of an AI model that classifies breast density on screening mammograms. The AI model would be trained on the public CBIS-DDSM dataset, then tested on mammograms and compared to clinician assessments. Clinician perceptions of the tool would be collected through a Likert-scale survey built in REDCap. This proposal is modeled for an academic medical center like Memorial Sloan Kettering Cancer Center.

## Repository Contents

<pre>
.
├── README.md
├── final_presentation.pdf          # Final presentation slide deck
├── main_notebook.ipynb             # Exploratory analysis of the training data
├── redcap_survey_screenshot.png    # Screenshot of the clinician-facing side of the survey to complete.
├── data/
│   └── cbis-ddsm/                  # CBIS-DDSM files used by the notebook
└── redcap_development/
    ├── survey_design_screenshot.png # Screenshot of the questions in the REDCap administrator
    └── mycap_intro_page.png         # Screenshot of the intro page seen via a cellphone
    └── mycap_questions_page.png         # Screenshots of the survey questions via cellphone
</pre>

## Data Source

The CBIS-DDSM (Curated Breast Imaging Subset of the Digital Database for Screening Mammography) is a publicly available mammogram dataset. It is publicly available through The Cancer Imaging Archive (TCIA) - [Link here](https://www.cancerimagingarchive.net/collection/cbis-ddsm/). It includes BI-RADS breast density annotations along with lesion labels and pathology.

## Team
Emily Ding
Jade Adams
Tamanno Maripova
