# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ClaudeMap is a collection of self-contained, standalone HTML files — educational and productivity web tools with no build step, no dependencies, and no external frameworks. Each file is a complete, deployable web application.

## Running / Development

Open any HTML file directly in a browser — no server, build tool, or package manager required. There are no commands to run.

## Architecture

Each tool is a single HTML file containing embedded CSS and JavaScript. The pattern used across files:

- **Styles:** Embedded `<style>` block with a dark or themed UI
- **Logic:** Vanilla JavaScript in a `<script>` block at the bottom
- **Rendering:** DOM manipulation and SVG generation (no canvas, no external rendering libraries)
- **State:** In-memory JS variables (no localStorage, no backend)

### Current tools

- **network-design.html** — 800G fat-tree network topology calculator. Computes spine/leaf switch counts and port assignments for non-blocking 1:1 oversubscription designs. Renders an SVG topology diagram. Key functions: `calcSpineCount()`, `calculate()`, `drawSpineLeaf()`, `draw2Switch()`.
- **italian-numbers.html** — Italian numbers quiz game (1–100). Generates 10 random questions, gives immediate feedback, shows final score with answer review.

## Conventions

- Keep each tool self-contained in a single HTML file with no external dependencies.
- Use SVG (not canvas) for diagrams.
- Dark UI theme for technical tools; thematic styling (e.g., Italian flag) for learning tools.
