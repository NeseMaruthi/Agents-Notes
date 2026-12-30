### Most Important and Commonly Used LangChain Methods (Python) Lang chain code for Groq
---
#### 1. Chat Models / LLM methods
```python
import os
from langchain_groq import ChatGroq
from dotenv import load_dotenv

load_dotenv()

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0,
    api_key=os.getenv("GROQ_API_KEY")
)
response = llm.invoke("What is LangChain?")
print(response.content)


# AI Enterprise Assistant

## Project Description
An enterprise-level AI assistant application.

## Technologies
- Python
- FastAPI
- Uvicorn
- Pytest

## Environment Setup
python -m venv .venv1

## Activate Environment
.\.venv1\Scripts\Activate.ps1

## Install Dependencies
pip install -r requirements.txt

## Run Application
python -m uvicorn app.main:app --reload

## API Documentation
http://127.0.0.1:8000/docs

## Run Tests
python -m pytest -v
```

---
