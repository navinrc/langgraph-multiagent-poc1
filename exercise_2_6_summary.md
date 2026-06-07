# Exercise 2.6 — Supervisor Agents

## Overview

This notebook implements a **supervisor multi-agent architecture** using LangGraph. A supervisor agent orchestrates two specialised worker agents, delegating tasks and synthesising responses without doing any work itself.

## Architecture

```
User → Supervisor → Researcher  (Wikipedia + Stock data)
                 → Analyst      (Python REPL / visualisations)
```

| Agent | Name | Tools | Role |
|-------|------|-------|------|
| Supervisor | `supervisor` | — | Routes tasks, responds to user |
| Research worker | `researcher` | `wikipedia_tool`, `stock_data_tool` | Factual lookups & stock data |
| Analyst worker | `analyst` | `python_repl_tool` | Code execution & charts |

## Key Concepts

- **`create_react_agent()`** — builds each worker as a tool-calling ReAct agent in one call.
- **`create_supervisor()`** — from `langgraph-supervisor`; wires up the supervisor with handoff routing, conversation history, and output mode control.
- **`add_handoff_back_messages=True`** — inserts explicit transfer messages when a worker hands control back to the supervisor.
- **`output_mode="full_history"`** — includes the complete worker message chain in the supervisor's context.
- **`InMemorySaver` checkpointer** — enables multi-turn memory via `thread_id`.

## Dependencies

```
wikipedia==1.4.0
langchain-core==0.3.69
langgraph==0.5.3
langchain-openai==0.3.28
langchain-experimental==0.3.4
langgraph-supervisor==0.0.27
pydantic==2.11.9
matplotlib
```

## Setup

1. Create a `.env` file in the project root:
   ```
   OPENAI_API_KEY=sk-...
   ```
2. Install dependencies (run the first code cell).
3. Run all cells top-to-bottom.



