# kt-biome-extended

Lightweight general-purpose and delegation-oriented creatures built on [kt-biome](https://github.com/Kohaku-Lab/kt-biome) for [KohakuTerrarium](https://github.com/Kohaku-Lab/KohakuTerrarium).

## Contents

| Creature             | Description                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| `simplified_general` | A lightweight variant of kt-biome's `general` creature with reduced context overhead.                         |
| `summoner`           | A variant of `simplified_general` that uses `group_*` tools to delegate tasks and coordinate other creatures. |

## Design

Both creatures use `base_config` to inherit upstream changes without copying kt-biome's files.

- `simplified_general` inherits from `@kt-biome/creatures/general`. It uses `standard` tool documentation, keeps only the `context_files` plugin, and limits the skill index to 16 KiB.
- `summoner` inherits from `@kt-biome-extended/creatures/simplified_general`. Its system prompt encourages delegation when it would improve efficiency or quality.

## Install

Requires [kt-biome](https://github.com/Kohaku-Lab/kt-biome) (provides the `general` base creature):

```bash
kt install https://github.com/Kohaku-Lab/kt-biome.git
kt install https://github.com/SLAPaper/kt-biome-extended.git

# or install this local checkout in editable mode
kt install ./kt-biome-extended -e
```

## Run

```bash
kt run @kt-biome-extended/creatures/simplified_general
kt run @kt-biome-extended/creatures/summoner
```
