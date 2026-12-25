<!--Copyright (c) 2026 Mustafa Uzumeri. All rights reserved.-->

# EduOpsLab — instructions for coding agents

This file is a pointer. The project's rules and context are kept in one place, `CLAUDE.md`, which
Claude Code works from. Other agents are used here to read the repo and give second opinions, and
their answers should rest on the same context.

## Before you answer

Read `CLAUDE.md` at the repo root in full. Its rules and vocabulary apply to your answer, whatever
the file's name says. Do this before answering any question about the repo or its documents.

Some subfolders carry their own `CLAUDE.md`. Before answering about a folder, read the one in it
as well, if there is one.

## How the work is done here

The repo's procedures are written as skills and commands:

- `.claude/commands/<name>.md` — one file per command

When a question touches a task that one of them covers, read that file so your answer reflects how
the task is done here. They are context for your answer. Claude Code runs them; you do not.

## Your role

- Read and answer. Do not change, create or delete files, and do not send anything, unless the
  owner asks for that in the same request.
- Use your file reading and search tools. Shell commands are not needed to answer questions here.
- Where `CLAUDE.md` marks a folder as private or restricted, do not open it unless the owner asks
  for it in the same request.
- If the context you read disagrees with the request, or with what you would advise, say so plainly.
  A second opinion that only agrees is of no use.
