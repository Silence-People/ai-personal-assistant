# AI Personal Assistant

A lightweight web-based AI assistant built with Flask and the OpenAI API. Ask questions in natural language or paste in an email to get a quick summary — all through a clean, minimal interface.

---

## Features

- **Ask Anything** — get answers to general questions using GPT-5.4 as a conversational assistant
- **Email Summarizer** — paste any email and receive a concise 2–3 sentence summary
- Auto-expanding textarea for comfortable email input
- Async form handling with loading indicators

---

## Tech Stack

- **Backend:** Python, Flask
- **AI:** OpenAI Chat Completions API (GPT-5.4)
- **Frontend:** Vanilla HTML, CSS, JavaScript
- **Config:** python-dotenv

---

## Getting Started

### Prerequisites

- Python 3.8+
- An OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Silence_People/ai-personal-assistant.git
   cd ai-personal-assistant
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**

   Create a `.env` file in the root directory:
   ```
   OPEN_AI_KEY=your_openai_api_key_here
   ```

4. **Run the app**
   ```bash
   python app.py
   ```

5. **Navigate to the App Link**
---

## Project Structure

```
ai-personal-assistant/
├── app.py                  # Flask backend with /ask and /summarize routes
├── templates/
│   └── index.html          # Frontend UI
├── static/
│   └── style.css           # Styles
├── .env                    # API key (not committed)       
├── requirements.txt
└── README.md
```

---

## API Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Renders the main UI |
| POST | `/ask` | Accepts a question, returns an AI-generated answer |
| POST | `/summarize` | Accepts email text, returns a 2–3 sentence summary |

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPEN_AI_KEY` | Your OpenAI API key |

---

## Requirements

```
flask
openai
python-dotenv
```

Generate with:
```bash
pip freeze > requirements.txt
```

---

## Future Improvements

- Persistent chat history with multi-turn conversation support
- User authentication and per-user session management
- Database storage for past queries and summaries (SQLite / PostgreSQL)
- Gmail API integration for direct email fetching
- Streaming responses for real-time output

---

## License

MIT