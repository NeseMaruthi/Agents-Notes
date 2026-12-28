### Production level AI project folder structure 

```python
ai_application/
│
├── app/
│   ├── main.py
│   ├── config.py
│   ├── dependencies.py
│   │
│   ├── api/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── dependencies/
│   │   └── schemas/
│   │
│   ├── core/
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   ├── logging.py
│   │   └── constants.py
│   │
│   ├── models/
│   │   ├── database_models.py
│   │   └── schemas.py
│   │
│   ├── services/
│   │   ├── llm_service.py
│   │   ├── embedding_service.py
│   │   └── user_service.py
│   │
│   ├── agents/
│   │   ├── state.py
│   │   ├── nodes.py
│   │   ├── edges.py
│   │   ├── tools.py
│   │   ├── prompts.py
│   │   ├── graph.py
│   │   └── memory.py
│   │
│   ├── rag/
│   │   ├── loaders/
│   │   ├── chunking/
│   │   ├── embeddings/
│   │   ├── vectorstore/
│   │   ├── retrievers/
│   │   └── pipelines/
│   │
│   ├── repositories/
│   │   ├── user_repository.py
│   │   └── chat_repository.py
│   │
│   ├── integrations/
│   │   ├── external_apis.py
│   │   └── third_party_services.py
│   │
│   └── utils/
│       ├── helpers.py
│       └── validators.py
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── api/
│   ├── agents/
│   ├── rag/
│   └── conftest.py
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── uploads/
│   └── sample/
│
├── prompts/
│   ├── system_prompts/
│   └── agent_prompts/
│
├── migrations/
│
├── scripts/
│
├── notebooks/
│
├── frontend/
│
├── deployment/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── kubernetes/
│
├── monitoring/
│
├── logs/
│
├── docs/
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── pyproject.toml
├── alembic.ini
├── README.md
└── Makefile
```
