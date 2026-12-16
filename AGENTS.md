# AGENTS.md

## Project Overview
BrightPath Course Advisor is a streaming AI-powered course recommendation
application built using Python, Streamlit, Microsoft Foundry and GPT-4.1-mini.

## Technology Stack
- Python 3.12
- Streamlit
- OpenAI Python SDK 2.x
- Microsoft Foundry
- Azure OpenAI Responses API
- python-dotenv
- JSON course catalogue

## Project Architecture
- app.py: Streamlit user interface and chat history.
- advisor.py: AI client, configuration, prompt grounding, streaming and errors.
- check_connection.py: Azure connection verification.
- data/courses.json: BrightPath course catalogue.
- prompts/system_prompt.md: Assistant role and instructions.
- .env: Local environment variables and secrets.

## Development Rules
1. Keep AI logic inside advisor.py.
2. Keep the user interface inside app.py.
3. Use the OpenAI Responses API.
4. Use the Azure OpenAI v1 endpoint.
5. Never use the legacy AzureOpenAI api_version pattern.
6. Never hard-code API keys or secrets.
7. Never commit the .env file.
8. Ground course recommendations only in data/courses.json.
9. Never invent course names, fees, dates or discounts.
10. Preserve the existing project architecture unless explicitly requested.

## Testing
Before considering changes complete:
- Run Python syntax checks.
- Verify dependencies.
- Run python check_connection.py when testing Azure connectivity.
- Run streamlit run app.py to test the application.
- Verify that .env is excluded from Git.

## Security
- Never print or expose API keys.
- Never commit .env.
- Do not collect unnecessary sensitive personal information.
- Use Streamlit Community Cloud Secrets for online deployment.

## Code Quality
- Write readable and maintainable Python.
- Use meaningful function and variable names.
- Add comments explaining important design decisions.
- Avoid unnecessary dependencies and infrastructure.