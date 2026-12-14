# ContextIQ · Retrieval-Augmented AI Assistant

Ask questions about a webpage and see the passages behind the answer. ContextIQ uses LangChain to load and split one configured webpage, Ollama to embed its text, and FAISS to retrieve matching passages. Groq generates an answer from the retrieved context, and Streamlit shows the answer and source excerpts together.

## Run locally

Prerequisites: Python, a running Ollama instance with an embedding model available to your LangChain Ollama client, and a Groq API key.

```bash
git clone https://github.com/AnkitPorwal04/RAG_Project.git
cd RAG_Project
python -m pip install -r requirements.txt
```

Set `GROQ_API_KEY` in your environment or in a local `.env` file. Do not commit your key.

```bash
streamlit run app.py
```

The main app currently reads the URL set in `WebBaseLoader` in `app.py`. Change that URL to index a different page. The UI does not accept document uploads or maintain a document library.
