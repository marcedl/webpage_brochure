# Webpage Brochure Generator

A Python project that scrapes a company's landing page and generates a professional brochure using AI — with a real-time streaming interface built with Gradio.

Built as part of the [LLM Engineering course](https://www.udemy.com/course/llmengineering/) by Ed Donner.

## What it does

Enter a company name and URL, select an AI model, and get a formatted markdown brochure generated in real time — streamed token by token as the model writes it.

## Models supported

| Model | Provider | Notes |
|---|---|---|
| GPT-4.1-mini | OpenAI | Fast and reliable |
| Claude Sonnet | Anthropic | Strong at structured writing |
| Gemini Flash | Google (via LiteLLM) | Requires free tier or billing |
| llama3.2 | Ollama (local) | Runs fully offline |

## Interface

Built with Gradio — runs in the browser, no frontend code required.

## How it works

1. The scraper fetches the landing page content from the provided URL
2. The content is passed as a prompt to the selected model
3. The model generates a markdown brochure streamed back in real time
4. Gradio displays the brochure as it's being written

Each model has its own streaming function (`stream_gpt`, `stream_claude`, `stream_gemini`, `stream_ollama`) that handles the provider-specific API syntax.

## Project structure

```
├── main.ipynb               # Main notebook
├── scraper.py               # Website scraping logic
├── .env                     # API keys (not included in repo)
└── README.md
```

## Setup

1. Clone the repository and create a virtual environment:

```bash
git clone https://github.com/marcedl/webpage_brochure.git
cd webpage_brochure
uv venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux
```

2. Install dependencies:

```bash
uv pip install openai anthropic litellm gradio python-dotenv requests
```

3. Create a `.env` file with your API keys:

```
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=AIza...
GEMINI_API_KEY=AIza...      # same key as GOOGLE_API_KEY, required by LiteLLM
```

4. For Ollama (local model), install and pull the model:

```bash
ollama pull llama3.2
ollama serve
```

5. Run the notebook and launch the Gradio interface.

## Key concepts demonstrated

- **Multi-provider streaming** — each provider handles streaming differently; OpenAI and Anthropic use their own clients, Gemini uses LiteLLM
- **Real-time UI with Gradio** — `yield` instead of `return` streams the response token by token
- **Web scraping** — landing page content fetched and passed directly as context to the model
- **Local LLM with Ollama** — runs llama3.2 fully offline, no API key needed

## Author

Marcela — Analytics & AI Engineer  
Building in public while transitioning into AI Engineering.  
[GitHub](https://github.com/marcedl) · [LinkedIn](https://www.linkedin.com/in/marcela-de-leon)
