<div align="center">

# 📸 cli-shot

<img src="https://img.shields.io/npm/v/@kud/cli-shot?style=flat-square" alt="npm version" />
<img src="https://img.shields.io/badge/licence-MIT-blue?style=flat-square" alt="MIT licence" />
<img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen?style=flat-square" alt="Node >=20" />

**Automatic screenshots and recordings of interactive CLIs — pty capture, terminal emulation, PNG, asciicast, a web player, GIF or MP4 out.**

[Website](https://kud.io/projects/cli-shot) ·
[Documentation](https://kud.io/projects/cli-shot/docs) ·
[npm](https://www.npmjs.com/package/@kud/cli-shot)

</div>

Point it at a CLI. It asks which screens the CLI has, opens each one, and writes
an image per screen. No per-project script, no keystroke tables, no hand-cropped
window captures that go stale the next time the UI moves.

## Features

- **Screens discovered, not hardcoded** — asks the CLI via `--screen list`, so a tab you add shows up in the next run without touching this package
- **Real terminal emulation** — the pty stream is resolved to the grid a user would see, rather than every redraw concatenated
- **Fixtures by default** — `--mock` is on unless you opt out, because a screenshot outlives the moment it was taken
- **Deterministic and headless** — fixed size, fixed data, no window manager, runnable in CI
- **Scriptable last mile** — `--keys` reaches state a screen name can't address
- **Recordings too** — `--format cast` writes asciicast v2, `--format web` a static replay page ready for Vercel, and `--format gif` / `mp4` that page's window as a moving image

## Install

```sh
npm install --global @kud/cli-shot
brew install charmbracelet/tap/freeze   # the renderer
```

`gif` and `mp4` output also need ffmpeg and Playwright — see [Recordings](https://kud.io/projects/cli-shot/docs/recordings).

## Usage

```sh
cli-shot --out assets/screenshots -- pcloud
```

Everything after `--` is the command being driven. It needs to accept `--mock`, `--screen <name>` and `--screen list` — [the contract](https://kud.io/projects/cli-shot/docs/contract) — and cli-shot then writes one PNG per screen it lists, from fixtures.

The rest is in the documentation:

- [Usage](https://kud.io/projects/cli-shot/docs/usage) — every flag, and what cli-shot adds to your command
- [The contract](https://kud.io/projects/cli-shot/docs/contract) — what makes a CLI shootable
- [Recordings](https://kud.io/projects/cli-shot/docs/recordings) — asciicast, the web player, GIF and MP4
- [How it works](https://kud.io/projects/cli-shot/docs/how-it-works) — the capture pipeline and its limits
- [Library API](https://kud.io/projects/cli-shot/docs/api) — shooting from Node

<!-- landing:skip -->

## Development

```sh
git clone https://github.com/kud/cli-shot.git
cd cli-shot
npm install
npm run build           # compile to dist/
npm run typecheck       # check the types
npm test                # run the Vitest suite
npm run example:web     # drive examples/harbour.mjs, an invented TUI, into examples/web
npm run example:casts   # refresh the recordings in examples/casts
npx serve examples/web  # view the page, or use any static server
```

The two `example:` scripts use the built `dist/`, so `npm run build` comes first.

<!-- landing:/skip -->

## Related

- [@kud/cli-testing](https://github.com/kud/cli-testing) — the test-side sibling.
  Same app contract, no dependency between them.

## Licence

MIT © Erwann Mest

---

📚 **Full documentation → [cli-shot/docs](https://kud.io/projects/cli-shot/docs)**
