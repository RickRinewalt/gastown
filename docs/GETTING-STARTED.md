# Getting Started with Gas Town

A step-by-step guide to get up and running with Gas Town, the multi-agent orchestration system for Claude Code.

## What is Gas Town?

Gas Town helps you coordinate multiple Claude Code agents working on your projects. Think of it as a workspace manager where:

- **The Mayor** coordinates all work (your main interface)
- **Rigs** are your projects (git repositories)
- **Polecats** are worker agents that complete tasks
- **Convoys** track batches of related work
- **Beads** store issues and work state in git

## Step 1: Install Prerequisites

### Required Tools

| Tool | Minimum Version | Check Command |
|------|-----------------|---------------|
| Go | 1.24+ | `go version` |
| Git | 2.20+ | `git --version` |

### Optional Tools (for Full Stack Mode)

| Tool | Minimum Version | Check Command |
|------|-----------------|---------------|
| tmux | 3.0+ | `tmux -V` |
| Claude Code CLI | latest | `claude --version` |

### Installing Prerequisites

**macOS:**
```bash
brew install go git tmux
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt update && sudo apt install -y git tmux

# Install Go from official source
wget https://go.dev/dl/go1.24.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.24.linux-amd64.tar.gz
```

**Add Go to your PATH** (add to `~/.bashrc` or `~/.zshrc`):
```bash
export PATH="$PATH:/usr/local/go/bin:$HOME/go/bin"
```

Reload your shell:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

## Step 2: Install Gas Town and Beads

```bash
# Install the Gas Town CLI
go install github.com/steveyegge/gastown/cmd/gt@latest

# Install Beads (git-backed issue tracking)
go install github.com/steveyegge/beads/cmd/bd@latest
```

Verify the installation:
```bash
gt version
bd version
```

If commands are not found, ensure `$HOME/go/bin` is in your PATH.

## Step 3: Create Your Workspace

Create a Gas Town workspace (called a "Town"):

```bash
gt install ~/gt --git
```

This creates the following structure:
```
~/gt/
├── CLAUDE.md          # Mayor role context
├── mayor/             # Mayor configuration
├── .beads/            # Town-level issue tracking
└── (rigs will go here)
```

## Step 4: Add Your First Project

Navigate to your workspace and add a project (called a "Rig"):

```bash
cd ~/gt
gt rig add myproject https://github.com/you/your-repo.git
```

Replace `https://github.com/you/your-repo.git` with your actual repository URL.

This sets up:
```
~/gt/myproject/
├── .beads/            # Project issue tracking
├── .repo.git/         # Bare repository (shared)
├── mayor/rig/         # Mayor's clone
├── refinery/rig/      # Merge queue processor
├── witness/           # Worker monitor
└── polecats/          # Worker clones (created on demand)
```

## Step 5: Create Your Crew Workspace

Create a personal workspace for hands-on work:

```bash
gt crew add yourname --rig myproject
```

This creates `~/gt/myproject/crew/yourname/` where you can work directly on the code.

## Step 6: Verify Your Setup

Run the health check:

```bash
gt doctor
```

If issues are found, auto-repair with:
```bash
gt doctor --fix
```

Check workspace status:
```bash
gt status
```

## Step 7: Start the Mayor

The Mayor is your primary interface for coordinating work:

```bash
gt mayor attach
```

This starts a Claude Code session configured as the Mayor. From here, you can:
- Create convoys (batches of work)
- Assign tasks to agents
- Monitor progress

To detach: `gt mayor detach`

## Your First Workflow

### Option A: Tell the Mayor What to Do (Recommended)

1. **Attach to Mayor:**
   ```bash
   gt mayor attach
   ```

2. **Describe what you want to build.** The Mayor will:
   - Break down the work into issues
   - Create a convoy to track progress
   - Spawn agents (polecats) to do the work
   - Report back when complete

### Option B: Manual Convoy Workflow

