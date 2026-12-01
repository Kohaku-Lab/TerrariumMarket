# kt-agy

Runs **your own, already signed-in Google Antigravity CLI (`agy`)** as a
KohakuTerrarium creature. `AgyCreature` is an external creature: agy runs its
own reasoning loop, and KohakuTerrarium hosts it like any other creature.

## No login, by design

This package has no login of its own. It never reads, copies or stores agy
credentials, never calls Google APIs and never changes the agy binary. It
talks to agy only through agy's supported interfaces: `agy acp` (Agent Client
Protocol), MCP servers, custom agents and hooks. Sign in yourself with
`agy acp --login`.

## Install

Requires KohakuTerrarium 2.2.5 or newer and agy 1.5.0 or newer.

```bash
kt install @kt-agy
kt doctor
```

## Use

Give a creature a model of the `agy` backend, for example
`agy/gemini-4-hydrogen`. Selecting an agy model builds an `AgyCreature`.
Only agy creatures can select agy models, and an agy creature can select only
agy models.

- The creature's KohakuTerrarium tools and sub-agents are offered to agy over
  MCP; KohakuTerrarium plugins also gate agy's own tools.
- agy's approval requests appear as KohakuTerrarium confirm dialogs.
- Triggers, mid-turn steering, interrupt and session resume work.
- Thought level, mode and sandbox are model variants in the model picker.
- Settings → Antigravity (agy) shows status and defaults; the agy creatures
  tab lists running creatures and their saved agy homes.

See the [repository README](https://github.com/Kohaku-Lab/kt-agy) for options
and details.
