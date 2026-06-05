# Mooncake Skills

Reusable Codex/agent skills for Mooncake review and configuration work.

## Skills

- `mooncake-review`: Review, build, test, and debug Mooncake Transfer Engine, EP, and PG changes.
- `mooncake-tent-config`: Create, review, and troubleshoot Mooncake TENT transfer-engine JSON configuration.

## Install

Copy the desired skill directories into the agent skill directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/mooncake-review ~/.codex/skills/
cp -R skills/mooncake-tent-config ~/.codex/skills/
```

For Claude Code, copy them under `~/.claude/skills` instead.
