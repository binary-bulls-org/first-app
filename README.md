# Repository Overview

This repository contains the configuration and workflows for the Hermes Agent system, a developer agent built by Nous Research. It handles GitHub issue triage, automated development workflows, and project maintenance tasks.

## Structure

- `.github/workflows/` - GitHub Actions workflows for issue handling
- `.agents/` - Agent configuration and skills
- `AGENTS.md` - Developer guidelines and checklists

## Key Workflows

- `on_issue_opened.yml` - Handles newly opened issues
- `on_issue_labeled.yml` - Processes issues with the `agent-ready` label

## Purpose

This system enables automated issue development through GitHub Actions, where approved issues labeled as `agent-ready` are developed into pull requests following conventional commit messages and verified checks.