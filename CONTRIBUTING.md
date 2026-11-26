# Contributing to Apex FPS Fix

Thanks for helping. Bug reports, new fixes, translations and design work are all welcome.

## Ways to contribute

| You are… | You can… |
|---|---|
| A player | Report bugs, share benchmark results, vote in [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions) |
| Someone who knows Apex settings well | Propose or improve a fix (see *Rules for fixes* below) |
| A translator | Add a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Pick a [`good first issue`](https://github.com/typhoonhealerfly/apex-fps-fix/labels/good%20first%20issue) |

## Rules for fixes

Every fix must:

1. Change only things a player could change by hand: the game's settings or config files, launch options, or Windows options.
2. Never inject code, read or write game memory, hook graphics APIs, or modify game files or the anti-cheat.
3. Be reversible and covered by the backup and restore system.
4. Explain in one plain sentence what it does and what it costs in image quality.
5. Come with a before and after benchmark (Firing Range, 60 s) on at least one PC.

## Development setup

```bash
git clone https://github.com/typhoonhealerfly/apex-fps-fix.git
cd apex-fps-fix
# toolchain: Rust stable, Node 20+, pnpm
pnpm install
pnpm tauri dev
```

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**
- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …)

## Code of conduct

Be kind and constructive. Requests for cheats, injectors or anything that touches the game process will be closed.
