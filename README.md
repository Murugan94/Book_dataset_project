# BookDB AI Assistant

## Overview

BookDB AI Assistant is a personal data engineering and AI project that combines multiple public book datasets into a single searchable database. The system uses Retrieval-Augmented Generation (RAG) to answer natural-language questions about books directly from structured data and provide intelligent recommendations through a spreadsheet-based interface.

## Project Objectives

- Consolidate multiple public book datasets into a single structured database.
- Standardise metadata and column naming across multiple sources.
- Develop weighted classification algorithms for genres, audience types and book characteristics.
- Create a natural-language search and recommendation engine.
- Integrate AI-powered responses directly into Microsoft Excel.

## Features

- SQLite database containing approximately 10,000 book records.
- Genre prediction and classification.
- Hybrid genre identification (e.g. Science Fantasy, Dark Fantasy).
- Fiction vs Non-Fiction classification.
- Target audience classification.
- Weighted search and ranking engine.
- RAG-powered AI assistant using Ollama and Qwen 3.5.
- Excel chatbot interface with live workbook integration.

## Technologies Used

- Python
- Jupyter Notebook
- SQLite
- Microsoft Excel
- Microsoft Copilot
- Ollama
- Qwen 3.5 LLM
- GitHub

## What I Learned

This project provided practical experience in:

- Data collection and consolidation from multiple public datasets.
- Data cleaning, transformation and metadata standardisation.
- Database design and optimisation using SQLite.
- Building Retrieval-Augmented Generation (RAG) systems.
- Local Large Language Model (LLM) deployment using Ollama and Qwen 3.5.
- Prompt engineering and AI response generation.
- Excel automation and integration with Python.
- GitHub version control and project management.
- End-to-end software development, testing and debugging.

## Project Files

| File | Purpose |
|--------|--------|
| SQ_conv_Working_RAG.ipynb | Main BookDB AI Assistant application |
| SQ_conv.ipynb | Database creation and SQLite preparation |
| BookDB_Search.ipynb | Search and retrieval testing |
| book_db_main.json | Main consolidated dataset |
| SearchBook.js.txt | Excel integration script |

## Running the Project

### Prerequisites

Install:

- Python
- Jupyter Notebook
- Microsoft Excel
- Ollama
- Qwen 3.5

### Startup Order

#### 1. Start Ollama

Ensure Ollama is running and the Qwen 3.5 model has been installed.

#### 2. Open Jupyter Notebook

Open:

```text
SQ_conv_Working_RAG.ipynb
```

#### 3. Run the Notebook

Run the notebook from top to bottom to initialise:

- SQLite database connection
- Search functions
- Prompt generation functions
- BookDB assistant functions
- Excel integration functions

#### 4. Open Excel

Open the Excel workbook containing the Input Box and Output Box.

#### 5. Enter a Question

Example questions:

- Books similar to Harry Potter
- Science-fiction and fantasy books
- Books with more than one author
- Fictional books for teenagers
- Books that mention Italy

#### 6. Generate a Response

Run:

```python
refresh_bookdb()
```

or activate the spreadsheet watcher process.

## Project Architecture

```text
Excel Input Box
        ↓
BookDB Retrieval Engine
        ↓
SQLite Database
        ↓
Ollama (Qwen 3.5)
        ↓
AI Generated Response
        ↓
Excel Output Box
```

## Future Improvements

- Performance optimisation
- SharePoint integration
- Expanded metadata classification
- Automated workbook deployment
- Dedicated desktop application
