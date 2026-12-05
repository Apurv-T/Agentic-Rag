# Agentic RAG — Intelligent Retrieval & Answer Generation

An Agentic Retrieval-Augmented Generation (RAG) system built with **LangChain, LangGraph, OpenAI, ChromaDB, and Tavily**.

Unlike traditional RAG pipelines that follow a fixed retrieval-and-generation sequence, this project uses an agentic workflow to decide where to retrieve information, evaluate document relevance, incorporate web search when necessary, and assess the quality and grounding of generated answers.

## Architecture

The application uses LangGraph to orchestrate a stateful workflow consisting of multiple nodes and conditional transitions.

### Workflow

```mermaid
flowchart TD
    A[User Question] --> B{Question Router}
    B -->|Vector Store| C[Retrieve Documents]
    B -->|Web Search| G[Web Search]
    C --> D[Grade Documents]
    D -->|Relevant Documents| E[Generate Answer]
    D -->|Insufficient Documents| G
    G --> E
    E --> F{Hallucination & Answer Grading}
    F -->|Grounded and Relevant| H[Final Answer]
    F -->|Not Grounded| E
    F -->|Not Relevant| G
```

### Key Components

**1. Intelligent Question Routing**
- Uses an LLM-powered question router to determine the most appropriate information source.
- Routes questions to either the vector database or web search.

**2. Document Retrieval**
- Retrieves relevant document chunks from a ChromaDB vector store.
- Uses OpenAI embeddings for semantic similarity search.

**3. Document Relevance Grading**
- Evaluates retrieved documents against the original question.
- Determines whether the retrieved context is sufficient to generate an answer.
- Triggers web search when relevant context is missing.

**4. Web Search Fallback**
- Integrates Tavily for external information retrieval.
- Supplements internal knowledge when the vector database does not provide sufficient context.

**5. Answer Generation**
- Uses an LLM to generate responses based on the available document context and search results.

**6. Hallucination Detection**
- Evaluates whether the generated response is supported by the retrieved documents.
- Provides a feedback loop for regenerating unsupported answers.

**7. Answer Relevance Grading**
- Evaluates whether the generated response actually addresses the user's question.
- Helps prevent responses that are grounded but irrelevant.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12+ | Core application |
| LangChain | LLM integration and retrieval components |
| LangGraph | Stateful agent orchestration |
| OpenAI | LLM inference and embeddings |
| ChromaDB | Vector database |
| Tavily | Web search integration |
| Unstructured | Document loading and processing |
| Pydantic | Structured output validation |
| UV | Python dependency management |

## Project Structure

```text
Agentic-Rag/
│
├── graph/
│   ├── chains/
│   │   ├── answer_grader.py
│   │   ├── hallucination_grader.py
│   │   └── router.py
│   │
│   ├── constants.py
│   ├── graph.py
│   ├── nodes.py
│   └── state.py
│
├── ingestion.py
├── main.py
├── graph.png
├── pyproject.toml
├── uv.lock
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.12 or later
- OpenAI API key
- Tavily API key
- UV package manager

### 1. Clone the repository

```bash
git clone https://github.com/Apurv-T/Agentic-Rag.git

cd Agentic-Rag
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 4. Ingest documents

The ingestion pipeline currently uses selected technical articles covering:

- AI Agents
- Prompt Engineering
- Adversarial Attacks on LLMs

Run:

```bash
uv run python ingestion.py
```

This pipeline loads web documents, splits them into smaller chunks, and prepares them for vector storage.

**Note:** The ChromaDB vector-store creation and persistence block in `ingestion.py` is currently commented out. Enable that block before running the retrieval workflow for the first time.

### 5. Run the application

```bash
uv run python main.py
```

The current entry point invokes the LangGraph workflow with a sample question.

## What Makes This Different from Traditional RAG?

| Traditional RAG | Agentic RAG |
|---|---|
| Fixed retrieval pipeline | Dynamic routing decisions |
| Retrieves documents without evaluation | Grades document relevance |
| Relies primarily on stored knowledge | Can supplement with web search |
| Generates answers directly | Evaluates generated answers |
| Limited feedback mechanisms | Conditional feedback and retry logic |

## Learning Objectives

This project explores several important concepts in modern AI engineering:

- Agentic workflows and autonomous routing
- Retrieval-Augmented Generation (RAG)
- Vector embeddings and semantic search
- Stateful orchestration with LangGraph
- LLM-based document grading
- Hallucination detection and grounding
- External tool integration
- Conditional edges and workflow control

## Future Improvements

- [ ] Add support for PDF, DOCX, and additional document formats.
- [ ] Implement configurable retrieval strategies and top-k selection.
- [ ] Add conversation memory for multi-turn interactions.
- [ ] Introduce streaming responses.
- [ ] Add an API layer for external integrations.
- [ ] Build an interactive frontend for querying documents.
- [ ] Add automated evaluation using retrieval and generation metrics.
- [ ] Implement observability and tracing for agent execution.

## Author

**Apurv Tripathi**

Software Developer | AI Engineering | Full-Stack Development

[GitHub](https://github.com/Apurv-T)

---

*Built to explore agentic AI architectures and the evolution of traditional RAG systems into adaptive, self-evaluating retrieval workflows.*