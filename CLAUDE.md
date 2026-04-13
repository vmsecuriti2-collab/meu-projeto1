# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **dotfiles/environment configuration repository** rooted at `/config` (the user's home directory). It tracks shell configs, VS Code/code-server settings, Claude Code configuration, and installed extensions.

## Key Directories

- `/config/.bashrc`, `/config/.profile` — shell environment configuration
- `/config/.config/code-server/config.yaml` — code-server (VS Code remote) settings
- `/config/data/User/settings.json` — VS Code user settings
- `/config/extensions/` — installed VS Code extensions (including Claude Code)
- `/config/meu-projeto/` — user project directory (separate git repo)

## Important Files to Avoid Committing

The following files exist in the repo but must **never** be committed:

- `.claude/.credentials.json` — OAuth tokens for Claude
- `.claude/history.jsonl` — conversation history
- `.claude/sessions/` — active session data
- `.claude/backups/`, `.claude/cache/` — ephemeral data

A `.gitignore` should be created to enforce this.

## Environment

- Shell: bash
- Node.js managed via `nvm` (`.nvm/` directory)
- Active node version: v24.14.1
- Package manager: npm
- Editor: code-server (VS Code in browser)
