# LangChainUP

<p align="center">
  <strong>A hands-on learning workspace for Generative AI and LangChain</strong>
  <br />
  Explore LLMs, prompts, tools, agents, structured outputs, and modern AI application workflows with Python.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14%2B-3776AB?logo=python&logoColor=white" alt="Python 3.14+" />
  <img src="https://img.shields.io/badge/LangChain-1.x-1C3C3C?logo=chainlink&logoColor=white" alt="LangChain 1.x" />
  <img src="https://img.shields.io/badge/Generative%20AI-Learning%20Project-7C3AED" alt="Generative AI learning project" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange" alt="In progress" />
</p>

---

## About

**LangChainUP** is a practical learning repository focused on building a strong foundation in Generative AI and learning how to develop applications powered by Large Language Models (LLMs).

The repository brings together experiments, examples, and learning materials for working with LangChain and different model providers. The goal is to move from understanding LLM concepts to building useful AI-powered applications.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Main programming language |
| LangChain | LLM application development |
| LangChain Community | Integrations and document loaders |
| LangChain OpenAI | OpenAI model integration |
| LangChain Groq | Groq model integration |
| LangChain Google GenAI | Google Gemini integration |
| python-dotenv | Environment variable management |
| Jupyter / IPykernel | Interactive learning and experimentation |
| uv | Python project and dependency management |

## Repository Structure

```text
LangchainUP/
├── .vscode/             # Editor configuration
├── src/
│   └── langchainup/     # Python package source
├── updatedLangchain/    # LangChain learning materials
├── .env.example         # Environment variable template
├── .gitignore
├── .python-version
├── pyproject.toml       # Project metadata and dependencies
├── requirements.txt     # Pip dependencies
├── uv.lock              # Locked uv dependencies
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Vinay980/LangchainUP.git
cd LangchainUP
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt**

```cmd
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

Using pip:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Or, if you use [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

> The project metadata currently specifies Python 3.14 or newer. Use a Python version compatible with the project's dependencies.

### 4. Configure environment variables

Copy the example file:

**PowerShell**
```powershell
Copy-Item .env.example .env
```

**Command Prompt**
```cmd
copy .env.example .env
```

Add the API keys for the providers you plan to use:

```env
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

Only configure the providers you need. Keep your real `.env` file private: never commit API keys or other secrets to GitHub.

### 5. Start experimenting

Open the repository in your preferred editor, select the virtual environment as your Python interpreter, and run the learning examples or notebooks.

## Learning Areas

The repository is intended to grow alongside these topics:

- **LLM fundamentals** — understanding large language models and how they generate responses.
- **Prompt engineering** — prompt templates, messages, and reusable prompt patterns.
- **LangChain Expression Language (LCEL)** — composing runnable components into workflows.
- **Chat models** — connecting applications to different LLM providers.
- **Conversation history** — managing messages and context across interactions.
- **Tools and tool calling** — allowing models and agents to request external functions.
- **Agents** — creating model-driven workflows that can use tools.
- **Structured output** — producing predictable data using schemas.
- **Middleware and human approval** — controlling and supervising agent execution.
- **Document processing and RAG** — loading, splitting, embedding, retrieving, and answering questions from documents.
- **LangGraph** — building stateful, controllable agent workflows.

## Model Provider Integrations

This project includes dependencies for connecting LangChain applications to multiple providers:

| Provider | LangChain integration |
| --- | --- |
| OpenAI | `langchain-openai` |
| Groq | `langchain-groq` |
| Google Gemini | `langchain-google-genai` |

You will need a valid API key for the provider you choose. Model names and availability can change, so check each provider's current documentation when selecting a model.

## Project Goals

- Strengthen practical knowledge of LangChain and the LLM ecosystem.
- Experiment with multiple LLM providers and model configurations.
- Learn to build chatbots, tool-using agents, and document question-answering systems.
- Explore retrieval-augmented generation (RAG) and stateful agent workflows.
- Apply these skills to build end-to-end AI applications.

## Useful Resources

- [LangChain Documentation](https://docs.langchain.com/)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [OpenAI Platform](https://platform.openai.com/docs/overview)
- [Groq Documentation](https://console.groq.com/docs/overview)
- [Google AI for Developers](https://ai.google.dev/gemini-api/docs)
- [Hugging Face](https://huggingface.co/docs)

## Author

**Vinay Kumar Mahto**

- GitHub: [@Vinay980](https://github.com/Vinay980)
- Portfolio: [vinaykumarmahto.vercel.app](https://vinaykumarmahto.vercel.app)

---

<p align="center">
  If you find this repository useful, feel free to ⭐ the project.
  <br />
  <em>Learning by building, one experiment at a time.</em>
</p>
