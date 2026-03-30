# CLAUDE.md

## Project Overview

This is a lightweight chat widget integration project. It embeds a `kai-chat` web component loaded from a CDN (`cdn-dev.test.awtg.ai/kai-chat.js`) into a static HTML page.

## Structure

- `chat.html` — Main entry point. Full-viewport HTML page hosting the `<kai-chat>` custom element.

## Tech Stack

- Vanilla HTML/JavaScript (no build system, no package manager)
- Web Component: `<kai-chat>` loaded asynchronously from CDN

## Recurring Instructions

- Read this file at the start of every session.
- Keep changes minimal and aligned with the project's lightweight, static nature. Do not introduce build tools, frameworks, or package managers unless explicitly asked.
- Preserve the existing async CDN loading pattern for external scripts.
- Test any HTML changes by verifying valid HTML5 structure.
- When committing, use clear and concise commit messages.
