---
name: minecraft-agent-swarm-thomas-workflow
description: Develop, test, and maintain the minecraft-agent-swarm-thomas repository (remote Kizuno18/minecraft-agent-swarm-1, fork of thomas-rife/minecraft-agent-swarm). Use when working on graph-based objective and progression trees, role-specialized swarm bots (Atlas, Flora, Forge, Mason, Blade), stash ledger classification, blueprint builders, or TypeScript unit tests in this fork.
---

# Minecraft Agent Swarm (Thomas Fork) Workflow

Develop and maintain `minecraft-agent-swarm-thomas`, mapped to `origin` `Kizuno18/minecraft-agent-swarm-1` and `upstream` `thomas-rife/minecraft-agent-swarm`. This fork extends the 5-bot local-LLM Mineflayer swarm with graph-based objective trees, progression observers, settlement blueprints, and farm/stash ledgers.

## Repository Layout and Remotes

- Local path: `/home/spark/minecraft-agents/minecraft-agent-swarm-thomas`.
- Git remotes: `origin` is `Kizuno18/minecraft-agent-swarm-1.git` (note the `-1` suffix) and `upstream` is `thomas-rife/minecraft-agent-swarm.git`.
- Default branch: `main`.
- Graph and planning modules: `src/bot/objective-tree.ts`, `src/bot/progression-tree.ts`, `src/bot/progression-observer.ts`, `src/bot/progression-runtime.ts`, `src/bot/action-menu.ts`, and `src/bot/goal-requirements.ts`.
- Skills and ledgers: `src/skills/` including `stash-ledger.ts`, `farm-ledger.ts`, `farm-site.ts`, `settlement-layout.ts`, `build-structure.ts`, `strip-mine.ts`, and `src/skills/blueprints/` (`house.ts`, `warehouse.ts`, `workshop.ts`, `settlement.ts`).
- Bot team roles: Atlas (Scout), Flora (Farmer), Forge (Miner), Mason (Builder), and Blade (Combat), supervised via `scripts/supervise-swarm.mjs`.

## Core Commands

Install dependencies:

```bash
npm ci
```

Run the full TypeScript test suite (uses Node test runner with `tsx` and `--test-force-exit`):

```bash
npm test
```

Run a single focused test file:

```bash
node --import tsx --test src/skills/stash-ledger.test.ts
```

Run lint, formatting, and ESM build checks:

```bash
npm run lint
npm run format:check
npm run build
```

Run the supervised swarm or watch mode locally:

```bash
npm run dev
npm run dev:watch
```

## Development Conventions

1. Verify `git remote -v` points to `Kizuno18/minecraft-agent-swarm-1` before pushing so branches do not target the JesseRWeigel fork by mistake.
2. Branch off `main` using `feat/<topic>` or `fix/<topic>` and never push directly to `main`.
3. Watch item-classification precedence in ledger modules; for example, `fix/stash-ledger-category-precedence` ensures metal-tier tools (such as `iron_pickaxe`) and golden food (`golden_apple`, `golden_carrot`) classify before generic metal material rules in `src/skills/stash-ledger.ts`, verified by `src/skills/stash-ledger.test.ts`.
4. Keep `.DS_Store`, `memory-backups/`, and generated audio files (`overlay/audio/`) out of commits.
5. Update `docs/progression-tree.md` when changing progression graph nodes, prerequisites, or verification rules.

## Pre-PR Verification

Before pushing or opening a PR to `Kizuno18/minecraft-agent-swarm-1` or `thomas-rife/minecraft-agent-swarm`:

- Run `npm test`, `npm run lint`, and `npm run format:check`.
- Confirm `npm run build` compiles cleanly with `tsup`.
- Double-check that only intended `src/` and `docs/` changes are staged.
