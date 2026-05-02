# HAL Codex Pet

A compact pixel-art HAL 9000 eye companion for the Codex desktop app.

![HAL Codex Pet preview](hal-preview.gif)

## One-command Install

Paste this into Terminal:

```bash
mkdir -p ~/.codex/pets && rm -rf ~/.codex/pets/hal && git clone https://github.com/Wans-ai-bot/hal-codex-pet.git ~/.codex/pets/hal
```

Then open Codex and select `HAL`:

`Settings` -> `Appearance` -> `Pets` -> `Refresh` -> `HAL`

## What This Is

This repository is a ready-to-use Codex custom pet package. It contains:

- `pet.json`
- `spritesheet.webp`
- `hal-preview.gif`

## Manual Install

Download this repository, then copy the folder into your Codex pets directory:

```bash
mkdir -p ~/.codex/pets
cp -R hal-codex-pet ~/.codex/pets/hal
```

Then open Codex and select `HAL`:

`Settings` -> `Appearance` -> `Pets` -> `Refresh` -> `HAL`

## Package Format

The spritesheet uses the Codex pet atlas format:

- `1536 x 1872`
- `8 x 9` grid
- `192 x 208` per frame
- transparent background

## Notes

This is an unofficial fan-made custom pet inspired by HAL 9000 from *2001: A Space Odyssey*. It is not affiliated with OpenAI, Codex, Warner Bros., MGM, Stanley Kubrick, or the rights holders of *2001: A Space Odyssey*.

Before redistributing or using it commercially, review the relevant trademark and copyright constraints for your use case.
