# template-bun-library

[![version](https://raw.githubusercontent.com/flowscripter/template-bun-library/badges/version.svg)](https://github.com/flowscripter/template-bun-library/releases)
[![build](https://github.com/flowscripter/template-bun-library/actions/workflows/release-bun-library.yml/badge.svg?branch=main)](https://github.com/flowscripter/template-bun-library/actions/workflows/release-bun-library.yml?query=branch%3Amain+is%3Asuccess)
[![coverage](https://raw.githubusercontent.com/flowscripter/template-bun-library/badges/coverage.svg)](https://github.com/flowscripter/template-bun-library/blob/badges/coverage.md)
[![docs](https://raw.githubusercontent.com/flowscripter/template-bun-library/badges/docs.svg)](https://flowscripter.github.io/template-bun-library/index.html)
[![license](https://raw.githubusercontent.com/flowscripter/template-bun-library/badges/license.svg)](https://github.com/flowscripter/template-bun-library/blob/main/LICENSE)

> Project template for a Bun library

## Template Usage

Create a new Bun project using this as a template:

`bun create @flowscripter/template-bun-library`

## Bun Module Usage

Add the module:

`bun add @flowscripter/template-bun-library`

Use the module:

```typescript
import { world } from "@flowscripter/template-bun-library";

world();
```

## Development

Install dependencies:

`bun install`

Build (produces `dist/` for Node.js and TypeScript consumers; Bun uses raw source directly):

`bun run build`

Test:

`bun test`

Format:

`bun fmt`

Format check:

`bun fmt --check`

Lint (warnings fail the check):

`bun lint --max-warnings=0 index.ts src/ tests/`

Formatting and linting use Bun's built-in `bun fmt` and `bun lint` with their default style and rules, which need Bun 1.4.6 or newer. Lint warnings fail the check, as they do in CI.

Generate HTML API Documentation:

`bunx typedoc index.ts`

## Documentation

### Overview

Sample mermaid diagram to test rendering in markdown:

```mermaid
classDiagram
    Foo <|-- Bar
```

### API

Link to auto-generated API docs:

[API Documentation](https://flowscripter.github.io/template-bun-library/index.html)

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter
