---
name: write-technical-notes
description: Use when writing, rewriting, expanding, or polishing personal Chinese technical learning notes; especially notes that explain Linux, networking, kernel, tooling, commands, APIs, code, troubleshooting, or operational workflows while preserving English technical terms, commands, code, paths, and identifiers.
---

# Write Technical Notes

## Overview

Use this skill to create practical personal technical notes in Chinese. The note should be easy to review later, useful during troubleshooting, and precise enough that commands or code can be reused directly.

## Language Rules

- Write explanations in Chinese.
- Keep professional terms, protocol names, command names, options, API names, code identifiers, file paths, config keys, error strings, and log snippets in English.
- Do not translate command output fields such as `LISTEN`, `ESTABLISHED`, `TIME-WAIT`, `PID`, `Iface`, or `Destination`.
- Prefer concise paragraphs and tables over long prose.

## Note Structure

Use this default structure unless the user asks for another format:

1. Title: `# <topic> 使用笔记` or `# <topic> 学习笔记`.
2. Overview: explain what the topic is and when it is used.
3. Core concepts: summarize the minimum concepts needed to understand the topic.
4. Common commands or code: include copyable fenced code blocks.
5. Field or option tables: explain important output fields, flags, config keys, or parameters.
6. Troubleshooting scenarios: list symptoms, commands to inspect, and likely causes.
7. Notes and caveats: include permissions, version differences, namespace/container issues, performance cost, or safety warnings.

## Writing Workflow

- First identify the target audience from context; default to the author's future self with Linux/system debugging background.
- If source material is provided, preserve factual details and reorganize for clarity instead of inventing missing behavior.
- If the user asks for a new note from a topic only, produce a useful first draft and mark uncertain details as points to verify.
- Keep examples realistic and shell commands minimal.
- Avoid generic introductions that do not help later recall.

## Markdown Style

- Use `##` and `###` headings for scanability.
- Use tables for option lists, state meanings, fields, and command comparisons.
- Use `bash`, `c`, `cpp`, `python`, `yaml`, `json`, or other accurate code fence info strings.
- Put commands in standalone code blocks, then explain the command below.
- Keep filenames lowercase hyphen-case, for example `tcp-time-wait.md`.
