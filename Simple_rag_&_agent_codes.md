### 1. Memory code in Rag using ChromaDB
```python
import chromadb

# Create vector database
client = chromadb.Client()

collection = client.create_collection("memory")

# Store memories
collection.add(
    documents=[
        "User knows Python",
        "User is learning Agentic AI",
        "User works on banking applications"
    ],
    ids=["1", "2", "3"]
)

# Retrieve relevant memory
result = collection.query(
    query_texts=["What AI technology is the user learning?"],
    n_results=2
)

print(result["documents"])
```
