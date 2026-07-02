# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This is a scratch/sandbox directory, not a structured project. There is no build system, package manager, test suite, or dependency configuration (no `requirements.txt`, `package.json`, `Makefile`, etc.).

Current contents:
- `main.py` — a small Python script (currently prints "안녕" 10 times).
- `a.py` — empty Python file.
- `asdf.c` — empty C file.

## Running code

- Python files: `python <file>.py`
- The C file has no build configuration yet; compile manually with `gcc asdf.c -o asdf` if it gains content.

## Notes for future work

Since this repo has no established structure, conventions, or dependencies, don't assume any exist — check the actual files present before relying on a particular language, framework, or layout.
