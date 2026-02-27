# Doorito + OpenCode Guide

This guide explains how to use Doorito with OpenCode AI Assistant.

## What is OpenCode?

OpenCode (opencode.ai) is an AI-powered development assistant that helps you write, debug, and maintain code. It can execute commands, read/write files, and work with you interactively on your project.

## Quick Start

### 1. Install OpenCode

Follow the installation instructions at https://opencode.ai

### 2. Clone and Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd doorito

# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
uv pip install -r requirements-dev.txt

# Copy environment file
cp .env.example .env
# Edit .env with your database credentials

# Run migrations
make migrate

# Create superuser
make superuser
```

### 3. Start OpenCode

```bash
# Start the development server first (in another terminal)
make server

# Start OpenCode in the project directory
opencode
```

## Working with OpenCode

### Basic Commands

Once OpenCode is running, you can:

- **Ask questions**: "What does this code do?"
- **Get explanations**: "Explain how the upload service works"
- **Implement features**: "Add chunked upload support"
- **Fix bugs**: "Debug the session creation issue"
- **Run tests**: "Run the uploads tests"

### Example Interactions

```
You: Explain the project structure
OpenCode: [Analyzes codebase and explains the Django apps]

You: Create a new PEP for adding rate limiting
OpenCode: [Runs make opencode-pep-draft and creates the PEP files]

You: Implement PEP 0008
OpenCode: [Reads the plan and executes implementation steps]
```

## PEP Workflow with OpenCode

Doorito uses Project Enhancement Proposals (PEPs) for structured development. OpenCode can help with the entire lifecycle:

### 1. Draft a New PEP
```bash
make opencode-pep-draft DESC="Add rate limiting to API"
```
OpenCode will create the PEP directory, fill in summary.md, and add it to INDEX.md.

### 2. Research the Codebase
```bash
make opencode-pep-research PEP=0009
```
OpenCode explores the codebase and creates research.md with findings.

### 3. Plan the Implementation
```bash
make opencode-pep-plan PEP=0009
```
OpenCode refines the plan with detailed implementation steps.

### 4. Implement the PEP
```bash
make opencode-pep-implement PEP=0009
```
OpenCode executes the plan step by step, checking off completed items.

### 5. Finalize the PEP
```bash
make opencode-pep-finalize PEP=0009
```
OpenCode updates documentation, adds to LATEST.md, and cleans up.

## Key Files for OpenCode

| File | Purpose |
|------|---------|
| `AGENTS.md` | Main guidance for OpenCode (replaces CLAUDE.md) |
| `aikb/` | AI knowledge base with architecture, models, services |
| `PEPs/ABOUT.md` | PEP process documentation |
| `PEPs/INDEX.md` | Active PEPs list |
| `Makefile` | Development commands |

## OpenCode Context

When working with OpenCode, it will automatically:

1. **Read AGENTS.md** - Main configuration for OpenCode
2. **Reference aikb/** - Architecture, models, services, conventions
3. **Follow PEPs** - Use the enhancement proposal workflow
4. **Run commands** - Execute Django management, tests, linters

## Tips for Effective Collaboration

### Be Specific
```
Good: "Add a status field to UploadFile model"
Bad:  "Improve the uploads"
```

### Provide Context
```
Good: "Following PEP 0011, implement session creation"
Bad:  "Do the upload thing"
```

### Use PEPs for Complex Work
For features requiring multiple steps, create a PEP first:
```bash
make opencode-pep-draft DESC="Add file chunking support"
```

## Troubleshooting

### OpenCode doesn't see recent changes?
Run `git status` to verify the file state, then ask OpenCode to re-read.

### Need to cancel an operation?
Press `Ctrl+C` to interrupt OpenCode.

### Want to review changes before committing?
Ask OpenCode to show `git diff` before committing.

## Development Workflow

1. **Start OpenCode** in your project directory
2. **Describe what you want** to build or fix
3. **OpenCode will** read relevant files, plan, implement, and verify
4. **Review the changes** using git commands
5. **Commit** when satisfied with the results

## Getting Help

- OpenCode docs: https://opencode.ai/docs
- Doorito PEPs: See `PEPs/ABOUT.md`
- Project context: See `AGENTS.md` and `aikb/` directory
