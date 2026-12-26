# Barber Salon Booking & AI Chatbot Assistant

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)


Multi-interface salon booking assistant combining a **FastAPI** backend (`endpoints1.py`), **Streamlit** web UI (`app1.py`), **LangChain + Gemini/OpenAI** conversational logic (`chatbot1.py`), and **Supabase** integration (`supabaseClients.js`).

## Project Structure
```
Barber-Salon-Chatbot-Assistent-Using-Rag/
├── app1.py                 # Streamlit salon assistant UI
├── endpoints1.py           # FastAPI REST endpoints
├── chatbot1.py             # LangChain conversational booking logic
├── supabaseClients.js      # Supabase client configuration
├── debug_connection.py     # Connection diagnostics
└── requirements1.txt       # Python dependencies
```

## Tech Stack
Python · FastAPI · Streamlit · LangChain · Google Gemini / OpenAI · Supabase (JS)

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Barber-Salon-Chatbot-Assistent-Using-Rag.git
cd Barber-Salon-Chatbot-Assistent-Using-Rag
pip install -r requirements1.txt
# Configure API keys in a local .env file
streamlit run app1.py
# Or run the FastAPI backend:
uvicorn endpoints1:app --reload
```

## Security Note
- `.env1` (9 non-empty lines) is currently committed in the repository; rotate exposed credentials and remove `.env1` from Git tracking.

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
