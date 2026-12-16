# Indian Economy AI Chatbot
### A Multi-Source Retrieval-Augmented Generation (RAG) System Using LangGraph

## 1. Project Overview

The Indian Economy AI Chatbot is a Generative AI-based project designed to answer questions related to the Indian economy using information retrieved from multiple official sources.

The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from the Government of India's Economic Survey PDF and the official India Budget website.

It integrates two independent retrieval pipelines through LangGraph, where the chatbot first searches the Economic Survey PDF and, if sufficient information is not available, automatically searches the official website.

A pre-trained Qwen language model generates responses based on the retrieved context, helping reduce unsupported answers.

## 2. Project Objectives

- Develop an AI-powered chatbot for Indian economic information.
- Retrieve information from multiple official sources.
- Implement document-based and website-based RAG pipelines.
- Convert extracted text into chunks for efficient retrieval.
- Generate semantic embeddings using Sentence Transformers.
- Store and retrieve document embeddings using ChromaDB.
- Integrate multiple retrieval sources using LangGraph.
- Generate context-based responses using a pre-trained LLM.
- Evaluate chatbot responses using LangSmith.

## 3. Data Sources

The project uses two sources:

**1. Economic Survey PDF**
- Government of India's Economic Survey document.
- PDF content extraction using PyMuPDFLoader.
- Used as the primary knowledge source.

**2. Official India Budget Website**
- Website: https://www.indiabudget.gov.in/economicsurvey/
- Content extraction using LangChain WebBaseLoader.
- Used as the secondary knowledge source.

## 4. Project Workflow

### Phase 1: Environment Setup and LLM Configuration
- Installed the required Python libraries.
- Loaded the Qwen2.5-0.5B-Instruct model using Hugging Face Transformers.
- Created a text-generation pipeline.
- Integrated the model with LangChain using ChatHuggingFace.

### Phase 2: PDF Processing and RAG Implementation
- Loaded the Economic Survey PDF using PyMuPDFLoader.
- Extracted document content.
- Split the text into chunks using RecursiveCharacterTextSplitter.
- Configured chunk size of 800 and overlap of 200.
- Generated embeddings using all-MiniLM-L6-v2.
- Stored the embeddings in ChromaDB.
- Created a retriever to retrieve the top 3 relevant chunks.
- Developed a PDF-based RAG chain using LangChain.

### Phase 3: Website Processing and RAG Implementation
- Loaded website content using WebBaseLoader.
- Extracted relevant website text.
- Split the content into smaller chunks.
- Generated embeddings using the same embedding model.
- Stored website embeddings in a separate ChromaDB collection.
- Created a website retriever.
- Developed a separate website-based RAG chain.

### Phase 4: Multi-Source Integration Using LangGraph

Implemented a conditional retrieval workflow using LangGraph.

The workflow operates as follows:

1. User submits a question.
2. The chatbot searches the Economic Survey PDF.
3. If the PDF provides an answer, it returns the response.
4. If the PDF does not provide sufficient information, the question is routed to the official website retriever.
5. If the website provides an answer, it returns the response.
6. If neither source provides the required information, the chatbot responds that the information is unavailable.

The workflow uses StateGraph, conditional edges, routing functions, and separate retrieval nodes.

### Phase 5: Interactive Question Answering
- Created a question-answering helper function.
- Implemented an interactive command-line chatbot.
- Displayed generated answers along with their retrieval source.
- Tested questions related to GDP, inflation, agriculture, fiscal deficit, monetary policy, and other economic topics.

### Phase 6: Chatbot Evaluation Using LangSmith
- Connected the chatbot with LangSmith tracing.
- Created an answer-key dataset containing predefined economic questions and expected answers.
- Generated a separate dataset containing LLM responses.
- Implemented a custom evaluation function.
- Evaluated chatbot responses against expected answers.
- Used experiment tracking to examine response performance.

## 5. Technologies and Tools

| Category | Technology |
|---|---|
| Programming Language | Python |
| LLM | Qwen2.5-0.5B-Instruct |
| LLM Framework | Hugging Face Transformers |
| RAG Framework | LangChain |
| Workflow Orchestration | LangGraph |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| PDF Processing | PyMuPDFLoader |
| Website Extraction | WebBaseLoader, BeautifulSoup |
| Text Splitting | RecursiveCharacterTextSplitter |
| Output Parsing | LangChain StrOutputParser |
| Evaluation and Tracing | LangSmith |

## 6. Key Features

- Multi-source information retrieval.
- PDF-based question answering.
- Website-based question answering.
- Semantic similarity search.
- Context-based response generation.
- Conditional source routing using LangGraph.
- Automatic fallback from PDF to website retrieval.
- Source identification in chatbot responses.
- LLM response evaluation using LangSmith.

## 7. Example Questions

The chatbot is tested with questions such as:

- What is India's GDP growth rate?
- Explain India's inflation trends.
- What are the major challenges in the Indian agricultural sector?
- Explain the relationship between inflation and monetary policy.
- What are the key findings of the Economic Survey 2025–26?
- What are the major reasons for India's fiscal deficit?

## 8. Project Status

Core RAG pipelines, multi-source retrieval, LangGraph workflow, interactive question answering, and LangSmith evaluation have been implemented.

Streamlit-based application development is a planned next step.

## 9. Future Enhancements

- Develop a Streamlit-based chatbot interface.
- Improve retrieval accuracy and response quality.
- Expand the knowledge base with additional official economic sources.
- Enhance chatbot evaluation with more comprehensive evaluation metrics.

## 10. Installation

Install the required dependencies:

```bash
pip install langchain langgraph langchain-community langchain-huggingface langchain-chroma langchain-text-splitters sentence-transformers transformers torch accelerate chromadb pymupdf beautifulsoup4 requests langsmith
```

Note: The Qwen model and embedding model may need to be downloaded from Hugging Face during initial setup.

## 11. Project Architecture

User Query → PDF Retriever → PDF RAG Chain

If information is insufficient:

PDF Router → Website Retriever → Website RAG Chain

If information is unavailable from both sources:

Unknown Node → Final Response

The retrieval workflow and conditional routing are orchestrated using LangGraph.
