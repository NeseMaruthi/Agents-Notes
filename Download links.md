Python link
https://www.python.org/ftp/python/3.14.2/python-3.14.2-amd64.exe?utm_source=chatgpt.com


git download link
https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.2/Git-2.56.1.2-arm64.exe

# Create a project folder, open it in VS Code, then run:
python -m venv agent_env
# Windows PowerShell:
.\\agent_env\\Scripts\\Activate.ps1
# Windows Command Prompt:
agent_env\\Scripts\\activate
python -m pip install --upgrade pip
pip install langchain langgraph langchain-openai
pip install langchain-community chromadb
pip install crewai
pip install fastapi uvicorn streamlit
pip install python-dotenv requests pydantic
pip install langsmith
