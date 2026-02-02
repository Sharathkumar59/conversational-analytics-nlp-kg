# Conversational Analytics using NLP and Knowledge Graph Integration
This project analyses chatbot conversations using NLP techniques and Wikidata knowledge graph integration to evaluate sentiment, topics, entities, and response accuracy.

## Approach

### 1. Data Cleaning and Preprocessing
- Lowercasing text  
- Removing noise and special characters  
- Tokenisation and stopword removal  
- Lemmatisation  
- Filtering empty or numeric-only messages  

### 2. Sentiment Analysis
- Implemented keyword-based sentiment analysis as a baseline  
- Applied BERT-based sentiment classification for improved contextual understanding  
- Compared sentiment distributions across methods  

### 3. Topic Modelling
- Applied Latent Dirichlet Allocation (LDA)  
- Applied Non-negative Matrix Factorisation (NMF)  
- Evaluated topic coherence and topic distributions  

### 4. Entity Extraction
- Extracted entities from user messages for downstream analysis  

### 5. Knowledge Graph Integration
- Queried Wikidata using SPARQL  
- Retrieved factual information for recognised entities  

### 6. Model Evaluation
- Used confusion matrix and classification metrics  
- Evaluated performance using precision, recall, and F1-score  
- Performed qualitative error analysis
