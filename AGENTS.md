# Project Guidance

This repository is a public, shareable Codex custom pet package.

## Scope

- Keep the root directory usable as a Codex pet package.
- Required package files are `pet.json` and `spritesheet.webp`.
- Do not add local Codex state files, generated image logs, temporary run folders, archived sessions, or machine-specific paths.
- Documentation should use generic paths such as `~/.codex/pets/hal`.

## Privacy

Before publishing, scan for:

- user home paths
- account names
- API keys or tokens
- local app state files
- generation logs or session transcripts

Only commit files intended for public use.

