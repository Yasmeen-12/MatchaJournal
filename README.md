# MatchaJournal

MatchaJournal is a calm, AI-powered journaling app that helps you reflect on your day, manage small tasks, track your mood, and stay focused with a built-in Pomodoro timer.

The app combines a Flask backend, a simple frontend experience, and Groq-powered AI responses to create a mindful journaling experience.

## Features

- AI journaling chat with a supportive companion
- Mood and emotion detection from journal entries
- Task management and progress tracking
- Pomodoro timer for focus sessions
- Daily summaries and personal insights
- Local browser-based storage for tasks, messages, and session data

## Tech Stack

- Python with Flask
- Groq API for AI responses
- JavaScript with Dexie.js for local storage
- Tailwind CSS for styling

## Requirements

- Python 3.11 or newer
- A Groq API key

## Installation

1. Open the project folder:
   ```powershell
   cd C:\MatchaJournal
   ```

2. Install the Python dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root with your Groq API key:
   ```env
   GROQ_API_KEY=your_api_key_here
   ```

## Running the App

Start the Flask server:

```powershell
python app.py
```

Then open your browser and go to:

```text
http://127.0.0.1:5000
```

## Project Structure

- `app.py` - Flask backend and API routes
- `templates/` - HTML templates
- `static/` - CSS, JavaScript, and assets
- `system_prompt.txt` - instructions for the AI behavior
- `requirements.txt` - Python package dependencies

## Notes

- The chat feature depends on a valid Groq API key.
- Data is stored locally in the browser using Dexie.js, so clearing browser data may remove saved sessions and tasks.

## License

This project is for personal use and learning purposes.
