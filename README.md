# A conversation between GPT and Llama

Two chat models take turns with contrasting system prompts. Each sees its own earlier replies as assistant messages.

[Read the notebook](main.ipynb)

## Try it

Change one persona to a skeptical editor and compare how often the other model revises an answer. The conversation crosses both providers.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Start Ollama and run `ollama pull llama3.2`. The client expects port 11434.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.
