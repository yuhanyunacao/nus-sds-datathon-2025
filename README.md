# nus-sds-datathon-2025
# GRADSG Survey Analysis | NUS SDS Datathon 2025
## Overview
This project analyses survey data provided by GRADSG to understand undergraduate perceptions of the organisation as a potential employer and identify opportunities to improve survey design. Our team combined exploratory data analysis, feature engineering, supervised and unsupervised machine learning, and an LLM-oriented question-answering workflow to produce recruitment insights and survey recommendations.
The following was submitted to NUS Statistics and Data Science Society Datathon 2025. Our report highlights important data-quality and survey-reliability limitations. Findings should therefore be interpreted as exploratory associations.

## Objectives
1. Identify respondent characteristics and priorities associated with employer attractiveness.
2. Segment respondents by their motivations for applying to an organisation.
3. Investigate survey completion patterns, redundant response options, and relationships between survey questions.
4. Explore a query-processing workflow for producing analytical and prescriptive answers from the analysed data.

## Methodology
### 1. Data preparation and exploratory data analysis
* Renamed columns and removed fields not needed for the analysis, including IP address and geographical coordinates.
* Converted categorical variables and one-hot encoded multiple-choice responses.
* Examined response distributions, demographic breakdowns, attractiveness scores, survey completion, and correlations between answer options.

### 2. Supervised learning
* Used a Random Forest Classifier to examine feature importance in relation to employer attractiveness.
* Trained Logistic Regression and Random Forest classifiers to predict respondents' primary job-application motivation from their answers about what they wished to learn about the organisation.
* Compared predictive performance and interpreted low accuracy as evidence of weak predictive relationships between the selected survey questions.

### 3. Unsupervised learning
Applied K-Means clustering to motivation-related responses to explore three respondent segments: career-growth focused, meaningful-impact focused, and respondents with mixed priorities.

### 4. LLM-oriented query processing
The team's proposed workflow separates questions by:
* Intent: analytical (statistical questions) or prescriptive (recommendations).
* Subject: survey results or survey design.
A classifier selects the relevant prompt template and analysed data to provide context to an LLM. The report describes prompt grounding and an iterative refinement process. This component is part of the team project; individual implementation responsibilities should be credited separately.

## Key findings
| Finding | Reported result |
| --- | --- |
| Average employer attractiveness | **6.28/10** |
| Respondents interested in available roles | **76.5%** |
| Respondents interested in career progression | **75.1%** |
| Respondents interested in compensation and benefits | **64.4%** |
| Logistic Regression accuracy for predicting application motivation | **36.5%** |
| Random Forest accuracy for the same prediction | **30.2%** |
| K-Means respondent segments | **3 clusters** |

The analysis found differences in employer attractiveness across academic disciplines and years of study. Feature-importance analysis highlighted interest in compensation, work-life balance, and career progression. Clustering suggested distinct groups motivated by career growth, meaningful work, or a mix of other considerations.

Survey analysis also identified substantial incomplete-response patterns and weak predictive relationships between selected questions. These observations motivated recommendations to refine survey options, introduce explanatory follow-up questions, and add response-consistency checks.

## Suggestions from the team
* Tailor recruitment communications to different student segments and emphasise the employer attributes they value.
* Communicate career opportunities, compensation, work-life balance, and development pathways more clearly.
* Revise low-information survey options and add questions that clarify why respondents make particular choices.
* Improve response-quality checks before using the survey for high-stakes decisions.

## Limitations
* The report identifies survey reliability and completion issues, limiting confidence in broad generalisations.
* Predictive accuracies of 36.5% and 30.2% were low; the models should not be presented as reliable predictors of individual motivations.
* The report does not specify all model-validation details or a reproducible evaluation pipeline. These should be checked against the original notebooks before adding stronger performance claims.

## Repository contents
.
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    └── sds_datathon_2026.ipynb 

## Team and contributions
Team members: Ava Lak Sze Leng, Joshua Lucius Lim Shao Po, Mico Hsu Hsin Yu, Cao Yuhan, and Lim Zheng Yang.
