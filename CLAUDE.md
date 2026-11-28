# CLAUDE.md

LFGETH/lfgeth is a modernized fork of Scaffold-ETH 2 (SE-2) with Hardhat 3 and Foundry side by side and a Next.js 16
frontend. It holds no Greek protocol code; `~/_greek/AGENTS.md` lists it under legacy and examples.

- Work happens on branch **`combine`**. `main` tracks upstream SE-2 (Hardhat 2 + hardhat-deploy) and is 43 commits
  behind `combine`. `BRANCH_ANALYSIS.md` records which upstream branches were merged.
- `README.md` is the upstream SE-2 Foundry README. Its `yarn generate`, `yarn account` and `yarn account:import` don't
  exist at the root here; use the `hardhat:account:*` / `foundry:account:*` scripts.
- Contracts are still the SE-2 template (`YourContract.sol`; the Foundry test is a commented-out stub).

## Stack

Yarn 4.12.0 (`.yarnrc.yml`: `npmMinimalAgeGate: 7d`), Node >= 20.18.3, Hardhat 3.1 + Ignition, Foundry, Next.js 16.1,
React 19.2, RainbowKit 2.2.10, wagmi 3.1.0, viem 2.43.3, Tailwind v4 with hand-written component classes (no DaisyUI),
ESLint 9 flat config.

## Commands (repo root)

```bash
yarn chain / yarn foundry:chain       # local Hardhat node / Anvil
yarn deploy / yarn foundry:deploy     # Ignition deploy to localhost / forge script deploy
yarn start                            # Next.js dev server, localhost:3000 (/debug = contract UI)
yarn hardhat:test / yarn foundry:test
yarn hardhat:compile / yarn foundry:compile
yarn next:build / yarn next:check-types / yarn next:lint
yarn lint / yarn format               # all packages
```

- `yarn deploy` (Hardhat) is hardcoded to `--network localhost`. For a live network use
  `yarn foundry:deploy --network <name> [--file DeployX.s.sol]`.
- `yarn hardhat:account` and `yarn hardhat:account:generate` point at `scripts/listAccount.ts` and
  `scripts/generateAccount.ts`, which don't exist; they fail.
- The pre-commit hook runs `yarn next:check-types` on the whole project, then lint-staged (ESLint on staged TS,
  `forge fmt` on staged Solidity).

## Layout

| What | Where |
|---|---|
| Solidity (shared by both frameworks) | `packages/contracts/contracts/` |
| Ignition modules / Hardhat scripts | `packages/contracts/ignition/modules/`, `packages/contracts/scripts/` |
| Forge scripts / tests / JS helpers | `packages/contracts/script/`, `test/`, `scripts-js/` |
| Configs | `packages/contracts/hardhat.config.ts`, `foundry.toml`, `Makefile` |
| Generated ABIs + addresses for the frontend | `packages/nextjs/contracts/deployedContracts.ts` (hand-added: `externalContracts.ts`) |
| Contract hooks (`useScaffoldReadContract`, `useScaffoldWriteContract`, `useScaffoldWatchContractEvent`, ...) | `packages/nextjs/hooks/scaffold-eth/` |
| Frontend config (`targetNetworks`, `pollingInterval`, ...) | `packages/nextjs/scaffold.config.ts` |
| Component classes and theme colors (`[data-theme="dark"]`) | `packages/nextjs/styles/globals.css` |

## Gotchas

- RPC keys: `hardhat.config.ts` and `scaffold.config.ts` fall back to SE-2's shared public Alchemy and WalletConnect
  keys when env vars are unset. Set `ALCHEMY_API_KEY` in `packages/contracts/.env` (created from `.env.example` on
  install) and `NEXT_PUBLIC_ALCHEMY_API_KEY` for the frontend. `foundry.toml`'s `base` / `baseSepolia` endpoints are
  public RPCs; use the Alchemy URLs instead.
- ESLint uses `@eslint/js` + `typescript-eslint` in `packages/nextjs/eslint.config.mjs`; `eslint-config-next` is
  installed but not used.
- Type workarounds to keep: `burner-connector` bundles a different RainbowKit, so `services/web3/wagmiConnectors.tsx`
  casts it; several scaffold hooks cast with `as unknown as` for wagmi inference.
