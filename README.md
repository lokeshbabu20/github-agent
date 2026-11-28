# GitHub Multi-Agent System

A CodeRabbit/Claude-style GitHub automation built with **LangGraph** and **LangChain**, structured for teaching.

Each agent is in its own file, runnable standalone, so learners understand each one before seeing the multiagent coordinator.

## Setup

```bash
# 1. Install dependencies
uv sync

# 2. Copy sample.env → .env and fill in your credentials
cp sample.env .env
```

| Variable | Description |
|---|---|
| `GITHUB_APP_ID` | Your GitHub App ID |
| `GITHUB_APP_PRIVATE_KEY` | Path to your GitHub App private key |
| `GITHUB_REPOSITORY` | Target repo (e.g. `owner/repo`) |
| `GROQ_API_KEY` | Groq API key |

## Project Structure

```
src/agents/
├── utils.py                 # Shared: LLM, GitHub toolkit, tool filters
├── pr_reviewer.py           # Agent 1: Reviews PRs (like CodeRabbit)
├── issue_triager.py         # Agent 2: Triages issues with code context
├── changelog_generator.py   # Agent 3: Generates structured release notes
├── auto_fixer.py            # Agent 4: Creates branches, fixes code, opens PRs
└── coordinator.py           # Multiagent: wires all 4 agents together
```

## The Agents

### 🔍 PR Reviewer (`pr_reviewer.py`)
Reviews pull requests like CodeRabbit — reads the diff, examines changed files, checks surrounding code for context, and posts a structured review comment.

```bash
python -m src.agents.pr_reviewer
```

### 🏷️ Issue Triager (`issue_triager.py`)
Triages GitHub issues — reads the issue, searches the codebase to find affected files, analyzes root cause, and posts a triage comment with severity and suggested fixes.

```bash
python -m src.agents.issue_triager
```

### 📋 Changelog Generator (`changelog_generator.py`)
Generates structured release notes from merged PRs and releases — categorizes changes into features, bug fixes, breaking changes, and dependency updates.

```bash
python -m src.agents.changelog_generator
```

### 🔧 Auto-Fixer (`auto_fixer.py`)
Fixes code autonomously like Claude's GitHub agent — reads the codebase, creates a branch, writes the fix, and opens a PR with a clear description.

```bash
python -m src.agents.auto_fixer
```

### 🎯 Coordinator (`coordinator.py`)
The multiagent system that wires all 4 agents together. It decides which agent to call based on the user's request, and can chain agents (e.g. triage an issue → auto-fix it).

```bash
python -m src.agents.coordinator
```

## Teaching Flow

### Step 1 — Shared setup (`utils.py`)
Walk through the GitHub toolkit, tool renaming, and how each agent gets only the tools it needs.

### Step 2 — Run each agent standalone
Each file is ~40 lines with a `__main__` block. Run them one at a time so learners see a single agent working.

### Step 3 — Build the multiagent system (`coordinator.py`)
Show how the coordinator:
1. **Imports** the 4 agents learners already know
2. **Wraps** each as a tool using `@tool` + `InjectedToolCallId`
3. **Returns** results via `Command` + `ToolMessage`
4. **Delegates** via its system prompt — it never touches GitHub directly

## Key Concepts

| Concept | Where |
|---|---|
| Single agent with tools | Each `*_agent.py` file |
| Tool filtering (least privilege) | `utils.py` → `get_*_tools()` |
| Agent-as-tool pattern | `coordinator.py` → `@tool` wrappers |
| `Command` + `ToolMessage` | `coordinator.py` → return values |
| Multiagent delegation | `coordinator.py` → system prompt |
| Agent chaining | Coordinator chains triage → auto-fix |
