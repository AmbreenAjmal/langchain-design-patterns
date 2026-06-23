# LangChain Design Patterns

This repository contains a structured, modern, and production-grade learning journey through LangChain. It transitions from basic prompting paradigms to structured outputs, custom agents, and advanced API integrations using the latest LangChain Expression Language (LCEL) and Pydantic v2 conventions.

## Repository Structure

The learning material is divided into 5 detailed Jupyter Notebooks:

1. **`01_prompt_templates_and_lcel.ipynb`**: Learn to define prompt templates and compose prompt-LLM execution pipelines cleanly using LCEL (`prompt | model | parser`) instead of legacy chains.
2. **`02_conversational_memory.ipynb`**: Understand how state and chat history are managed in conversational applications.
3. **`03_lcel_and_structured_output.ipynb`**: Extract highly structured data from unstructured text using Pydantic schemas and `.with_structured_output(...)` for text rewriting and validation.
4. **`04_agents_and_tools.ipynb`**: Define custom tools using the `@tool` decorator and run dynamic reasoning loops using modern tool-calling agents (`create_tool_calling_agent` + `AgentExecutor`).
5. **`05_advanced_integrations.ipynb`**: Deploy chains as REST APIs via LangServe, trace execution with LangSmith, and integrate Whisper/TTS for voice processing.
6. **`06_retrieval_augmented_generation.ipynb`**: Load, split, embed, and retrieve data using local FAISS vector stores and local embeddings for Retrieval-Augmented Generation (RAG).

---

## Local Setup

### 1. Clone & Navigate
```bash
git init
git add .
git commit -m "Initial commit: LangChain Design Patterns"
```

### 2. Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your API keys:
```bash
cp .env.example .env
```
Ensure you set your `GROQ_API_KEY`.
