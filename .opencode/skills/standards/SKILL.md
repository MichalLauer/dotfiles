---
name: standards
description: Standards for tools mdformat, R (e.g. air) and Python (e.g. ruff, ty). Use whenever the user asks you to add any standards for such tools.
---
# General rules

- Always copy the file into the root directory.
- If the config file does not exist, copy it.
- If it exists, try to merge it.
- If there are conflicts, ask user.
- If the tools are not available, install them into global `uv` tools.
- After preparing the config, tell the user how to run the tool.

# mdformat

- Formats markdown (`.md`) files.
- Needs python tools: `mdformat` `mdformat-gfm` `mdformat-myst`

## Config file

- The config file is located in [assets/.mdformat.toml](assets/.mdformat.toml)

## Installation

```bash
uv tool install mdformat --with mdformat-gfm --with mdformat-myst
```

## Usage

```bash
mdformat <file1.md> <file2.md>
mdformat <folder/*>
```

# air

- Formats R script (`.R`) files.
- Needs python tool: `air-formatter`

## Config file

- The config file is located in [assets/.air.toml](assets/.air.toml)

## Installation

```bash
uv tool install air-formatter
```

## Usage

```bash
air format <file1.R> <file2.R>
air format <folder/*>
```