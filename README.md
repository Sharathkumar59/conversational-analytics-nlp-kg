# Conversational Analytics Using NLP & Knowledge Graphs

## Overview
This project analyses chatbot conversation data to extract insights about user behaviour, sentiment, and topic trends. The focus is on **analytical evaluation and insight generation**, rather than chatbot development.

The work was completed as part of my MSc dissertation in Data Science and is framed from a **data analyst perspective**, emphasising data cleaning, metric-based evaluation, and error analysis.

---

## Problem Statement
Organisations using chatbots need to understand:
- How users interact with conversational systems
- Whether responses are relevant and accurate
- Where failures or ambiguities occur

Raw conversation logs are unstructured and difficult to analyse directly. This project aims to transform conversational data into structured insights that can support quality assessment and system improvement.

---

## Dataset
- **Source:** Chatbot conversation logs (academic dataset)
- **Size:** 10,000+ interaction records
- **Data types:** Text messages, timestamps, system responses

The dataset includes noise such as short messages, ambiguous entities, and inconsistent text formats, reflecting real-world conversational data.

---

## Approach

### 1. Data Cleaning & Preparation
- Removed null, numeric-only, and low-information messages
- Normalised text through tokenisation and lemmatisation
- Prepared structured datasets for analysis using Python

### 2. Sentiment & Topic Analysis
- Applied sentiment analysis to understand emotional patterns in conversations
- Used topic modelling techniques (LDA, NMF) to identify recurring discussion themes
- Analysed topic distributions to surface dominant user concerns

### 3. Knowledge Graph Integration
- Extracted entities from user messages
- Queried Wikidata using SPARQL to retrieve structured information
- Integrated knowledge graph responses for analytical comparison, not response generation

### 4. Evaluation & Error Analysis
- Evaluated analytical outputs using precision, recall, and F1-score
- Identified common failure cases such as:
  - Entity ambiguity
  - Partial matches
  - Special-character handling issues
- Documented limitations and improvement areas

---

## Tools & Technologies
- **Python**
- **Pandas, NumPy** for data processing
- **NLP techniques:** LDA, NMF, BERT (project use)
- **SPARQL & Wikidata** for knowledge graph queries
- **Jupyter Notebook** for analysis workflow

---

## Key Insights
- Conversational data contains clear sentiment and topic patterns that can be quantified analytically
- Entity ambiguity is a major source of analytical error in conversational systems
- Knowledge graph integration improves factual coverage but requires careful disambiguation and evaluation

The project demonstrates how conversational logs can be treated as an **analytical dataset**, not just a UX artifact.

---

## Why This Project Matters
This project reflects analytical skills relevant to **junior data analyst and analytics roles**, including:
- Working with unstructured text data
- Cleaning and transforming noisy datasets
- Applying evaluation metrics to assess analytical accuracy
- Performing structured error analysis and insight reporting

The emphasis is on **measurement, evaluation, and decision support**, not chatbot engineering.

---

## Limitations & Future Improvements
- Improve entity disambiguation logic
- Enhance handling of short or ambiguous user inputs
- Extend evaluation framework with additional metrics
- Visualise conversational trends more interactively

---

## Author
**Sharath Ravindra**  
Junior Data Analyst  
Python | Text Analytics | Evaluation Metrics
