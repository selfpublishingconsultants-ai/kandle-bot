# Kandle Lead Bot

This repository contains the intelligent RAG Chatbot and Lead Generation system for **Kandle Direct Publishing**. 

## Features
- **RAG Chatbot**: Answers user queries based on the Kandle Direct Publishing knowledge base (markdown documents).
- **Lead Capture**: Collects user name, email, and phone number after interacting with the user.
- **Google Sheets Integration**: Automatically sends captured leads to a Google Sheet via a Webhook URL.
- **Local Dashboard**: A simple dashboard to view captured leads.

## Setup
1. Clone the repository.
2. Install the required dependencies: `pip install -r requirements.txt`
3. Create a `.env` file with your environment variables (LLM API key, Webhook URL, Admin password).
4. Run the application: `python app.py`

## Structure
- `app.py`: The main Flask backend and LangChain/Groq RAG integration.
- `frontend/`: Contains the frontend HTML, JS, and CSS for the chat widget and dashboard.
- `data/source_documents/`: The markdown files serving as the knowledge base for the RAG bot.
