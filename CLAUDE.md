# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repo hosts a static website for 엔젤요양원 (Angel Nursing Home) at the root — `index.html`, `style.css`, `script.js`. No build system, package manager, or dependencies; it's plain HTML/CSS/JS meant to be deployed as-is.

It also contains a few unrelated scratch files left over from earlier experimentation: `main.py`, `a.py`, `asdf.c`. These are not part of the website.

## Running / previewing

- Open `index.html` directly in a browser, or serve the folder with any static file server.
- No build or install step is required.

## Deployment

Intended deployment target is **Cloudflare Pages**, connected to this repo's **GitHub** remote. Cloudflare Pages auto-deploys on push once connected — no build command is needed since the site is static (root directory = output directory).

## Custom agent

`.claude/agents/홈피.md` defines a subagent scoped to building/editing this website (HTML/CSS/JS only, no frameworks or backend unless asked).

## Conventions used on this site

- Fonts: Noto Serif KR (headings) + Noto Sans KR (body) via Google Fonts.
- Color palette: warm ivory/cream background with deep sage green and gold accents (`:root` variables in `style.css`).
- Content (address, phone, email) is currently placeholder data and should be replaced with real values before going live.
