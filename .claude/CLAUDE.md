# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`@flowscripter/template-bun-library` -- project template for a Bun library. Exports a minimal `world()` function as an example of a publishable Bun module.

## Commands

```bash
# Install
bun install

# Test
bun test

# Format (auto-fixes in place; needs Bun 1.4.6 or newer)
bun fmt

# Format check
bun fmt --check

# Lint (warnings fail the check)
bun lint --max-warnings=0 index.ts src/ tests/

# Generate HTML API documentation
bunx typedoc --readme none index.ts
```

## Architecture

- `index.ts` -- public entry point; re-exports everything from `src/`
- `src/world.ts` -- example exported function (`world()`)
- `tests/world_test.ts` -- Bun test suite for the world module
- `tsconfig.json` -- TypeScript configuration
- `package.json` -- module metadata; `"module": "index.ts"` for Bun resolution

This line was added to test the docs-only gate and can be removed.

## Badges and Coverage

README badges (version, coverage, docs, license) are SVGs served from this repo's orphan `badges` branch, written on each release by the shared `release-bun-library.yml`; build uses GitHub's workflow badge. The coverage gate uses the org default thresholds (no `with:` block in `validate-bun-library-pr.yml`), so keep line coverage at or above 80%.
