# BrightPath Course Advisor

An AI-powered course advisor chatbot built using Python, Streamlit, and Microsoft Foundry GPT-4.1-mini.

## Project Overview

BrightPath Course Advisor helps students and working professionals select suitable courses based on their educational background, skills, and career goals.

## Features

- AI-powered course recommendations
- JSON-based course catalogue grounding
- Streaming AI responses
- Maximum two course recommendations
- Temperature control
- Token usage display
- Friendly API error handling
- Secure environment configuration

## Tech Stack

- Python 3.12
- Streamlit
- Microsoft Foundry
- GPT-4.1-mini
- OpenAI Python SDK
- Azure OpenAI Responses API
- JSON
- python-dotenv

## Project Structure

- data/courses.json
- prompts/system_prompt.md
- .env.example
- .gitignore
- AGENTS.md
- README.md
- advisor.py
- app.py
- check_connection.py
- requirements.txt

## Setup and Installation

Create and activate a virtual environment:

    python -m venv .venv
    .venv\Scripts\Activate.ps1

Install dependencies:

    pip install -r requirements.txt

## Environment Configuration

Create a local .env file using .env.example as a reference.

Configure these variables:

    AZURE_OPENAI_ENDPOINT=your-azure-openai-endpoint
    AZURE_OPENAI_API_KEY=your-api-key
    AZURE_OPENAI_DEPLOYMENT=gpt-4.1-mini

Never commit your .env file or expose your API key.

## Verify Azure Connection

    python check_connection.py

## Run the Application

    streamlit run app.py

Open http://localhost:8501 in your browser.

## Architecture

1. User enters a message through the Streamlit interface.
2. Conversation history is maintained using Streamlit session state.
3. Course information is loaded from the JSON catalogue.
4. System instructions are loaded from the separate prompt file.
5. Course catalogue data is injected into the system instructions.
6. GPT-4.1-mini processes the request through the Responses API.
7. Responses are streamed to the user.
8. Token usage is displayed when available.

## Testing

The application was tested against scenarios covering:

- Greetings and course enquiries
- Course recommendations
- Prerequisite requirements
- Unknown courses and discounts
- Off-topic questions
- Sensitive personal information
- Attempts to reveal system instructions

## What I Learned

- Integrating Microsoft Foundry models with Python.
- Using the OpenAI Responses API.
- Implementing streaming AI responses.
- Grounding LLM responses using structured JSON data.
- Managing conversation history and token usage.
- Handling API errors and protecting application secrets.

## Future Improvements

- Deploy through Streamlit Community Cloud.
- Expand the course catalogue.
- Improve recommendation evaluation.
- Add user feedback and analytics.

## Author

**Anish Kumar**

MCA – Artificial Intelligence and Machine Learning

**Netsmartz**

---

## Live Demo

Try the deployed application here:

**[Launch BrightPath Course Advisor](https://mini-01-course-advisor.streamlit.app/)**

The application is deployed using Streamlit Community Cloud and powered by GPT-4.1-mini on Microsoft Foundry.

## Project Screenshots

The application screenshot is available in `docs/screenshot.png`.

