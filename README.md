# RepoPilot AI

### AI-Powered GitHub Repository Automation Agent

**From Local Projects to GitHub, Automatically.**

RepoPilot AI is an intelligent multi-agent system designed to automate GitHub repository creation and deployment. Simply provide a local project folder path, and the system analyzes the project, understands its contents using Ollama-powered indexing, prepares essential repository files, performs security checks, and deploys the project to GitHub.

Built using **Python, LangGraph, Ollama, and GitHub CLI**, RepoPilot AI combines local AI intelligence with automated Git operations.

---

## Key Features

- **Automated Project Analysis:** Analyzes local projects, identifies programming languages, frameworks, dependencies, and project purpose.
- **Ollama-Powered Indexing:** Uses local embedding models to index project files and retrieve relevant information.
- **AI-Generated README:** Generates professional project documentation automatically.
- **Smart .gitignore Generation:** Identifies unnecessary files and prepares appropriate Git exclusions.
- **Security Validation:** Checks for sensitive information, API keys, environment files, and potentially unsafe files.
- **Automated GitHub Deployment:** Creates repositories, initializes Git, commits files, and pushes projects to GitHub.
- **Human-in-the-Loop:** Requests user approval before important deployment operations.
- **Multi-Agent Architecture:** Uses specialized agents coordinated through LangGraph.

## System Architecture

RepoPilot AI follows a multi-agent architecture in which each agent performs a specific responsibility.

| Agent | Responsibility |
|---|---|
| Project Analyzer Agent | Scans and understands the project |
| GitHub Preparation Agent | Generates README.md and .gitignore |
| GitHub Deployment Agent | Creates repositories and pushes code |

**LangGraph Orchestrator:** Manages agent communication, shared state, workflow execution, and conditional routing.

## Workflow

```text
       User Input
           |
           v
    Local Folder Path
           |
           v
   LangGraph Orchestrator
           |
           v
   Project Analyzer Agent
           |
           v
      Ollama Indexing
           |
           v
 GitHub Preparation Agent
           |
           v
    Security Validation
           |
           v
   Human Approval (HITL)
           |
       Approved?
        /     \
      Yes      No
       |        |
       v        v
 Deployment    Stop
    Agent
       |
       v
  GitHub Repository
       |
       v
  Successful Deployment
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| LangGraph | Multi-agent orchestration |
| Ollama | Local LLM inference and embeddings |
| FAISS / ChromaDB | Vector storage |
| LangChain | Document loading and processing |
| Git | Version control |
| GitHub CLI | Repository creation and deployment |
| Streamlit | Optional user interface |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/RepoPilot-AI.git
cd RepoPilot-AI
```

### 2. Create a Virtual Environment

```bash
uv venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
uv pip install -r requirements.txt
```

### 4. Configure Ollama

Install Ollama and download the required models:

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

Ensure the Ollama service is running locally.

### 5. Configure GitHub CLI

Install GitHub CLI and authenticate:

```bash
gh auth login
```

Verify authentication:

```bash
gh auth status
```

### 6. Run the Application

```bash
python main.py
```

## Example Usage

Provide a local project folder:

```text
Enter project folder path:
G:\Projects\My_AI_Project
```

RepoPilot AI will:

1. Analyze the project.
2. Index supported files using Ollama embeddings.
3. Generate repository documentation.
4. Perform security validation.
5. Request deployment approval.
6. Create a GitHub repository.
7. Push approved project files.

## Security and Privacy

- Sensitive files should never be uploaded automatically.
- API keys and credentials must be excluded.
- Repository visibility should be confirmed by the user.
- Existing Git repositories must be checked before modification.
- Deployment requires explicit user approval.
- Local AI processing is performed through Ollama.

## Future Enhancements

- Support for multiple GitHub accounts.
- Automatic repository descriptions and topic generation.
- Intelligent dependency analysis.
- GitHub Actions workflow generation.
- Support for GitLab and Bitbucket.
- Project quality and code structure evaluation.
- Interactive Streamlit dashboard.
- Deployment history and logging.

## Project Goals

The main goal of RepoPilot AI is to simplify repository management by combining Agentic AI, Retrieval-Augmented Generation (RAG), local LLMs, and GitHub automation into one intelligent workflow.

Instead of manually preparing and uploading projects, users can delegate the process to an AI-powered system while maintaining control over security and deployment.

---

**Developed by:** Syed Talha Ali

**Project:** RepoPilot AI

**Category:** Agentic AI | Multi-Agent Systems | RAG | GitHub Automation

**AI Engine:** Ollama

**Orchestration:** LangGraph

---

*Turning local code into organized GitHub repositories with AI.*