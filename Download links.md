Python link
https://www.python.org/ftp/python/3.14.2/python-3.14.2-amd64.exe?utm_source=chatgpt.com


git download link
https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.2/Git-2.56.1.2-arm64.exe

install python in VS code extensions

**If virtual environment not working Try this method**
>> Use CMD (easiest)
* Press Windows + R.
* Type cmd and press Enter.
* Run these commands:

cd /d "C:\Users\MSFTB\Downloads\Agent Project"

agent_env\Scripts\activate.bat

# Create a project folder, open it in VS Code, then run:
python -m venv agent_env
# Windows PowerShell:
.\\agent_env\\Scripts\\Activate.ps1
# Windows Command Prompt:
agent_env\\Scripts\\activate

python -m pip install --upgrade pip

python -m pip install langchain langgraph langchain-openai

python -m pip install langchain-community chromadb

python -m pip install crewai

python -m pip install fastapi uvicorn streamlit

python -m pip install python-dotenv requests pydantic

python -m pip install langsmith

python -m pip install fastapi uvicorn streamlit
