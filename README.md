# Agents SDK - Agentic AI - Lab 02

This lab focuses on building agents properly with the OpenAI Agents SDK, including:

- clear and effective agent instructions
- model settings and behavior control
- structured output with Pydantic models
- practical agent design patterns for real-world workflows

## Project Structure

```text
.
|-- main.py
|-- pyproject.toml
|-- README.md
`-- notebook/
	`-- 02_creating_agents.ipynb
```

## Prerequisites

- Python 3.11+
- uv (recommended) or pip
- A model endpoint compatible with OpenAI-style chat completions

## Installation

Using uv (recommended):

```powershell
uv sync
```

If you want to run Jupyter manually, ensure the kernel is available:

```powershell
uv run python -m ipykernel install --user --name agentic-lab02
```

## Environment Variables

Create a `.env` file in the project root with:

```env
OLLAMA_API_KEY=your_api_key_here
BASE_URL=https://your-openai-compatible-endpoint/v1
LLM_MODEL=your-model-name
```

The notebook reads these values using `python-dotenv`.

## Run The Lab Notebook

Open and execute:

- `notebook/02_creating_agents.ipynb`

Recommended order:

1. Run the setup/import cells first.
2. Confirm `.env` values are loaded.
3. Run each section in sequence (instructions, model settings, structured output, patterns).

## What You Will Practice

- Designing high-quality `instructions` for consistent behavior
- Tuning `ModelSettings` (`temperature`, `max_tokens`)
- Enforcing reliable typed output with `output_type`
- Implementing practical classifier/analyzer style agents
- Using dynamic instructions for runtime context

## Troubleshooting

- If authentication fails, verify `OLLAMA_API_KEY` and `BASE_URL`.
- If model calls fail, check `LLM_MODEL` spelling and endpoint compatibility.
- If imports fail in notebook cells, run `uv sync` again and restart the kernel.

## Notes

- `main.py` is a minimal starter script and not the primary lab flow.
- The main learning content for this lab is in the notebook.
