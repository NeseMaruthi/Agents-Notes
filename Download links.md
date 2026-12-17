# Python, Git & VS Code Setup Guide

## Complete Windows Development Environment Setup

This guide explains how to install Python, Git, and Visual Studio Code extensions, create a Python virtual environment, and install the libraries required for AI Agent development.

* * *

## 1\. Download Required Software

### Python 3.14.2

Download Python for Windows (64-bit):

[Download Python 3.14.2 – Windows AMD64](https://www.python.org/ftp/python/3.14.2/python-3.14.2-amd64.exe)

**Installation instructions:**

1.  Run the downloaded installer.
2.  Check **Add Python to PATH**.
3.  Select Install Now.
4.  Wait for the installation to complete.
5.  Open CMD and verify:

cmd

```cmd
python --version
pip --version
```

### Git for Windows

[Download Git 2.56.1 – Windows ARM64](https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.2/Git-2.56.1.2-arm64.exe)

**Installation instructions:**

1.  Run the Git installer.
2.  Follow the installation wizard.
3.  Keep the recommended settings unless you have specific requirements.
4.  Complete the installation.

Verify Git installation:

cmd

```cmd
git --version
```

**Note:** The provided Git download is for ARM64 Windows devices. If your computer has an Intel or AMD processor, download the x64 installer from [Git for Windows](https://git-scm.com/install/windows).

* * *

## 2\. Install Visual Studio Code Extensions

Open Visual Studio Code.

1.  Click the Extensions icon on the left sidebar.
2.  Search for the following extensions.
3.  Click Install.

### Recommended Extensions

| Extension | Purpose |
| --- | --- |
| Python (Microsoft) | Python language support |
| Pylance (Microsoft) | Python IntelliSense and code analysis |
| Python Debugger (Microsoft) | Python debugging |
| Jupyter | Run Jupyter notebooks |
| GitLens | Git integration and history |
| Code Runner | Run code snippets |

**Important:** Installing the Python extension does not install Python itself. Install Python separately using the instructions above.

* * *

## 3\. Create Your Project Folder

Create a project folder on your computer.

Example:

text

```plaintext
C:\Users\MSFTB\Downloads\Agent Project
```

Open this folder in Visual Studio Code:

1.  Open VS Code.
2.  Select File → Open Folder.
3.  Select your Agent Project folder.
4.  Open the terminal using:

text

```plaintext
Ctrl + `
```

* * *

## 4\. Create a Python Virtual Environment

A virtual environment keeps project dependencies separate from other Python projects.

Run the following command inside your project folder:

cmd

```cmd
python -m venv agent_env
```

This creates a virtual environment named `agent_env`.

Your folder structure will look like this:

text

```plaintext
Agent Project/
│
├── agent_env/
│
└── project files
```

* * *

## 5\. Activate the Virtual Environment

Choose the appropriate command depending on your terminal.

### Windows Command Prompt (CMD)

cmd

```cmd
agent_env\Scripts\activate.bat
```

### Windows PowerShell

powershell

```powershell
.\agent_env\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can allow scripts for the current terminal session:

powershell

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

powershell

```powershell
.\agent_env\Scripts\Activate.ps1
```

### Verify Activation

After successful activation, your terminal should display:

text

```plaintext
(agent_env)
```

Example:

text

```plaintext
(agent_env) C:\Users\MSFTB\Downloads\Agent Project>
```

* * *

## 6\. Upgrade pip

Once the virtual environment is activated, upgrade pip:

cmd

```cmd
python -m pip install --upgrade pip
```

* * *

## 7\. Install Required Python Packages

Install the following libraries for AI Agent development.

### LangChain and LangGraph

cmd

```cmd
python -m pip install langchain langgraph langchain-openai
```

### LangChain Community and ChromaDB

cmd

```cmd
python -m pip install langchain-community chromadb
```

### CrewAI

cmd

```cmd
python -m pip install crewai
```

### FastAPI, Uvicorn and Streamlit

cmd

```cmd
python -m pip install fastapi uvicorn streamlit
```

### Environment Variables and Other Utilities

cmd

```cmd
python -m pip install python-dotenv requests pydantic
```

### LangSmith

cmd

```cmd
python -m pip install langsmith
```

* * *

## 8\. Complete Installation Command

Alternatively, after activating your virtual environment, install all required packages using one command:

cmd

```cmd
python -m pip install --upgrade pip

python -m pip install langchain langgraph langchain-openai langchain-community chromadb crewai fastapi uvicorn streamlit python-dotenv requests pydantic langsmith
```

* * *

## 9\. Verify Package Installation

Run the following command:

cmd

```cmd
python -m pip list
```

To verify individual packages:

cmd

```cmd
python -c "import langchain, langgraph, chromadb, fastapi, streamlit; print('All core packages installed successfully!')"
```

* * *

## 10\. If Virtual Environment Is Not Working – Alternative Method (CMD)

If the virtual environment is not activating inside VS Code, try using Windows Command Prompt directly.

### Step 1: Open CMD

1.  Press `Windows + R`.
2.  Type `cmd`.
3.  Press Enter.

### Step 2: Navigate to Your Project Folder

Run:

cmd

```cmd
cd /d "C:\Users\MSFTB\Downloads\Agent Project"
```

### Step 3: Create the Virtual Environment

cmd

```cmd
python -m venv agent_env
```

### Step 4: Activate the Virtual Environment

cmd

```cmd
agent_env\Scripts\activate.bat
```

### Step 5: Upgrade pip

cmd

```cmd
python -m pip install --upgrade pip
```

### Step 6: Install All Required Packages

cmd

```cmd
python -m pip install langchain langgraph langchain-openai langchain-community chromadb crewai fastapi uvicorn streamlit python-dotenv requests pydantic langsmith
```

### Step 7: Verify Installation

cmd

```cmd
python -m pip list
```

Your environment is now ready for Python and AI Agent development.

* * *

## 11\. Select the Python Interpreter in VS Code

After creating and activating your virtual environment:

1.  Open your project in VS Code.
2.  Press `Ctrl + Shift + P`.
3.  Search for **Python: Select Interpreter**.
4.  Select the interpreter inside your project:

text

```plaintext
.\agent_env\Scripts\python.exe
```

5.  Open a new VS Code terminal.
6.  Confirm that `(agent_env)` appears in the terminal.

* * *

## 12\. Important Commands Reference

| Task | Command |
| --- | --- |
| Check Python | `python --version` |
| Check pip | `pip --version` |
| Check Git | `git --version` |
| Create environment | `python -m venv agent_env` |
| Activate CMD | `agent_env\Scripts\activate.bat` |
| Activate PowerShell | `.\agent_env\Scripts\Activate.ps1` |
| Upgrade pip | `python -m pip install --upgrade pip` |
| List packages | `python -m pip list` |
| Deactivate environment | `deactivate` |

* * *

## Final Checklist

-   [ ] Python installed successfully.
-   [ ] Python added to PATH.
-   [ ] Git installed successfully.
-   [ ] Visual Studio Code installed.
-   [ ] Python extension installed.
-   [ ] Pylance extension installed.
-   [ ] Project folder created.
-   [ ] Virtual environment created.
-   [ ] Virtual environment activated.
-   [ ] pip upgraded.
-   [ ] Required Python packages installed.
-   [ ] Python interpreter selected in VS Code.
-   [ ] Packages verified successfully.

* * *

**Congratulations!**

Your Windows development environment is ready for building Python applications, LangChain projects, LangGraph workflows, CrewAI agents, RAG applications, and FastAPI-based AI services.
