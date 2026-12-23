# AgentNote Package

This is the publishable npm package. Changes here affect everyone who installs `@exploreinsight/agentnote`.

## Critical Rules

1. **NEVER run `npm publish`** - Only publish when explicitly instructed
2. **NEVER bump version** in package.json without explicit instruction
3. **NEVER modify exports** in index.ts without discussing breaking changes

## What Gets Published

- `dist/` folder (compiled toolbar and MCP server under `dist/mcp/`)
- `package.json`, `README.md`, `LICENSE`

## Before Modifying `src/`

- Consider: Is this a breaking change?
- Consider: Does this affect the API surface?
- Consider: Will existing users' code still work?

## Main Export

```tsx
import { AgentNote } from '@exploreinsight/agentnote';
```

The browser entry point uses React. The MCP entry point and CLI use Node.js dependencies, including an optional SQLite backend.

## Programmatic API

The component exposes these callback props (added in 1.2.0):

- `onAnnotationAdd(annotation)` - when annotation created
- `onAnnotationDelete(annotation)` - when annotation deleted
- `onAnnotationUpdate(annotation)` - when annotation edited
- `onAnnotationsClear(annotations[])` - when all cleared
- `onCopy(markdown)` - when copy button clicked
- `copyToClipboard` (boolean, default: true)

**API stability**: These are public contracts. Changing signatures or removing callbacks is a breaking change requiring a major version bump.

**Expansion ideas** (for future consideration):
- `onActivate` / `onDeactivate` - toolbar state changes
- `getAnnotations()` ref method - programmatic access
- `onExport` with format options

## Testing Changes

1. Run `pnpm build` to ensure it compiles
2. Check the example app still works: `pnpm dev`
3. Verify no TypeScript errors in consumers

## Publishing

When explicitly instructed to publish a new private version:

1. Bump the version in `package.json`.
2. Run both workspace test suites and build the combined package.
3. Check the packed archive contains both the React entry point and MCP CLI.
4. Commit and push with explicit authorization.
5. Manually run the private GitHub Packages workflow and verify the resulting package visibility.

The legacy MCP workspace is no longer independently published.
