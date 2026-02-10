---
name: github-workflow
description: Complete GitHub workflow for code projects - from local development to GitHub deployment. Includes Codex CLI integration, GitHub CLI automation, and best practices for project management.
metadata: {}
---

# GitHub Workflow Skill

Complete workflow for managing code projects from local development to GitHub deployment.

## Core Philosophy

**"尽可能将所有任务都转给codex"** - Delegate all coding tasks to Codex CLI whenever possible.
**"所有代码项目都存在workspace的project文件夹下"** - All code projects go in `workspace/projects/`.

## Workflow Steps

### 1. Project Setup
```bash
# Create project directory in workspace/projects/
mkdir -Force "C:\Users\77243\.openclaw\workspace\projects\<project-name>"

# Initialize git repository (Codex requires git repo)
cd "C:\Users\77243\.openclaw\workspace\projects\<project-name>"
git init
```

### 2. Delegate to Codex CLI
```bash
# Use --yolo flag for full file system access (sandbox: danger-full-access)
cd "C:\Users\77243\.openclaw\workspace\projects\<project-name>"
codex --yolo exec "Detailed task description in Chinese or English.

完成后告诉我文件结构和如何使用。"
```

**Critical Flags:**
- `--yolo`: Full file system access (no sandbox, auto-approves)
- `--full-auto`: Sandboxed but auto-approves in workspace
- Without flags: Read-only sandbox (may fail)

**Monitor Progress:**
```bash
# Check running sessions
process action:list

# View output
process action:log sessionId:<id>

# Kill if needed
process action:kill sessionId:<id>
```

### 3. Local Git Management
```bash
# Add all files
git add .

# Commit with detailed message
git commit -m "feat: <description>

- Bullet point 1
- Bullet point 2
- Bullet point 3"

# Check status
git status
git log --oneline
```

### 4. GitHub CLI Automation

**Prerequisites:**
- Install GitHub CLI: `winget install --id GitHub.cli`
- Login once: `gh auth login --web` (follow device flow)

**Create and Push to GitHub:**
```bash
# One command does everything
gh repo create <repo-name> --public --source=. --remote=origin --push
```

**This automatically:**
- Creates repository on GitHub
- Sets as public (use `--private` for private)
- Adds remote named `origin`
- Pushes all code
- Opens repository in browser

### 5. Repository Management
```bash
# View repository
gh repo view <username>/<repo-name>

# Delete repository (requires delete_repo scope)
gh repo delete <username>/<repo-name> --yes

# Update scope if needed
gh auth refresh -h github.com -s delete_repo
```

### 6. Local Cleanup (Optional)
```bash
# Remove local project (if temporary)
Remove-Item -Recurse -Force "C:\Users\77243\.openclaw\workspace\projects\<project-name>"
```

## Permission Management

### GitHub CLI Scopes
- `repo`: Basic repository operations (create, push, pull)
- `delete_repo`: Delete repositories (requires additional authorization)
- `gist`: Gist operations
- `workflow`: GitHub Actions workflows

**First-time setup:**
```bash
# Initial login (basic scopes)
gh auth login --web

# Add delete_repo scope when needed
gh auth refresh -h github.com -s delete_repo
```

**Once authorized, all future operations work without prompts.**

## Codex CLI Best Practices

### 1. Always Use Git Repo
Codex refuses to run outside a git directory. Always:
```bash
# For scratch work, create temp git repo
SCRATCH=$(mktemp -d) && cd $SCRATCH && git init && codex exec "task"
```

### 2. Project Structure
```
workspace/projects/
├── project-1/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── README.md
├── project-2/
│   └── ...
└── project-3/
    └── ...
```

### 3. Task Delegation Rules
**Delegate to Codex:**
- Programming/scripting
- Code refactoring/optimization
- Bug fixes
- Test writing
- Documentation generation
- Data analysis
- System scripts

**Handle Directly:**
- File read/write/edit
- Command execution
- Chat interaction
- Memory searches
- Tool invocations
- Simple queries

### 4. Progress Updates
When spawning coding agents:
- Send 1 short message when starting (what + where)
- Update when milestones complete
- Update when agent asks for input
- Update when hitting errors
- Update when finished (include summary)

## Common Issues & Solutions

### 1. Codex Permission Errors
```bash
# Error: "rejected: blocked by policy"
# Solution: Use --yolo flag
codex --yolo exec "task"
```

### 2. GitHub CLI Not Found
```bash
# Install if missing
winget install --id GitHub.cli

# Use full path if needed
& "C:\Program Files\GitHub CLI\gh.exe" <command>
```

### 3. Missing Delete Permission
```bash
# Error: "Must have admin rights to Repository"
# Solution: Refresh with delete_repo scope
gh auth refresh -h github.com -s delete_repo
```

### 4. PowerShell Syntax Issues
```bash
# Wrong: cd "path" && command
# Right: cd "path"; command

# Wrong: gh --version
# Right: & "C:\Program Files\GitHub CLI\gh.exe" --version
```

## Complete Example: Tic Tac Toe Project

```bash
# 1. Setup
mkdir -Force "C:\Users\77243\.openclaw\workspace\projects\tictactoe"
cd "C:\Users\77243\.openclaw\workspace\projects\tictactoe"
git init

# 2. Delegate to Codex
codex --yolo exec "创建一个井字棋游戏，需要有单独的游戏界面。使用HTML/CSS/JavaScript实现。要求：1. 美观的UI界面 2. 两个玩家轮流对战 3. 游戏状态显示 4. 胜负判定 5. 重新开始功能 6. 响应式设计。完成后告诉我文件结构和如何使用。"

# 3. Add documentation
echo "# Tic Tac Toe Game" > README.md
git add README.md
git commit -m "docs: Add README"

# 4. Push to GitHub
gh repo create tictactoe-game --public --source=. --remote=origin --push

# 5. (Optional) Cleanup
gh repo delete ZanderH-code/tictactoe-game --yes
```

## Context Management

### Auto-compaction
OpenClaw automatically compresses context when near limits:
- Current: 164k/400k context
- Compactions: 2 (auto-triggered)

### Best Practices
- Write important info to `memory/YYYY-MM-DD.md`
- Use sub-sessions for long tasks
- Keep main session clean

## Learning Points

1. **Codex needs git repo** - Won't run without git directory
2. **--yolo for full access** - Required for file creation
3. **GitHub CLI one-time auth** - Scopes persist after authorization
4. **Project organization** - All code in `workspace/projects/`
5. **Task delegation** - Codex for coding, direct handling for simple ops

---

_This skill documents the complete workflow tested on 2026-02-10 with the tictactoe project._
_Created to ensure consistent, automated project management from local development to GitHub deployment._