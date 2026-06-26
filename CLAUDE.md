# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitHub Pages static site repository hosted at `https://boverU.github.io/`. The repository is in its initial state — no framework, build system, or content has been added yet.

## Deployment

GitHub Pages automatically deploys the `master` branch. Any HTML/CSS/JS pushed to `master` is served at the live URL with no build step required unless a static site generator is introduced.

## Adding a Framework

If a static site generator is introduced (Jekyll, Hugo, Next.js, etc.), update this file with:
- The dev server command (e.g., `npm run dev`, `hugo server`)
- The build command (e.g., `npm run build`, `hugo`)
- The output directory that GitHub Pages should serve
