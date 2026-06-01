# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About this directory

This is a general-purpose task workspace, not a software project. There is no build system, test suite, or source tree. Work here consists of one-off scripts, file processing tasks, and data conversions (e.g., CSV → HTML, Quarto slide editing).

## Working style

- Prefer Python for ad-hoc file processing; write scripts inline via `python3 << 'EOF'` rather than creating persistent script files unless the user asks to save them.
- Output files go to wherever the source files live (e.g., `/home/imaru/Downloads/`) unless the user specifies otherwise.
- Japanese is the primary language for communication with the user.

## Recurring work

See memory files at `~/.claude/projects/-home-imaru-prj-task/memory/` for full context. Current ongoing tasks:
- **人体授業**: Quarto slide at `~/prj/jintai/slide.qmd`; weekly news links are added before class. News source priority: 朝日 > 日経. Avoid certain outlets per `feedback_news_search_rules.md`.
- **ImaruokaRep Q&A**: `~/Downloads/2026ImaruokaRep.csv` → HTML conversion. Re-run after the user fills in missing answers.

Ad-hoc system configuration tasks (shell config, IME, terminal emulator) also occur; treat these like any other task.
