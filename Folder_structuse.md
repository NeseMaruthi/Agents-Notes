LangGraph Chatbot Project

A modular LangGraph chatbot application with state management, nodes, edges, and checkpoint persistence.

1. Project Folder Structure
text
```python
langgraph_project/
│
├── app/
│   ├── __init__.py
│   │
│   ├── graph/
│   │   ├── __init__.py
│   │   ├── state.py
│   │   ├── nodes.py
│   │   ├── edges.py
│   │   └── workflow.py
│   │
│   ├── checkpointer/
│   │   ├── __init__.py
│   │   └── persistence.py
│   │
│   ├── tools/
│   │   ├── __init__.py
│   │   └── custom_tools.py
│   │
│   ├── prompts/
│   │   ├── __init__.py
│   │   └── chatbot_prompt.py
│   │
│   └── config.py
│
├── main.py
├── .env
├── requirements.txt
└── README.md
```
