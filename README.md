\# SHL Assessment Recommendation Engine



\## Overview

This project implements an assessment recommendation engine for SHL’s product catalogue.

Given a job description or hiring requirement, the system recommends relevant SHL assessments

using text similarity techniques.



\## Data Source

The official SHL GenAI Dataset provided as part of the assignment was used as the canonical

catalogue. Direct HTML scraping of the SHL website was explored, but due to JavaScript-rendered

content, the dataset ensured complete and reliable coverage.



\## Approach

\- Combined assessment name and description

\- TF-IDF vectorization

\- Cosine similarity for ranking

\- Top-N recommendations returned



\## How to Run

pip install pandas scikit-learn openpyxl  

python notebooks/recommend.py



\## Example Queries

\- Cognitive ability test for graduate hiring

\- Personality assessment for leadership roles

\- Numerical reasoning test for finance roles



