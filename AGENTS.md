# AGENTS.md

## Repository status

This repository is brand new (no commits or source files yet as of 2026-11-26). There is no build tooling, package manager, framework, or CI configured. Do not assume any developer commands exist — verify what is actually present before running or documenting any.

## Deployment target

The site will be deployed to **GitHub Pages**. When a stack is chosen:

- Static-site generators must set the correct base path for the repo (`/portfolio-website/`) unless a custom domain is configured.
- Prefer a GitHub Actions workflow (or a `gh-pages` branch) for publishing; keep the deploy output directory consistent between local builds and CI.

## Maintaining this file

Once the stack is scaffolded (framework, package manager, lint/test tooling), replace the stub sections above with the real commands (install, dev server, build, single-test invocation) and structural notes, and delete this reminder.
