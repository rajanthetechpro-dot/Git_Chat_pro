# GitHub RAG

<p align="center">
  <strong>AI-Powered Retrieval-Augmented Generation Application</strong>
</p>

<p align="center">
  Retrieve relevant information from documents and generate accurate, context-aware AI responses.
</p>

---

## Overview

GitHub RAG is a Retrieval-Augmented Generation (RAG) application that combines document retrieval with Large Language Models to provide accurate and context-aware responses.

Instead of relying solely on the knowledge stored within the language model, the application retrieves relevant information from external documents using semantic search and provides that information as context to the AI model.

This approach helps improve response accuracy and reduce hallucinations.

## Features

- **🔍 Semantic Search** — Retrieves the most relevant document chunks using vector embeddings.
- **🤖 AI-Powered Responses** — Generates responses based on retrieved contextual information.
- **📚 Document-Based Q&A** — Allows users to ask questions based on uploaded documents.
- **🎯 Context-Aware Answers** — Grounds responses in external knowledge instead of relying solely on the language model.
- **⚡ Fast Retrieval** — Uses vector search to efficiently find relevant information.
- **💬 Interactive Interface** — Provides an easy-to-use interface for interacting with the RAG system.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Framework | Streamlit |
| AI / LLM | OpenAI / Ollama |
| RAG Framework | LangChain, LlamaIndex |
| Search | Vector Search |
| Embeddings | Vector Embeddings |
| Environment | Python-dotenv |

## Getting Started

### Prerequisites

- **Python 3.9+** installed on your system
- **Git** installed (required for cloning/ingesting GitHub repositories)
- At least one supported LLM / embedding provider configured:
  - **OpenAI** (or **Gemini** / **Anthropic**, depending on your selected provider in the app) API key
  - **Ollama** running locally if you want to use local LLMs and embeddings

### Installation

1. **Clone the repository**

   ```bash
   git clone [https://github.com/rajanthetechpro-dot/Git_Chat_pro.git](https://github.com/rajanthetechpro-dot/Git_Chat_pro.git)
   cd Git_Chat_pro


   Create and activate a virtual environment (recommended)

Bash
python -m venv .venv
source .venv/bin/activate  # On Windows
Install dependencies

Option 1: Using requirements.txt (Recommended)
Bash
pip install -r requirements.txt
Option 2: Manual installation
Bash
pip install streamlit langchain llama-index \
  llama-index-llms-ollama llama-index-llms-openai \
  llama-index-agent-openai python-dotenv
Configure environment variables

Copy .env.example to .env and add your API keys:

Bash
cp .env.example .env
Update .env with your credentials (you can also enter/adjust provider keys in the sidebar at runtime):

Code snippet
OPENAI_API_KEY="your-openai-api-key"
Usage
Start the Streamlit application

Bash
streamlit run app.py
Load a GitHub repository

Open the local URL shown in your terminal (typically http://localhost:8501).

In the left sidebar, enter a public GitHub repository URL (or provide an access token for private repositories), select your LLM/embedding provider and model, and click Load / Ingest.

Explore the codebase

💬 Codebase Chat: Ask architecture, implementation, or dependency questions grounded in the indexed repository.

📊 Codebase Insights: Review repository statistics and language breakdowns.

📋 Project Backlog: Inspect extracted TODO items across the project.

🛡️ Security Scanner: Check for potential secrets or risky patterns.

🌳 Code File Explorer: Browse the repository directory tree.


