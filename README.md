# AgentNote

AgentNote is a personal fork of [Agentation](https://github.com/benjitaylor/agentation) by Benji Taylor, with website-wide feedback collection and improvements for personal development workflows.

Click elements on your page, add notes, and collect structured feedback that helps AI coding agents find the exact code you're referring to.

## Install in your projects

AgentNote is distributed through the private GitHub Packages registry under
`@exploreinsight`. Ask the maintainer for read access to the combined package.

Create a [GitHub personal access token (classic)](https://github.com/settings/tokens)
with `read:packages` permission. Sign in once on your development machine:

```bash
npm login --scope=@exploreinsight --registry=https://npm.pkg.github.com --auth-type=legacy
```

Enter your GitHub username and use the token as your password. Keep the token
in your personal npm configuration. Then install AgentNote from your app directory.
This includes the toolbar and MCP CLI:

```bash
pnpm add -D @exploreinsight/agentnote
# Or:
npm install -D @exploreinsight/agentnote
```

If needed, add this non-secret scope mapping to your project's `.npmrc`:

```ini
@exploreinsight:registry=https://npm.pkg.github.com
```

### Local development

From this repository, using Node 22 and pnpm 10:

```bash
pnpm install --frozen-lockfile
pnpm pack:local
```

To test a local build in another project, install its archive:

```bash
pnpm add -D "$HOME/.local/share/agentnote/exploreinsight-agentnote-3.2.0.tgz"
```

After changing AgentNote, run `pnpm pack:local` again. To refresh a project's
existing installation of the same version, remove the dependency and reinstall
the new archive.

### Share access

The maintainer can open the
[ExploreInsight packages list](https://github.com/ExploreInsight?tab=packages),
select the combined `@exploreinsight/agentnote` package, choose Package settings →
Manage access, and invite the recipient's GitHub account with **Read** access.
Keep the package private and use independent package permissions if it is linked
to the public repository.

Each recipient uses their own GitHub account and read-only token to sign in
and install. The source code and package archives retain Agentation's license
and notices. Sharing and use must comply with that license.

For future versions, bump the package version and include `[publish-private]` in
the main commit message, or manually run the
[Publish private packages workflow](https://github.com/ExploreInsight/agentnote/actions/workflows/publish-private-packages.yml)
on `main`. Existing published versions are skipped so they cannot be accidentally overwritten.

## Usage

```tsx
import { AgentNote } from '@exploreinsight/agentnote';

function App() {
  return (
    <>
      <YourApp />
      {process.env.NODE_ENV === 'development' && <AgentNote />}
    </>
  );
}
```

The toolbar appears in the bottom-right corner. Click to activate, then click any element to annotate it.

## Connect to your agent

Copied feedback works with Claude Code, Codex, Gemini, Grok, or any AI tool.
For direct sync, register the local server with your MCP client and
connect the toolbar to its HTTP endpoint:

```tsx
<AgentNote endpoint="http://localhost:4747" />
```

Keep the agent running, add a test annotation, and ask it to read the feedback.
The combined package includes the MCP CLI. In an app with AgentNote installed, run:

```bash
pnpm exec agentnote-mcp server
```

To let Codex launch it across projects after GitHub Packages login and scope mapping:

```bash
codex mcp add agentnote -- npx -y --package=@exploreinsight/agentnote agentnote-mcp server
```

See the [MCP README](mcp/README.md) for setup options. The legacy MCP package
1.3.2 remains available for existing users.

## Features

- **Click to annotate** – Click any element with automatic selector identification
- **Text selection** – Select text to annotate specific content
- **Multi-select** – Hold Cmd/Ctrl to select elements individually, or drag to select multiple at once
- **Area selection** – Drag to annotate any region, even empty space
- **Animation pause** – Pause supported CSS animations, Web Animations, and videos to capture specific states
- **Structured output** – Copy markdown with selectors, positions, and context
- **Embedded pages** – Select elements in open shadow roots and same-origin iframes
- **Integration options** – Capture identifying attributes, choose metadata-only Copy formats, and open detected source locations through your editor integration
- **Hash routes** – Opt in to separate annotations and sessions for each hash route
- **Dark/light mode** – Toggle in settings, persists to localStorage
- **Zero dependencies** – No runtime libraries beyond the React peer dependencies

See the [package README](package/README.md) for props and integration examples.

## How it works

AgentNote captures class names, selectors, and element positions so AI agents can `grep` for the exact code you're referring to. Instead of describing "the blue button in the sidebar," you give the agent `.sidebar > button.primary` and your feedback.

## Requirements

- Node.js 20+ for the MCP CLI; Node.js 22 is recommended.
- React 18+
- Desktop browser recommended for drawing and layout gestures. Tap annotations and the Comments panel also work on narrow viewports.

## Docs

See the local example site and [upstream documentation](https://agentation.com).

## License

© 2026 Benji Taylor

Licensed under PolyForm Shield 1.0.0
