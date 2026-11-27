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

## About breast density ratings

Every screening mammogram is assessed for breast density on the 4-point BI-RADS scale, from a value of A (almost all fatty tissue) to D (extremely dense tissue). In the event the breast density is assessed a C or D rating, the patient is automatically escalated to further testing and a diagnostic mammogram. This is because dense breast tissue reduces the sensitivity of the exam to detect cancerous cells.

More can be read about the BI-RADS breast density scale [here]([url](https://radiopaedia.org/articles/breast-density-classification?lang=us)).

## Team
Emily Ding
Jade Adams
Tamanno Maripova
