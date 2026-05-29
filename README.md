# django-pet

## Purpose

Eliminates repetitive scaffolding when building Django JSON REST APIs — CRUD views, serializers, URL wiring, and matching test suites are generated in seconds following strict project conventions. Also enforces code quality gates (linting, formatting, test pass) on every commit so broken code never lands.

## Install

```bash
claude plugins add /path/to/django-pet-plugin
```

Or from the repository:

```bash
claude plugins add https://github.com/<owner>/django-pet-plugin
```

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/test` | Run the full test suite and diagnose failures | `/test` |

## Skills

| Skill | Triggers | Description |
|-------|----------|-------------|
| `commit` | `/commit` (explicit only) | Lint, format, stage, and commit with a structured message |
| `crud-endpoints` | "add endpoints", "add CRUD", "create API for model", "wire up model" | Scaffold List, Create, Retrieve, Update, Delete views for a Django model |
| `generate-tests` | "write tests", "add tests", "generate tests", "test a view" | Generate per-view test files following project conventions |

## Hooks

| Event | Matcher | Behavior |
|-------|---------|----------|
| `UserPromptSubmit` | all prompts | Logs each prompt with timestamp to `LOGS.md` |
| `PreToolUse` | all tools | Logs each tool invocation with timestamp to `LOGS.md` |
| `PreToolUse` | `Bash(git commit *)` | Runs `manage.py test` and blocks the commit if any test fails |
