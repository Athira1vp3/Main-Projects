# Indian Economy AI Chatbot
### An Intelligent AI Assistant for Indian Economic Analysis

## 1. Project Overview

The Indian Economy AI Chatbot is a Generative AI-powered application designed to provide intelligent, context-aware answers to questions related to the Indian economy.

The chatbot combines **Retrieval-Augmented Generation (RAG)** and **SQL-based querying** to retrieve relevant information from official economic documents and structured datasets.

It aims to help users understand key economic indicators, government policies, economic trends, and developments using reliable information from official sources.

## 2. Project Objectives

- Develop an interactive AI-powered chatbot for Indian economic analysis.
- Retrieve relevant information from official Economic Survey documents and government websites.
- Implement Retrieval-Augmented Generation (RAG) for document-based question answering.
- Integrate SQL to retrieve and analyze structured economic data.
- Combine RAG and SQL capabilities to answer different types of economic queries.
- Generate context-aware and source-grounded responses.
- Build an interactive application using Streamlit.

## 3. Data Sources

The project uses official government sources:

- **Economic Survey 2025–26:** Government of India official economic report.
- **India Budget Portal:** Official website providing Economic Survey publications and related information.

These sources provide information on GDP growth, inflation, employment, agriculture, trade, monetary policy, fiscal policy, and other important economic indicators.

## 4. Project Workflow

### Phase 1: Data Collection and Preprocessing
- Collected the Economic Survey PDF and relevant official website content.
- Extracted text from PDF and web sources.
- Cleaned and prepared the extracted content for further processing.

### Phase 2: RAG Implementation
- Text chunking using Recursive Character Text Splitter.
- Generated vector embeddings.
- Stored embeddings in a vector database.
- Implemented semantic search and document retrieval.
- Integrated the retrieved context with a Large Language Model (LLM).

### Phase 3: SQL Implementation
- Created a structured SQL database.
- Prepared economic data for database storage.
- Implemented natural language to SQL query generation.
- Executed SQL queries to retrieve structured information.

### Phase 4: RAG and SQL Integration
- Combined document-based retrieval and structured database querying.
- Designed a workflow to handle different types of economic questions.
- Integrated the components using LangGraph.

### Phase 5: Application Development
- Developed an interactive chatbot interface using Streamlit.
- Connected the chatbot with the RAG and SQL components.
- Designed the application to provide user-friendly economic insights.

## 5. Technologies Used

**Programming:** Python

**Generative AI:** Large Language Models (LLMs), Hugging Face Transformers

**RAG Framework:** LangChain

**Workflow Orchestration:** LangGraph

**Embeddings:** Sentence Transformers

**Vector Database:** ChromaDB

**Database:** SQL

**Document Processing:** PyPDF, BeautifulSoup

**Application:** Streamlit

## 6. Key Features

- Document-based question answering.
- Semantic search and contextual retrieval.
- Natural language to SQL querying.
- Structured and unstructured data integration.
- Economic information retrieval from official sources.
- Interactive conversational interface.

## 7. Expected Outcome

The project aims to provide an intelligent and interactive platform for exploring the Indian economy by combining Generative AI, document retrieval, and SQL-based data analysis.

It enables users to ask economic questions in natural language and receive relevant answers grounded in official government information.

## 8. Project Status

Under Development

## 9. Future Enhancements

- Expand economic data coverage.
- Improve response accuracy and retrieval quality.
- Add advanced economic trend analysis.
- Enhance chatbot evaluation and performance monitoring.
