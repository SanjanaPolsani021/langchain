# LangGraph SkillMap Example

A runnable beginner-friendly LangGraph workflow in Jupyter Notebook. The graph maintains task state, creates a short plan, and produces a summarized result.

## Project files

- [file_Langgraph final code.ipynb](file_Langgraph%20final%20code.ipynb) — notebook implementation
- [requirements.txt](requirements.txt) — Python dependencies
- [.gitignore](.gitignore) — ignored Python and environment files
- [LICENSE](LICENSE) — MIT License

## Requirements

- Python 3.10 or newer
- Jupyter or VS Code with a Python kernel

## Setup

1. Clone the repository:

```bash
git clone https://github.com/SanjanaPolsani021/langchain.git
cd langchain
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
. .venv/Scripts/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
pip install notebook
```

4. Open the notebook and select the project Python kernel:

```bash
jupyter notebook "file_Langgraph final code.ipynb"
```

## Workflow

The example graph contains two nodes:

1. **Planner** — converts the input task into a short plan.
2. **Executor** — combines the plan and task into a final result.

## Example output

```text
Completed workflow for: Build a LangGraph agent
Plan: Understand: Build a LangGraph agent -> Choose the required steps -> Summarize the outcome
```

## API keys

The basic example does not require API keys. If you extend it with Gemini, Tavily, or another external service, store credentials in a local `.env` file and never commit that file.

## License

This project is licensed under the [MIT License](LICENSE).
