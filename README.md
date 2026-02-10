# GitHub Workflow Skill for OpenClaw

A comprehensive skill for OpenClaw AI assistant that automates the complete workflow from local development to GitHub deployment. This skill integrates Codex CLI for code generation and GitHub CLI for repository management.

## Description

This skill provides a complete, automated workflow for managing code projects within the OpenClaw ecosystem. It implements the philosophy "Delegate all coding tasks to Codex CLI whenever possible" and organizes all projects in the `workspace/projects/` directory.

## Features

### 1. Codex CLI Integration
- Automatically delegates coding tasks to OpenAI's Codex CLI
- Handles permission issues with appropriate flags (`--yolo`, `--full-auto`)
- Monitors progress with process management tools

### 2. GitHub CLI Automation
- One-command repository creation and deployment
- Complete permission management (scopes: repo, delete_repo, etc.)
- Seamless integration with existing git configuration

### 3. Project Organization
- Consistent project structure in `workspace/projects/`
- Standardized git workflows
- Comprehensive documentation generation

### 4. Workflow Automation
- From project initialization to GitHub deployment in minutes
- Automated testing of the complete pipeline
- Easy cleanup and repository management

## Installation

### For OpenClaw Users
1. Clone this repository into your OpenClaw skills directory:
   ```bash
   cd "C:\Users\<username>\.openclaw\workspace\skills"
   git clone https://github.com/ZanderH-code/github-workflow-skill.git github-workflow
   ```

2. The skill will be automatically detected by OpenClaw

### Prerequisites
- OpenClaw AI assistant
- Codex CLI installed and configured
- GitHub CLI installed (`winget install --id GitHub.cli`)
- Git configured with user credentials

## Usage

### Basic Workflow
```bash
# 1. Create project directory
mkdir -Force "workspace/projects/project-name"
cd "workspace/projects/project-name"
git init

# 2. Delegate to Codex CLI
codex --yolo exec "Your detailed task description here."

# 3. Commit changes
git add .
git commit -m "feat: Implement feature"

# 4. Push to GitHub
gh repo create project-name --public --source=. --remote=origin --push
```

### Complete Example: Tic Tac Toe Project
See the `examples/tictactoe-summary.md` file for a complete walkthrough of creating a tic-tac-toe game from scratch to GitHub deployment and cleanup.

## Skill Structure

```
github-workflow/
├── SKILL.md              # Main skill documentation
├── README.md            # Project overview (this file)
└── examples/
    └── tictactoe-summary.md  # Complete workflow example
```

## Key Concepts

### 1. Task Delegation Strategy
- **Delegate to Codex**: Programming, refactoring, bug fixes, documentation
- **Handle directly**: File operations, command execution, simple queries

### 2. Permission Management
- GitHub CLI uses scopes for authorization
- Initial login grants basic `repo` scope
- Additional scopes (like `delete_repo`) can be added as needed
- Once authorized, tokens persist for future operations

### 3. Codex CLI Flags
- `--yolo`: Full file system access (no sandbox)
- `--full-auto`: Sandboxed but auto-approves in workspace
- No flags: Read-only sandbox (may fail on file writes)

## Testing

The skill has been fully tested with the following workflow:
1. Project creation and git initialization
2. Codex CLI task delegation and code generation
3. Local git commits with descriptive messages
4. GitHub repository creation and code pushing
5. Permission scope management
6. Repository cleanup and deletion

## Development

This skill was developed through an actual workflow test on 2026-02-10, creating a tic-tac-toe game project. The development process itself followed the workflow documented in the skill.

## License

MIT License

## Author

ZanderH-code

## Acknowledgments

- OpenClaw AI assistant for providing the platform
- OpenAI Codex CLI for code generation capabilities
- GitHub CLI for streamlined repository management