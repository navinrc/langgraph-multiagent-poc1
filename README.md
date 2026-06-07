# LangGraph Multi-Agent POC

A hands-on course project exploring agentic AI systems using **LangGraph**, progressing from standalone tool creation to a full supervisor multi-agent architecture. The domain throughout is Fortune 500 financial research — company summaries, stock performance data, and visualisations.

---

## Prerequisites

```bash
pip install python-dotenv
```

Create a `.env` file in the project root:

```
OPENAI_API_KEY=sk-...
```

Each notebook installs its own dependencies in the first cell.

---

## Supported companies

Stock data is available for: **Apple (AAPL)**, **Microsoft (MSFT)**, **Amazon (AMZN)**, **Meta (META)**, **Netflix (NFLX)**, **Tesla (TSLA)**

---

## Unit 1 — Single-Agent Foundations

### exercise_1_3 — Wikipedia Tool

Builds **Tool 1** of 3: a `wikipedia_tool()` that accepts a search query, fetches the top result via the Wikipedia API, and returns an 8-sentence summary. Introduces the `@tool` decorator and `tool.invoke()`.

**Key concepts:** `@tool`, `Annotated` type hints, Wikipedia search + extract API, `.invoke()`

---

### exercise_1_4 — Stock Data Tool

Builds **Tool 2** of 3: a `stock_data_tool()` that loads historical stock price CSVs for a given ticker and returns the last N days of OHLCV data as a Markdown table.

**Key concepts:** `@tool`, `pandas` DataFrame filtering, `to_markdown()`, multi-input `.invoke({"k": v})`

---

### exercise_1_5 — Python REPL Tool

Builds **Tool 3** of 3: a `python_repl_tool()` wrapping `langchain_experimental.PythonREPL` to execute arbitrary Python code strings. Used for generating Matplotlib stock visualisations at runtime.

**Key concepts:** `PythonREPL`, code-as-string execution, `@tool` with code input

---

### exercise_1_6 — LangGraph Graph Basics

Introduces **LangGraph** as a framework for representing agents as directed graphs. Builds a minimal `START → llm → END` workflow with a `StateGraph`, a `State` class using `add_messages`, and an `llm_node()` function backed by `gpt-4o-mini`.

**Key concepts:** `StateGraph`, `TypedDict`, `add_messages`, `START`/`END`, `graph.compile()`, graph visualisation

---

### exercise_1_7 — Tool Integration (Linear + Conditional Workflow)

Wires all three tools into the graph. First as a **linear workflow** (`llm → tools → end`) using `ToolNode` and `.bind_tools()`. Then upgraded to a **conditional workflow** where the LLM decides at runtime whether tools are needed via `tools_condition` and `.add_conditional_edges()`.

**Key concepts:** `ToolNode`, `.bind_tools()`, `add_conditional_edges`, `tools_condition`, looping tool execution

---

## Unit 2 — Multi-Agent Systems

### exercise_2_2 — Conditional Edges (Refinement)

Standalone exercise reinforcing conditional routing from Unit 1 — revisits the `tools_condition` pattern in isolation, preparing for the multi-agent transition. Builds a clean `llm ⇄ tools` loop with graceful fallback to END when no tool call is needed.

**Key concepts:** `add_conditional_edges`, `tools_condition`, `tools → llm` feedback loop

---

### exercise_2_3 — One-Line Agents (`create_react_agent`)

Replaces the manual graph-building approach with LangGraph's **pre-built `create_react_agent()`**, creating a complete finance assistant in a single call. Demonstrates that the resulting object is a fully compiled graph compatible with `.stream()` and visualisation.

**Fix applied:** `matplotlib` added to the pip install cell — required for `python_repl_tool` to render closing price charts.

**Key concepts:** `create_react_agent()`, `name=` param, system prompt, tool list binding, `agent.stream()`

---

### exercise_2_5 — Swarm Multi-Agent Architecture

Upgrades from a single agent to a **two-agent swarm**:

| Agent | Name | Tools |
|-------|------|-------|
| Researcher | `researcher` | `wikipedia_tool`, `stock_data_tool`, `transfer_to_analyst` |
| Analyst | `analyst` | `python_repl_tool`, `transfer_to_researcher` |

Uses `create_handoff_tool()` so each agent can pass control to the other, and `create_swarm()` to assemble the system. `InMemorySaver` provides multi-turn memory keyed by `thread_id`.

**Key concepts:** `create_handoff_tool()`, `create_swarm()`, `default_active_agent`, `InMemorySaver`, `configurable`

---

### exercise_2_6 — Supervisor Multi-Agent Architecture

The capstone exercise. Replaces peer-to-peer handoffs with a **supervisor** agent that owns all routing decisions:

```
User → Supervisor → Researcher  (Wikipedia + stock data)
                 → Analyst      (Python visualisations)
```

Uses `create_supervisor()` from `langgraph-supervisor`. The supervisor delegates, never performs research or analysis itself. `add_handoff_back_messages=True` and `output_mode="full_history"` give the supervisor full visibility into worker outputs.

**Key concepts:** `create_supervisor()`, `add_handoff_back_messages`, `output_mode`, sequential delegation, `InMemorySaver` with checkpointing

Detailed notes: see [`exercise_2_6_summary.md`](exercise_2_6_summary.md)

---

## Architecture progression

```
1.3–1.5   Tools (wikipedia, stock data, Python REPL)
    ↓
1.6       LangGraph basics  (StateGraph, single LLM node)
    ↓
1.7       Single agent      (ToolNode, bind_tools, conditional edge)
    ↓
2.2       Refined routing   (conditional edge pattern revisited)
    ↓
2.3       Pre-built agent   (create_react_agent shorthand)
    ↓
2.5       Swarm             (peer-to-peer handoffs, create_swarm)
    ↓
2.6       Supervisor        (centralised orchestration, create_supervisor)
```

---

## File structure

```
.
├── data/                    # Stock price CSVs (AAPL, MSFT, AMZN, META, NFLX, TSLA)
├── images/                  # Diagram assets used in notebooks
├── course_helper_functions.py   # pretty_print_messages() helper
├── exercise_1_3.ipynb       # Tool 1: Wikipedia
├── exercise_1_4.ipynb       # Tool 2: Stock data
├── exercise_1_5.ipynb       # Tool 3: Python REPL
├── exercise_1_6.ipynb       # LangGraph graph basics
├── exercise_1_7.ipynb       # Tool integration
├── exercise_2_2.ipynb       # Conditional edges
├── exercise_2_3.ipynb       # One-line agents (create_react_agent)
├── exercise_2_5.ipynb       # Swarm multi-agent
├── exercise_2_6.ipynb       # Supervisor multi-agent
├── exercise_2_6_summary.md  # Detailed notes for exercise 2.6
└── .env                     # API keys (git-ignored)
```

---

## Security

| Check | Status |
|-------|--------|
| `.env` in `.gitignore` | PASS |
| Hardcoded API keys in notebooks | PASS — none found |
| `.claude/` config excluded | PASS |
| Notebook outputs scanned for secrets | PASS |
