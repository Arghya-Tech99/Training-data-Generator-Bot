# LLM-Powered Semantic Book Recommendation System
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Transformers](https://img.shields.io/badge/Transformers-FFCC00?style=for-the-badge&logo=huggingface&logoColor=black)
![Sentence Transformers](https://img.shields.io/badge/Sentence--Transformers-5A20CB?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-FF4B4B?style=for-the-badge&logo=gradio&logoColor=white)


An end-to-end **LLM-powered semantic book recommender** that provides context-aware, emotion-sensitive book recommendations based on natural language user queries. The system leverages **vector similarity search**, **Hugging Face embeddings**, and a **Chroma vector database**, wrapped in an interactive **Gradio dashboard**.

📌 **Project Type:** Applied NLP / LLM System  
📌 **Focus Areas:** Semantic Search, Vector Databases, Recommendation Systems, LLM Tooling  

---

## Features

-  **Semantic Book Search** using dense vector embeddings instead of keyword matching  
-  **LLM-Oriented Architecture** built with LangChain-style orchestration  
-  **Emotion-Aware Recommendations** (Happy, Sad, Suspenseful, Angry, Surprising)  
-  **Category-Based Filtering** (Fiction, Nonfiction, etc.)  
-  **Vector Database–Backed Retrieval** using ChromaDB  
-  **Interactive Gradio Dashboard** for real-time recommendations  
-  **Fully Open-Source & Free Stack** (No OpenAI / paid APIs)

---

## System Architecture (High-Level)

1. **Data Ingestion**
   - Book metadata and descriptions loaded from CSV files
   - Descriptions preprocessed and stored as text documents

2. **Text Processing & Chunking**
   - Documents split into chunks using character-based splitting
   - ISBN identifiers preserved for metadata alignment

3. **Embedding Generation**
   - Sentence-level embeddings generated using Hugging Face Sentence Transformers
   - Model: `sentence-transformers/all-MiniLM-L6-v2`

4. **Vector Storage**
   - Embeddings indexed and stored in **ChromaDB**
   - Enables fast semantic similarity search

5. **Retrieval & Ranking**
   - Top-K similar books retrieved using cosine similarity
   - Results re-ranked using emotional attributes (joy, fear, sadness, anger, surprise)

6. **User Interface**
   - Gradio-based UI for query input, category selection, and emotion filtering
   - Visual output with book covers and descriptions

---

## Tech Stack

**Programming & Core Libraries**
- Python
- Pandas, NumPy

**NLP & LLM Tooling**
- Hugging Face Transformers
- Sentence-Transformers
- LangChain (community modules)

**Vector Database**
- ChromaDB

**Frontend / UI**
- Gradio

**Development Tools**
- Jupyter Notebook
- PyCharm
- Git, GitHub

---

## Project Structure

```text
├── Gradio_dashboard.py        # Main Gradio application
├── Vector_search.ipynb        # Vector search & retrieval experiments
├── Text_Classification.ipynb # NLP preprocessing & tagging
├── Sentiment_analysis.ipynb  # Emotion analysis pipeline
├── Data_exploration.ipynb    # EDA on book datasets
├── tagged_description.txt    # Processed text corpus
├── books_with_emotions.csv   # Book metadata with sentiment scores
├── Cover_not_found.jpg       # Fallback image
├── requirements.txt          # Project dependencies
└── README.md                 # Project documentation
