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


from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_root_endpoint():
    response = client.get("/")

    assert response.status_code == 200
    assert response.json()["message"] == "welcome to AI Enterprise Assistant"
    assert response.json()["status"] == "Application is running"


def test_health_endpoint():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json()["status"] == "healthy"


def test_swagger_documentation():
    response = client.get("/docs")

    assert response.status_code == 200

```

---
