# Doc Embeddings

A Streamlit application for question answering over uploaded PDF documents using embeddings and retrieval.

## Stack

- Python and Streamlit
- LangChain
- FAISS vector search
- Hugging Face and Sentence Transformers
- PyMuPDF

## Infrastructure

- Docker image: `ahilxdesigns/pdf-ai-assistant:latest`
- **Render** runs the live Docker image from the ahilxdesigns-owned provider account.
- Docker Compose provides a repeatable local runtime.
- Model and provider values must be supplied through platform environment variables.

Live application: [https://pdf-ai-assistant.onrender.com/](https://pdf-ai-assistant.onrender.com/)

The Render free instance may take 50 seconds or more to wake after inactivity.

## Local development

```bash
pip install -r requirements.txt
streamlit run app.py
```

Do not commit provider keys, model tokens, or uploaded documents containing sensitive information.