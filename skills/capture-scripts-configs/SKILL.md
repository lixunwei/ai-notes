---
name: capture-scripts-configs
description: Use when turning reusable shell commands, scripts, config snippets, one-off debugging commands, environment setup steps, or operational recipes into personal Chinese notes; especially when the source includes Bash, Git, OpenSSL, curl, Linux tools, build commands, YAML, JSON, systemd, or dotfile configuration.
---

# Capture Scripts Configs

## Overview

Use this skill to convert useful commands, scripts, and configuration fragments into reusable notes. The output should explain when to use the snippet, what each important option does, and what risks or environment assumptions apply.

## Language Rules

- Explain in Chinese.
- Keep commands, option names, config keys, paths, variables, code identifiers, and output strings in English.
- Do not paraphrase code in a way that changes behavior.
- If a command is dangerous or mutating, say so before the code block.

## Capture Structure

Use this default structure:

1. Title: `# <tool-or-task> 脚本/配置笔记`.
2. Use case: explain the practical scenario.
3. Prerequisites: list required tools, permissions, paths, environment variables, or network access.
4. Snippet: include the command, script, or config in a fenced code block.
5. Explanation: describe important options, variables, and expected output.
6. Variants: include common safe variations only when they are genuinely useful.
7. Caveats: include destructive behavior, credential handling, portability, shell compatibility, and cleanup requirements.

## Handling Different Inputs

- For one-line commands, preserve the original command and explain each non-obvious flag.
- For multi-line scripts, identify inputs, outputs, exit behavior, and assumptions.
- For config snippets, state the target file, reload/restart requirement, and rollback path when known.
- For copied terminal history, remove failed exploratory commands unless they teach an important lesson.
- For credentials, tokens, hostnames, or internal paths, redact sensitive values unless the user explicitly says they are safe to keep.

## Safety Defaults

- Prefer read-only inspection commands in examples.
- Mark commands using `rm`, `git reset`, `iptables`, `mount`, `systemctl restart`, production endpoints, or privileged writes as mutating.
- Do not suggest persistent aliases, cron jobs, services, or shell profile edits unless the user asks for persistent setup.
- If exact behavior depends on tool version, add a short version note and a command to check it.
