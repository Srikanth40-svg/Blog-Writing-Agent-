# LLM Blog Writing Agent

A LangGraph-based workflow for generating technical blog posts using structured planning, optional web research, parallel section generation, evidence grounding, and AI-generated technical diagrams.

## Workflow

```text
Topic
  ↓
Router
  ↓
Research (optional)
  ↓
Orchestrator / Planning
  ↓
Parallel Section Workers
  ↓
Content Reducer
  ↓
Image Planning
  ↓
Image Generation
  ↓
Markdown Blog
```

The router supports three modes:

- **Closed-book** — evergreen topics without web research.
- **Hybrid** — general knowledge combined with web research for current examples and citations.
- **Open-book** — recent web research for time-sensitive topics.

## Features

- LangGraph-based stateful blog generation workflow.
- Structured outputs using Pydantic schemas.
- Optional web research using Tavily Search.
- Evidence deduplication and citation-aware generation.
- Parallel section generation using LangGraph `Send`.
- Automatic section ordering and aggregation.
- LLM-based technical diagram planning.
- Gemini-based image generation with a maximum of three images per blog.
- Streamlit interface for generation, plan, evidence, Markdown preview, images, and logs.
- Saved Markdown blog loading and downloadable output bundles.

## Tech Stack

- Python
- LangGraph
- LangChain
- OpenAI chat model
- Pydantic
- Tavily Search
- Google Gemini image generation
- Streamlit
- python-dotenv

## Project Structure

```text
LLM-Blog-Writing-Agent/
├── backend.py
├── frontend.py
├── basic_bwa.ipynb
├── README.md
└── images/                 # Created when generated images are saved
```

### `backend.py`

Implements the LangGraph workflow:

- Router
- Research node
- Orchestrator
- Parallel section workers
- Content reducer
- Image planning
- Image generation

### `frontend.py`

Provides the Streamlit interface for entering topics, generating blogs, inspecting plans and evidence, previewing Markdown, viewing images/logs, and loading previously generated blogs.

### `basic_bwa.ipynb`

Notebook containing the basic blog-writing workflow and experimentation.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Abhiram8532/LLM-Blog-Writing-Agent.git
cd LLM-Blog-Writing-Agent
```

### 2. Create a virtual environment

Windows:

```cmd
python -m venv venv
venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install langgraph langchain langchain-openai langchain-core langchain-community pydantic python-dotenv streamlit pandas google-genai
```

## API Keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_api_key
```

The project uses:

- `OPENAI_API_KEY` for the chat model.
- `TAVILY_API_KEY` for optional web research.
- `GOOGLE_API_KEY` for Gemini image generation.

**Never commit `.env` or API keys to GitHub.**

## Run

Start the Streamlit application:

```bash
streamlit run frontend.py
```

## Workflow Details

### Router
Determines whether research is required and selects `closed_book`, `hybrid`, or `open_book`.

### Research
For research-enabled topics, the workflow generates search queries, retrieves results using Tavily, converts them into structured evidence, removes duplicate URLs, and applies recency filtering for time-sensitive topics.

### Orchestrator
Creates a structured blog plan containing the title, audience, tone, blog type, constraints, and section tasks.

### Parallel Workers
The planned tasks are distributed using LangGraph `Send`. Each worker generates one Markdown section according to its task and available evidence.

### Reducer
Orders and merges the generated sections into a complete Markdown blog.

### Image Generation
The workflow decides whether technical diagrams would improve the article, creates image specifications, generates images using Gemini, saves them under `images/`, and replaces placeholders with Markdown image references.

## Output

Generated blogs are saved as Markdown files in the project directory. Generated images are stored in:

```text
images/
```

## Notes

- Web research requires `TAVILY_API_KEY`.
- Image generation requires `GOOGLE_API_KEY`.
- Generated content should be reviewed for factual accuracy and citation quality before publication.
- Keep API keys in environment variables and never commit them.

## Author

**Abhiram Podeti**  
IIT Madras
