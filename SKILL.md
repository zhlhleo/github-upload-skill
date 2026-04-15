---
name: github-upload-packaging
description: Use when preparing local project content for GitHub sharing by recreating a clean repository copy under a chosen parent directory, converting exposed repository content to English, generating an upload-ready README, and helping with git, Git LFS, and push steps.
---

# GitHub Upload Packaging

## Overview

Create a fresh, uploadable repository copy instead of mutating the original source folder. The first priority is asking only the two required path questions, then rebuilding the repository copy in English and preparing it for GitHub upload.

**Core principle:** repository packaging starts from a clean copy under a chosen parent directory, not from editing the user's original folder in place.

**Completion rule:** unless blocked by missing required information or a real execution failure, continue through repository copy creation, English rewrite, README generation, git setup, repository creation, commit, and push without stopping to ask whether to continue.

## When to Use

Use when:

- the user wants a local folder repackaged for GitHub
- the uploadable repository should be recreated under a separate parent directory
- the generated repository content should be English-only
- the repository needs a polished `README.md`
- the workflow should end with git setup and upload help

Do not use when:

- the user only wants to edit an existing GitHub repository
- the user only wants a README refresh without rebuilding a package directory
- the user wants to preserve the original source tree exactly as-is

## Required Question Order

Ask these first, and do not ask broader planning questions before them:

1. `What parent directory should contain the generated repository root?`
2. `What is the full path of the source content to package?`

If the user is writing the skill requirements rather than actively using the skill, treat these as required behavior rules inside the skill, not as questions to keep asking right now.

## Output Rules

The generated repository copy must use English for all repository-facing content that can be safely rewritten:

- repository root folder name
- top-level helper script names
- README and guide files
- user-facing script messages
- top-level docs and packaging notes

Do not blindly translate the internals of third-party binaries, archives, or upstream payload code unless the user explicitly asks for that deeper rewrite.

Preserve the source content by default.

**Hard rule:** never remove `.env` by default.

Treat `.env` as user-owned project content, not as disposable runtime residue. Do not exclude it, rename it away, or replace it with `.env.example` unless the user explicitly asks for that exact change.

Do not remove cookies, tokens, local config files, or other private-looking files unless the user explicitly asks for exclusions.

When describing cleanup work, never say or imply that `.env` will be removed as part of "clean packaging", "runtime cleanup", "sanitization", or "removing local traces" unless the user explicitly requested that behavior.

The `.env` preservation rule overrides cleanup rules, packaging rules, sanitization rules, and release-validation checks.

## Core Workflow

1. Ask for the repository parent directory.
2. Ask for the source content path.
3. Inspect the source folder structure before copying.
4. Create a new English-named repository root under the chosen parent.
5. Copy the source content into the new repository root.
6. Preserve `.env` unless the user explicitly asked to exclude or rewrite it.
7. Rename exposed top-level files and scripts to English.
8. Rewrite top-level usage docs and user-facing script output to English.
9. Generate a GitHub-ready `README.md` based on what the packaged program does.
10. Ask whether the user wants to define the GitHub repository name manually.
11. If yes, ask for the repository name. If no, generate one automatically.
12. Add `.gitignore` and `.gitattributes` when needed.
13. Detect large binaries and configure Git LFS before first commit.
14. Check whether `gh` is available and authenticated.
15. If `gh` is available, create the GitHub repository automatically.
16. If `gh` is not available, fall back to a manual repository creation flow.
17. Initialize git and push.

Do not stop after packaging, after README generation, after `git init`, or after repository creation just to ask whether to continue. Continue automatically unless a real blocker appears.

## Naming Rules

Use an English, lowercase, hyphenated repository directory name.

Good examples:

- `subtitle-extractor-local-win`
- `subtitle-extractor-local-mac`
- `openclaw-usb-clean-dual-platform`

Avoid:

- spaces
- non-English characters
- parentheses
- vague names like `project-copy`

If the name is not obvious from the source folder, derive a concise English name from the program purpose.

Before creating the GitHub repository, ask:

`Do you want to define the GitHub repository name yourself?`

Options:

1. `No, generate it automatically`
2. `Yes, I want to enter it myself`

If the user chooses manual naming, then ask for the exact repository name.

## README Requirements

The generated `README.md` should be written as a polished repository homepage, not as a short internal note.

