# ResearchMind: Multi-Agent Research System

An AI research assistant that searches the web, writes a short report and critiques it.

## Features
- Web search using Tavily
- Web page text extraction using BeautifulSoup
- Report writing with Google Gemini
- Automatic review with a score, strengths and areas to improve
- Simple Streamlit interface

## Workflow
Topic → Search → Reader → Writer → Critic

## Tech Stack
Python, Streamlit, LangChain, Google Gemini, Tavily, BeautifulSoup

## Project Structure
- `app.py`: Streamlit web app
- `agents.py`: Gemini model, agents, writer and critic chains
- `tools.py`: web search and scraping tools
- `pipeline.py`: command-line agent pipeline
- `requirements.txt`: dependencies

## Run Locally
```bash
pip install -r requirements.txt
```

Create a `.env` file:
```
GOOGLE_API_KEY=your_google_key
TAVILY_API_KEY=your_tavily_key
```

Start the app:
```bash
streamlit run app.py
```

## Limitations
Reports are based on limited web content and may contain errors. Verify important facts.
