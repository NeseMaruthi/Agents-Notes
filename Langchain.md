Most Important and Commonly Used LangChain Methods (Python) Lang chain code for Groq
------------------------------------------------------------------------------------------------------------------------------
#1. Chat Models / LLM methods
```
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
```

------------------------------------------------------------------------------------------------------------------------------
