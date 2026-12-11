# BookDB AI Assistant

## Overview

BookDB AI Assistant is a personal data engineering and AI project that combines multiple public book datasets into a single searchable database. The system uses Retrieval-Augmented Generation (RAG) to answer natural-language questions about books directly from a structured database.

## Objectives

- Consolidate multiple public book datasets into a single structured database.
- Standardise metadata and column naming across sources.
- Develop weighted classification algorithms for genres, audience types and book characteristics.
- Create a natural-language search and recommendation engine.
- Integrate AI responses directly into Microsoft Excel.

## Features

- SQLite database containing approximately 10,000 book records.
- Genre prediction and classification.
- Hybrid genre identification (e.g. Science Fantasy, Dark Fantasy).
- Fiction vs Non-Fiction classification.
- Target audience classification.
- Weighted search and ranking engine.
- RAG-powered AI assistant using Ollama and Qwen 3.5.
- Excel chatbot interface with live workbook integration.

## Technologies

- Python
- Jupyter Notebook
- SQLite
- Microsoft Excel
- Microsoft Copilot
- Ollama
- Qwen 3.5 LLM
- GitHub

## Project Architecture

Excel Input Box
→ BookDB Retrieval Engine
→ SQLite Database
→ Qwen 3.5 (Ollama)
→ AI Generated Response
→ Excel Output Box

## Future Improvements

- Performance optimisation
- SharePoint integration
- Expanded metadata classification
- Automated workbook deployment
