# AGENTS.md

## Cursor Cloud specific instructions

This is the **DefiLlama Adapters** repository — a pure Node.js project with ~6,000+ DeFi protocol adapters under `projects/`. No Docker, databases, or backend servers are needed.

### Key commands

| Action | Command |
|--------|---------|
| Install deps | `pnpm install` |
| Lint | `npm run lint` |
| Test an adapter | `node test.js projects/<protocol>/index.js` |
| Test with date | `node test.js projects/<protocol>/index.js 2024-10-16` |
| Build imports | `node scripts/buildImports.js` |

### Non-obvious caveats

- **Adapters call live blockchain RPCs and the DefiLlama pricing API** (`coins.llama.fi`). Network access is required for adapter tests.
- Some adapters fail due to chain-specific RPC issues (rate limiting, unsupported methods). This is normal; try a different adapter or configure custom RPCs in `.env` (see `env.sample`).
- The `hallmarks` validation in `test.js` requires date-string format (`YYYY-MM-DD`). Some older adapters (e.g. `aave`, `lido`) currently fail this check — this is a known repo issue, not a setup problem.
- The build script (`node scripts/buildImports.js`) exits 0 but logs import errors for adapters referenced by the API but not present locally. This is expected.
- The `punycode` deprecation warning on Node v22 is harmless.
- Do **not** edit or push `package-lock.json` — the project uses pnpm. CI relies on `pnpm-lock.yaml`.
