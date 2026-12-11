# Doc Embeddings

A Streamlit application for question answering over uploaded PDF documents using embeddings and retrieval.

## Stack

- Python and Streamlit
- LangChain
- FAISS vector search
- Hugging Face and Sentence Transformers
- PyMuPDF

## Infrastructure

- **Render** hosts the current web application.
- **Docker** and Docker Compose provide a repeatable runtime.
- GitHub workflow configuration is included for deployment automation.
- Model and provider values must be supplied through platform environment variables.

Current deployment: [https://pdf-ai-assistant.onrender.com/](https://pdf-ai-assistant.onrender.com/)

## Local development

```bash
pip install -r requirements.txt
streamlit run app.py
```

Do not commit provider keys, model tokens, or uploaded documents containing sensitive information.