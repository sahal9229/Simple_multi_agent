# Simple Multi-Agent System (Research & Write)

A beginner-friendly learning project demonstrating how to build a **two-agent workflow** using **LangGraph** and **Groq**. Given a topic, a **Research Agent** gathers structured findings and passes them through shared state to a **Writer Agent**, which turns them into a clear, readable explanation.

---

## Architecture

The workflow is modeled as a linear directed graph (`StateGraph`) with shared state (`AgentState`):

```mermaid
flowchart LR
    A([START]) --> B[researcher\nResearch Agent]
    B --> C[writer\nWriter Agent]
    C --> D([END])
```

### Shared State (`AgentState`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `topic` | `str` | User-provided topic to explore |
| `research` | `str` | Structured findings produced by `research_agent` |
| `final_answer` | `str` | Polished, beginner-friendly explanation produced by `writer_agent` |

### Agents

1. **Research Agent (`research_agent`)** — Takes `topic` from state and produces factual, organized notes covering:
   - Definition
   - How it works
   - Important concepts
   - Practical example
   - Limitations
2. **Writer Agent (`writer_agent`)** — Reads `topic` and `research` from state and rewrites the findings into a simple, well-headed explanation without introducing unsupported claims.

---

## Tech Stack

- **[LangGraph](https://www.langchain.com/langgraph)** — Graph-based agent orchestration (`StateGraph`, `START`, `END`)
- **[LangChain Groq](https://python.langchain.com/docs/integrations/chat/groq/)** — LLM integration (`ChatGroq` using `openai/gpt-oss-120b`, `temperature=0`)
- **Python** (`TypedDict` for state schema)

---

## Project Structure

```text
.
├── Simple_Multi_agent(research&write).ipynb   # Main notebook implementing the multi-agent graph
├── requirements.txt                           # Python dependencies
├── .gitignore                                 # Ignores checkpoints, env files, and caches
└── README.md                                  # Project documentation
```

---

## Getting Started

### Option 1: Run in Google Colab (Recommended)

The notebook is configured for Google Colab out of the box:

1. Open `Simple_Multi_agent(research&write).ipynb` in [Google Colab](https://colab.research.google.com/).
2. In the left sidebar, open **Secrets** (key icon) and add a secret named `Groq` with your [Groq API key](https://console.groq.com/).
3. Run all cells from top to bottom and enter a topic when prompted (`Enter a topic: `).

### Option 2: Run Locally

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Create a virtual environment & install dependencies**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Update the API key cell for local execution**
   Replace the Colab `userdata` lookup in the second cell with an environment variable:
   ```python
   import os
   from langchain_groq import ChatGroq

   llm = ChatGroq(
       model="openai/gpt-oss-120b",
       api_key=os.environ["GROQ_API_KEY"],
       temperature=0,
   )
   ```
   Then set `GROQ_API_KEY` in your shell (or a `.env` file) before launching Jupyter.

---

## What You'll Learn

- Defining a typed shared state with `TypedDict`
- Separating responsibilities across specialized LLM nodes
- Wiring nodes together with `StateGraph`, `add_node`, `add_edge`, `START`, and `END`
- Compiling and invoking a LangGraph application with `app.invoke(...)`

---

## Ideas to Extend This Project

- **Add live tools**: Bind the installed `wikipedia` / `langchain-community` search tools to `research_agent` so it can look up current facts instead of relying only on model memory.
- **Add a Reviewer / Critic node**: Introduce a conditional edge that checks `final_answer` quality and loops back to `writer` if revisions are needed.
- **Stream outputs**: Use `app.stream(...)` to inspect state updates node by node in real time.
