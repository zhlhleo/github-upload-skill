# GitHub Upload Packaging

Skill definition for packaging a local project into a fresh, uploadable GitHub repository copy without mutating the original source folder.

## Overview

This repository contains a reusable skill that guides a packaging workflow for turning an existing local folder into a GitHub-ready repository. The workflow emphasizes creating a clean copy under a separate parent directory, rewriting repository-facing content into English, generating a polished `README.md`, preserving user-owned project files such as `.env`, and completing the path from local copy to GitHub push.

## Features

- Enforces a fresh-copy packaging workflow instead of editing the original source directory
- Requires the two path questions first before broader packaging work begins
- Preserves source content by default, including `.env`
- Rewrites repository-facing content into English when safe to do so
- Adds a GitHub-front-page style `README.md` for the packaged project
- Detects large binaries and prepares Git LFS before the first commit when needed
- Uses `gh` automatically when GitHub CLI is available and authenticated
- Continues through copy, git setup, repository creation, commit, and push unless blocked by a real failure

## Supported Platforms

- macOS, Linux, or Windows environments with filesystem access to the source project
- GitHub CLI-based upload flows where `gh` and `git` are available

## Repository Structure

- `SKILL.md`: the full skill definition and operating rules
- `README.md`: GitHub-facing overview for this skill repository

## Requirements

- Git installed
- GitHub CLI `gh` available for automatic repository creation
- Git LFS available when packaging large binaries
- Access to both the original source folder and the chosen destination parent directory

## Setup

1. Place this repository in your skills directory or copy `SKILL.md` into the location your agent platform expects.
2. Load the skill by name: `github-upload-packaging`.
3. Provide the required parent directory and source path when prompted.

## How To Use

Invoke the skill when you want a local folder repackaged for GitHub without editing the original tree in place.

The skill is designed to:

1. Ask for the destination parent directory.
2. Ask for the full source path.
3. Inspect the source tree.
4. Create a new English-named repository root under the destination parent.
5. Copy the source into that new repository root.
6. Rewrite repository-facing content into English when appropriate.
7. Generate a polished `README.md` for the packaged project.
8. Add `.gitignore` and `.gitattributes` when needed.
9. Detect Git LFS needs before the first commit.
10. Create the GitHub repository and push automatically when `gh` is available.

## How It Works

The skill operates as a packaging workflow, not a code-generation framework. Its main responsibility is to convert an existing local project into a clean GitHub upload package while preserving the source content by default. The repository-facing layers are standardized in English, and the flow continues through repository creation and push unless there is a real blocker such as missing paths, authentication failure, or execution failure.

## Important Notes

- `.env` is protected by default and must not be removed unless the user explicitly requests that exact change.
- The source folder should never be mutated in place during packaging.
- The skill asks whether the user wants to define the GitHub repository name manually before calling `gh repo create`.
- Large binaries should be detected before the first commit so Git LFS rules can be applied in time.

## Full Guide

See `SKILL.md` for the complete workflow, rules, mistakes to avoid, and default deliverables.
