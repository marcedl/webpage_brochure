Webpage Brochure Generator

A Python project that scrapes a company's landing page and generates a professional brochure using AI — with a real-time streaming interface built with Gradio.
Built as part of the LLM Engineering course by Ed Donner.

What it does

Enter a company name and URL, select an AI model, and get a formatted markdown brochure generated in real time — streamed token by token as the model writes it.

Models supported

ModelProviderNotesGPT-4.1-miniOpenAIFast and reliableClaude SonnetAnthropicStrong at structured writingGemini FlashGoogle (via LiteLLM)Requires free tier or billingllama3.2Ollama (local)Runs fully offline

Interface
Built with Gradio — runs in the browser, no frontend code required.

How it works

The scraper fetches the landing page content from the provided URL
The content is passed as a prompt to the selected model
The model generates a markdown brochure streamed back in real time
Gradio displays the brochure as it's being written

Each model has its own streaming function (stream_gpt, stream_claude, stream_gemini, stream_ollama) that handles the provider-specific API syntax.
Project structure
├── main.ipynb   # Main notebook
├── scraper.py               # Website scraping logic
├── .env                     # API keys (not included in repo)
└── README.md

Setup

Clone the repository and create a virtual environment:

bashgit clone https://github.com/marcedl/webpage_brochure.git
cd webpage_brochure
uv venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux

Install dependencies:

bashuv pip install openai anthropic litellm gradio python-dotenv requests

Create a .env file with your API keys:

OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=AIza...
GEMINI_API_KEY=AIza...      # same key as GOOGLE_API_KEY, required by LiteLLM

For Ollama (local model), install and pull the model:

bashollama pull llama3.2
ollama serve

Run the notebook and launch the Gradio interface.

Key concepts demonstrated

Multi-provider streaming — each provider handles streaming differently; OpenAI and Anthropic use their own clients, Gemini uses LiteLLM
Real-time UI with Gradio — yield instead of return streams the response token by token
Web scraping — landing page content fetched and passed directly as context to the model
Local LLM with Ollama — runs llama3.2 fully offline, no API key needed

Author
Marcela — Analytics & AI Engineer
Building in public while transitioning into AI Engineering.