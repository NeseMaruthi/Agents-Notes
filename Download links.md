Python, Git & VS Code Setup Guide
Complete Windows Development Environment Setup

This guide explains how to install Python, Git, and Visual Studio Code extensions, create a Python virtual environment, and install the libraries required for AI Agent development.

1. Download Required Software
Python 3.14.2

Download Python for Windows (64-bit):

Download Python 3.14.2 – Windows AMD64

Installation instructions:

Run the downloaded installer.
Check Add Python to PATH.
Select Install Now.
Wait for the installation to complete.
Open CMD and verify:
cmd
python --version
pip --version

Git for Windows

Download Git 2.56.1 – Windows ARM64

Installation instructions:

Run the Git installer.
Follow the installation wizard.
Keep the recommended settings unless you have specific requirements.
Complete the installation.

Verify Git installation:

cmd
git --version


Note: The provided Git download is for ARM64 Windows devices. If your computer has an Intel or AMD processor, download the x64 installer from Git for Windows.

2. Install Visual Studio Code Extensions

Open Visual Studio Code.

Click the Extensions icon on the left sidebar.
Search for the following extensions.
Click Install.
Recommended Extensions
Extension	Purpose
Python (Microsoft)	Python language support
Pylance (Microsoft)	Python IntelliSense and code analysis
Python Debugger (Microsoft)	Python debugging
Jupyter	Run Jupyter notebooks
GitLens	Git integration and history
Code Runner	Run code snippets

Important: Installing the Python extension does not install Python itself. Install Python separately using the instructions above.

3. Create Your Project Folder

Create a project folder on your computer.

Example:

text
C:\Users\MSFTB\Downloads\Agent Project


Open this folder in Visual Studio Code:

Open VS Code.
Select File → Open Folder.
Select your Agent Project folder.
Open the terminal using:
text
Ctrl + `

4. Create a Python Virtual Environment

A virtual environment keeps project dependencies separate from other Python projects.

Run the following command inside your project folder:

cmd
python -m venv agent_env


This creates a virtual environment named agent_env.

Your folder structure will look like this:

text
Agent Project/
│
├── agent_env/
│
└── project files

5. Activate the Virtual Environment

Choose the appropriate command depending on your terminal.

Windows Command Prompt (CMD)
cmd
agent_env\Scripts\activate.bat

Windows PowerShell
powershell
.\agent_env\Scripts\Activate.ps1


If PowerShell blocks activation, you can allow scripts for the current terminal session:

powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass


Then activate again:

powershell
.\agent_env\Scripts\Activate.ps1

Verify Activation

After successful activation, your terminal should display:

text
(agent_env)


Example:

text
(agent_env) C:\Users\MSFTB\Downloads\Agent Project>

6. Upgrade pip

Once the virtual environment is activated, upgrade pip:

cmd
python -m pip install --upgrade pip

7. Install Required Python Packages

Install the following libraries for AI Agent development.

LangChain and LangGraph
cmd
python -m pip install langchain langgraph langchain-openai

LangChain Community and ChromaDB
cmd
python -m pip install langchain-community chromadb

CrewAI
cmd
python -m pip install crewai

FastAPI, Uvicorn and Streamlit
cmd
python -m pip install fastapi uvicorn streamlit

Environment Variables and Other Utilities
cmd
python -m pip install python-dotenv requests pydantic

LangSmith
cmd
python -m pip install langsmith

8. Complete Installation Command

Alternatively, after activating your virtual environment, install all required packages using one command:

cmd
python -m pip install --upgrade pip

python -m pip install langchain langgraph langchain-openai langchain-community chromadb crewai fastapi uvicorn streamlit python-dotenv requests pydantic langsmith

9. Verify Package Installation

Run the following command:

cmd
python -m pip list


To verify individual packages:

cmd
python -c "import langchain, langgraph, chromadb, fastapi, streamlit; print('All core packages installed successfully!')"

10. If Virtual Environment Is Not Working – Alternative Method (CMD)

If the virtual environment is not activating inside VS Code, try using Windows Command Prompt directly.

Step 1: Open CMD
Press Windows + R.
Type cmd.
Press Enter.
Step 2: Navigate to Your Project Folder

Run:

cmd
cd /d "C:\Users\MSFTB\Downloads\Agent Project"

Step 3: Create the Virtual Environment
cmd
python -m venv agent_env

Step 4: Activate the Virtual Environment
cmd
agent_env\Scripts\activate.bat

Step 5: Upgrade pip
cmd
python -m pip install --upgrade pip

Step 6: Install All Required Packages
cmd
python -m pip install langchain langgraph langchain-openai langchain-community chromadb crewai fastapi uvicorn streamlit python-dotenv requests pydantic langsmith

Step 7: Verify Installation
cmd
python -m pip list


Your environment is now ready for Python and AI Agent development.

11. Select the Python Interpreter in VS Code

After creating and activating your virtual environment:

Open your project in VS Code.
Press Ctrl + Shift + P.
Search for Python: Select Interpreter.
Select the interpreter inside your project:
text
.\agent_env\Scripts\python.exe

Open a new VS Code terminal.
Confirm that (agent_env) appears in the terminal.
12. Important Commands Reference
Task	Command
Check Python	python --version
Check pip	pip --version
Check Git	git --version
Create environment	python -m venv agent_env
Activate CMD	agent_env\Scripts\activate.bat
Activate PowerShell	.\agent_env\Scripts\Activate.ps1
Upgrade pip	python -m pip install --upgrade pip
List packages	python -m pip list
Deactivate environment	deactivate
Final Checklist
Python installed successfully.
Python added to PATH.
Git installed successfully.
Visual Studio Code installed.
Python extension installed.
Pylance extension installed.
Project folder created.
Virtual environment created.
Virtual environment activated.
pip upgraded.
Required Python packages installed.
Python interpreter selected in VS Code.
Packages verified successfully.

Congratulations!

Your Windows development environment is ready for building Python applications, LangChain projects, LangGraph workflows, CrewAI agents, RAG applications, and FastAPI-based AI services.
