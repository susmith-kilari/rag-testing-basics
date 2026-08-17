# RAG Testing Basics

A beginner-friendly project to understand and implement the fundamental concepts of **Retrieval-Augmented Generation (RAG)** using Python.

This project starts with document processing and basic retrieval, and will gradually be extended toward RAG evaluation and automated testing.

## 🚀 Current Implementation

The current version demonstrates:

* Document loading
* Basic document chunking
* TF-IDF vectorization
* Converting text into numerical vectors
* Cosine similarity
* Basic relevant-chunk retrieval

## 🔄 Current RAG Flow

```text
College FAQ Document
        ↓
Document Loading
        ↓
Text Chunking
        ↓
TF-IDF Vectorization
        ↓
User Question
        ↓
Question Vector
        ↓
Cosine Similarity
        ↓
Most Relevant Chunk
```

## 📁 Project Structure

```text
RAG-Testing/
│
├── RAG_Testing.ipynb
├── college_faq.txt
└── README.md
```

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* scikit-learn
* TF-IDF
* Cosine Similarity

## 🧪 Example

The project uses a sample college FAQ document containing information about:

* B.Tech programs
* CSE student intake
* Library timings
* Book borrowing limits
* Examination cell

Example query:

```text
What is the CSE intake?
```

The retrieval system compares the question with the document chunks and identifies the most relevant chunk:

```text
The CSE department has an intake of 180 students.
```

## 🎯 Learning Objectives

This project helps demonstrate the basic concepts behind RAG systems:

1. How documents are loaded
2. Why documents are divided into chunks
3. How text can be represented numerically
4. How similarity between a question and document chunks can be calculated
5. How relevant context can be retrieved

## 🔮 Future Improvements

The project will be extended with:

* Semantic embeddings
* Vector databases
* LLM-based answer generation
* Retrieval evaluation
* Context Precision
* Context Recall
* Faithfulness
* Answer Relevancy
* Answer Correctness
* Automated RAG testing with Pytest
* RAG evaluation using Ragas

## 👨‍💻 Purpose

This project is being developed as a practical learning project to understand **RAG systems and RAG testing from a QA/automation perspective**.

## 📌 Status

**Current status:** Basic RAG retrieval implemented.

More RAG testing and evaluation capabilities will be added as the project progresses.
