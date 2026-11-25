# Setup

1. git clone https://github.com/artofhuman/dotagents ~/.config/agents

# Shared instructions

Edit `AGENTS.md` in this repository to update both agents.

- Pi: `ln -s ~/.config/agents/AGENTS.md ~/.pi/agent/AGENTS.md`
- Claude Code: `ln -s ~/.config/agents/AGENTS.md ~/.claude/CLAUDE.md`
- `cc-work`: `ln -s ~/.config/agents/AGENTS.md ~/.claude-work/CLAUDE.md`

If a destination file already exists, move its instructions into `AGENTS.md` before replacing it with the link.

# Pi agent

1. ln -s ~/.config/agents/pi/settings.json ~/.pi/agent/settings.json
2. ln -s ~/.config/agents/pi/agents ~/.pi/agent/agents

Sub-agents: `pi/extensions/subagent` (copied from the pi examples) adds the `subagent` tool. Agent definitions live in `pi/agents/*.md`; without `model:` a sub-agent inherits the parent's model and thinking level.

# Claude

1. ln -s ~/.config/agents/claude/settings.json ~/.claude/settings.json
2. ln -s ~/.config/agents/claude/settings.json ~/.claude-work/settings.json

# Skills

All skills in `skills/` are tracked in git, including third-party skills synced from the GitHub URLs in `skills.txt`.

Run `./sync-skills.sh` to refresh third-party skills and link all skills into `~/.claude/skills` and `~/.claude-work/skills`. Review and commit any changes under `skills/` after syncing.
Pi loads `skills/` directly via the `skills` path in `pi/settings.json`.
