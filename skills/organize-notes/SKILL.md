---
name: organize-notes
description: Use when classifying, renaming, restructuring, indexing, or cleaning up personal Markdown notes in this ai-notes repository; especially when deciding directories, filenames, headings, cross-links, or whether a note belongs under Linux, networking, kernel, tools, scripts, configs, or skills.
---

# Organize Notes

## Overview

Use this skill to keep the notes repository easy to browse and maintain. The goal is stable topic-based organization, predictable filenames, and Chinese notes that remain useful after months of not reading them.

## Directory Rules

- Use topic directories over date directories.
- Prefer existing directories when they already match the topic.
- Use lowercase directory names and hyphen-case filenames.
- Keep one focused topic per Markdown file unless the note is explicitly a comparison or checklist.

Default directory examples:

| Topic | Directory |
| --- | --- |
| Linux networking commands, TCP/IP, socket troubleshooting | `linux/networking/` |
| Linux kernel concepts, drivers, scheduler, memory, IRQ | `linux/kernel/` |
| Shell, Git, editor, build, tracing, profiling tools | `tools/` |
| Reusable scripts and command snippets | `scripts/` |
| Codex skills and agent workflows | `skills/` |
| Personal environment configs | `configs/` |

## Organization Workflow

1. Inspect existing paths before choosing a new path.
2. Choose the narrowest stable category that will still make sense later.
3. Rename files to describe the topic, not the action that created the note.
4. Preserve user-authored content; reorganize headings and formatting only when it improves scanability.
5. If a note spans multiple topics, keep it in the primary topic directory and add links or references from related index files if those exist.

## Markdown Cleanup Rules

- Keep the first heading as the note title.
- Normalize heading levels so sections descend by one level at a time.
- Prefer tables for repeated command options, state values, and field meanings.
- Preserve English terms, commands, code, paths, config keys, and log text.
- Use Chinese for explanatory prose.

## Naming Examples

- `linux/networking/netstat-ss.md`
- `linux/networking/tcp-time-wait.md`
- `linux/kernel/interrupt-context.md`
- `tools/git-worktree.md`
- `scripts/openssl-cipher-check.md`
- `configs/bashrc-notes.md`