1. **Create a convoy:**
   ```bash
   gt convoy create "Fix authentication bugs" bug-101 bug-102
   ```

2. **Assign work to agents:**
   ```bash
   gt sling bug-101 myproject
   gt sling bug-102 myproject
   ```

3. **Monitor progress:**
   ```bash
   gt convoy list
   gt convoy status
   ```

4. **View convoy details:**
   ```bash
   gt convoy show
   ```

## Key Commands Reference

### Workspace Management
| Command | Description |
|---------|-------------|
| `gt install <path>` | Initialize a new workspace |
| `gt rig add <name> <url>` | Add a project |
| `gt rig list` | List all projects |
| `gt crew add <name> --rig <rig>` | Create a crew workspace |
| `gt doctor` | Run health checks |
| `gt status` | Show workspace status |

### Agent Operations
| Command | Description |
|---------|-------------|
| `gt mayor attach` | Start Mayor session |
| `gt mayor detach` | Stop Mayor session |
| `gt prime` | Alias for `gt mayor attach` |
| `gt agents` | List active agents |
| `gt sling <issue> <rig>` | Assign issue to an agent |

### Work Tracking
| Command | Description |
|---------|-------------|
| `gt convoy create <name> [issues...]` | Create a convoy |
| `gt convoy list` | List all convoys |
| `gt convoy show [id]` | Show convoy details |
| `gt convoy add-issue <issue>` | Add issue to convoy |

### Beads (Issue Tracking)
| Command | Description |
|---------|-------------|
| `bd create "title"` | Create a new issue |
| `bd list` | List issues |
| `bd show <id>` | Show issue details |
| `bd close <id>` | Close an issue |

## Operational Modes

### Minimal Mode (No Daemon)

Run agents manually. Good for testing and simple workflows.

```bash
# Create and assign work
gt convoy create "Fix bugs" issue-123
gt sling issue-123 myproject

# Run Claude manually in the polecat directory
cd ~/gt/myproject/polecats/<worker>
claude --resume
```

### Full Stack Mode (With Daemon)

Agents run in tmux sessions automatically. Best for production.

```bash
# Start the daemon
gt daemon start

# Create convoy - agents spawn automatically
gt convoy create "Feature X" issue-123 issue-456 --notify
gt sling issue-123 myproject
gt sling issue-456 myproject

# Monitor
gt convoy list
```

## Tips for Success

1. **Start with the Mayor** - It's designed to be your primary interface
2. **Use convoys for coordination** - They provide visibility across agents
3. **Run `gt doctor` regularly** - Catches problems early
4. **Let agents self-manage** - They cycle sessions autonomously
5. **Use hooks for persistence** - Work survives crashes and restarts

## Troubleshooting

### `gt: command not found`

Add Go bin to your PATH:
```bash
export PATH="$PATH:$HOME/go/bin"
```

### `gt doctor` shows errors

Auto-repair common issues:
```bash
gt doctor --fix --verbose
```

### Daemon won't start

Ensure tmux is installed:
```bash
tmux -V
tmux new-session -d -s test && tmux kill-session -t test
```

### Mayor not responding

Restart the Mayor session:
```bash
gt mayor detach
gt mayor attach
```

## Next Steps

After completing setup:

1. **Read the architecture docs:** `docs/architecture.md`
2. **Learn about molecules:** `docs/molecules.md` (workflow management)
3. **Understand convoys:** `docs/convoy.md` (work tracking)
4. **Explore the CLI reference:** `docs/reference.md`

## Quick Start Summary

```bash
# Install
go install github.com/steveyegge/gastown/cmd/gt@latest
go install github.com/steveyegge/beads/cmd/bd@latest

# Setup
gt install ~/gt --git
cd ~/gt
gt rig add myproject https://github.com/you/repo.git
gt crew add yourname --rig myproject

# Verify
gt doctor

# Start working
gt mayor attach
```

You're ready to go! Tell the Mayor what you want to build.
