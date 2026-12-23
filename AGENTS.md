# AgentNote

Monorepo containing:

1. **npm package** (`package/`) - See `package/AGENTS.md`
2. **Website/docs** (`package/example/`) - See `package/example/AGENTS.md`
3. **MCP server** (`mcp/`, a private workspace bundled in `@exploreinsight/agentnote`)
4. **Agent skills** (`skills/`)

## What is AgentNote?

A floating toolbar for annotating web pages and collecting structured feedback for AI coding agents.

## Development

```bash
pnpm install    # Install all workspace dependencies
pnpm dev        # Run both package watch + website dev server
pnpm build      # Build package only
pnpm pack:local # Build the toolbar and MCP server into one install archive
```

## Important

The personal fork uses local package archives and private GitHub Packages releases. Changes to `package/src/` affect projects that install the updated package. Publishing is manual and only with explicit authorization.
Website changes (`package/example/`) affect the local example site.

## PR/Issue Approach

- Package size is critical - avoid bloat
- UI changes need extra scrutiny
- Plugins/extensions → encourage separate repos
- External binary files → never accept

## Annotations

Whenever the user brings up annotations, fetch all the pending annotations before doing anything else. And infer whether I am referencing any annotations.
