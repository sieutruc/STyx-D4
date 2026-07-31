# STyx-D4

Distribution tree for the D4 build of **STyx**.

## Layout

| Path | Purpose |
|---|---|
| `resources/` | Public assets shipped next to the exe (frontend, config, data JSON) |
| `docs/` | User-facing docs |

## Getting started

```bash
git clone https://github.com/sieutruc/STyx-D4.git
cd STyx-D4
```

## Notes

- Build artifacts (`dist/`, `build/`, `*.exe`), logs, dumps and caches are ignored — see `.gitignore`.
- Never commit private keys, tokens or `.env` files.
