# Copilot instructions for this repository

Purpose: help AI coding agents become productive quickly in this repository by documenting what is actually present and giving concrete steps to take next.

## Quick summary ✅
- Repository currently contains only `README.md` at root. No source files, tests, or CI configs were found during scan.
- Workspace shows a VS Code build task named `build` which runs `msbuild` (check `.vscode/tasks.json` or the workspace tasks view for details).

## First actions for any agent (do these immediately) 🔎
1. Run a repository scan for common language and build files: look for `*.sln`, `*.csproj`, `package.json`, `pyproject.toml`, `setup.py`, `go.mod`, `Cargo.toml`, `Makefile`, `Dockerfile`.
2. If no language files are found, **prompt the repo owner** with a concise set of questions:
   - "What language(s) and frameworks does this project use?"
   - "Are there existing build/test commands or CI pipelines I should follow?"
   - "Do you want me to scaffold a starter project (e.g., dotnet, node, python)?"
3. Check for VS Code tasks and recommended commands (we discovered a `build` task that runs `msbuild`). If found, note it and use it as the default build command only after confirming the project type.

## What to document in PRs or commits (be specific) ✏️
- If adding code, include the language-specific project file (`.csproj`, `package.json`, etc.) and a minimal `README` section explaining how to build, test, and run locally.
- If adding a build task or CI workflow, include exact commands and any environment variables needed.

## Conventions & patterns (discoverable from repo)
- No project-specific conventions were found. Do not assume folder layout or test frameworks; always confirm before choosing defaults.

## Integration points & external dependencies
- None discovered. If you add integrations (databases, cloud services), include connection setup, local dev emulators, and test mocks in the repo.

## Example prompts agents can use when asking the maintainer
- "I can't find source files. Do you want me to create a starter project for [language]? If yes, which one: dotnet/node/python/go/rust?"
- "There is a VS Code `build` task configured to run `msbuild`. Is this project intended to be a .NET project?"

## When to open an issue vs. just proceed
- Open an issue when the owner needs to decide architecture or core technology (language, framework, CI).
- Proceed with small scaffolding (e.g., add a minimal `src/` with a language-specific starter and CI template) only after getting explicit permission via issue/PR comment.

---

If any of the above assumptions are incorrect or if you want a particular starter scaffold (dotnet, node, python, etc.), tell me which language and I will propose a minimal structure and workflow files.

Please review this file and tell me which parts need clarification or expansion. I can iterate quickly. ✨