It should usually include:

- project title
- short overview
- feature summary
- supported platforms
- included files or structure
- setup or first-run steps
- how to run it
- how it works
- requirements
- platform notes
- important notes or limitations
- link to a fuller guide if one exists

Default to a professional GitHub-front-page style.

## Git and LFS Rules

Before the first commit:

1. initialize git in the generated repository root
2. detect large binaries and package assets
3. configure Git LFS proactively for common binary extensions when needed
4. commit only after `.gitattributes` is in place

Before repository creation or push:

1. prefer `gh repo create` when `gh` is installed and authenticated
2. only fall back to manual GitHub web creation if `gh` is unavailable or auth fails

Typical LFS candidates:

- `*.exe`
- `*.zip`
- `*.tar.gz`
- large runtime binaries
- packaged app payload archives

## Quick Reference

| Step | Action |
|---|---|
| 1 | Ask parent directory path |
| 2 | Ask source content path |
| 3 | Create clean English repo root |
| 4 | Copy and rename exposed content |
| 5 | Rewrite docs and script messages to English |
| 6 | Generate a professional `README.md` |
| 7 | Ask whether to define the GitHub repo name manually |
| 8 | Add `.gitignore` and LFS rules |
| 9 | Create the GitHub repo with `gh` when possible |
| 10 | Initialize git and push |

## Common Mistakes

### Asking too many setup questions

Wrong: asking about repo naming, README style, upload strategy, and translation scope before the two required path questions.

Fix: ask the two path questions first. Infer the rest where possible.

### Editing the source directory in place

Wrong: renaming and translating files inside the user's original content folder.

Fix: always create a separate repository copy under the chosen parent directory.

### Leaving mixed-language repository content

Wrong: English `README.md` but Chinese helper script names and top-level notes.

Fix: rename top-level exposed files and rewrite user-facing text to English.

### Removing files the user wanted to keep

Wrong: automatically excluding `.env` or other local files just because they look private.

Fix: preserve the source content by default. Only exclude files when the user explicitly requests exclusions.

### Treating `.env` as disposable runtime output

Wrong: saying things like "clean packaging" or "remove runtime traces" and then deleting `.env` as part of that cleanup.

Fix: `.env` is protected by default. Cleanup logic may remove caches, temporary files, and machine-generated residue, but must not touch `.env` unless the user explicitly says to exclude it.

### Stopping too early

Wrong: stopping after packaging, after README generation, after `git init`, or after repository creation and asking the user whether to continue.

Fix: continue automatically until the repository is pushed, unless required information is missing, authentication fails, `gh` is unavailable, or another real execution blocker appears.

### Making the user create the GitHub repository manually when `gh` is available

Wrong: stopping at git setup even though GitHub CLI is installed and authenticated.

Fix: check `gh` first and create the repository automatically whenever possible.

### Writing a weak README

Wrong: generating only a short title and a few lines of setup.

Fix: generate a project-homepage README with overview, features, structure, run steps, requirements, and important notes.

### Missing Git LFS setup

Wrong: commit a large binary first, then discover GitHub rejects the push.

Fix: track large file patterns before the first commit.

## Red Flags

- asking architectural questions before the two required path questions
- modifying the original source folder instead of creating a fresh repository copy
- removing `.env` or similar files without the user's explicit request
- treating `.env` as cache, runtime residue, or cleanup output
- leaving top-level repository-facing filenames in mixed languages
- generating a weak README that does not explain what the package is
- skipping the repository-name choice before `gh repo create`
- failing to use `gh` even when it is available and authenticated
- stopping after creating the repository copy
- asking "do you want me to continue" when the next step is already implied by the workflow
- offering optional next steps instead of executing the remaining packaging workflow
- pushing binaries without checking whether Git LFS is needed

## Default Deliverables

Unless the user says otherwise, the packaged repository should end with:

- English repository root name
- English `README.md`
- English user guide if needed
- English top-level helper script names
- preserved source files unless the user explicitly requested exclusions
- preserved `.env` by default unless the user explicitly requested its removal or replacement
- `.gitignore`
- `.gitattributes` if LFS is required
- GitHub repository created automatically when `gh` is available
- commit created and branch pushed unless a real blocker prevented upload
- initialized git repository ready to push
