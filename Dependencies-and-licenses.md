### Licenses

The project uses several development dependencies from the npm ecosystem 
(TypeScript compiler, linter, test framework, and build tools).

All dependencies are distributed under permissive open-source licenses.

License distribution among installed packages:

- MIT — 185
- Apache-2.0 — 15
- ISC — 13
- BSD-2-Clause — 8
- BSD-3-Clause — 3
- MIT-0 — 1
- Python-2.0 — 1

No copyleft licenses (such as GPL or AGPL) are present in the dependency tree.

The license information was obtained using:
```bash
npx license-checker --summary
```

> Most dependencies are used exclusively as development tools
and are not included in the distributed build artifacts.

### Direct dependencies

The project uses the following development dependencies:

- **typescript** — TypeScript compiler.
- **vite** — build tool and development server.
- **vitest** — unit testing framework.
- **@vitest/ui** — browser UI for running tests.
- **jsdom** — DOM implementation used in tests.
- **@testing-library/dom** — utilities for testing DOM behaviour.

Linting and static analysis:

- **eslint** — JavaScript/TypeScript linter.
- **@typescript-eslint/parser** — ESLint parser for TypeScript.
- **@typescript-eslint/eslint-plugin** — ESLint rules for TypeScript.
- **typescript-eslint** — shared utilities and configuration helpers.

Type definitions:

- **@types/node** — TypeScript type definitions for Node.js.

All dependencies are used only during development (build, linting, and testing)
and are not included in the distributed extension code.
