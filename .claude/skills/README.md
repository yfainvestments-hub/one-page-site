## Stitch Design Skills

Vendored from [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
(Apache-2.0, see `LICENSE-stitch-skills`) so they're available to Claude Code
in this project without any global/user-level setup.

14 skills across three areas:

- **Design** — `code-to-design`, `generate-design`, `manage-design-system`,
  `extract-design-md`, `extract-static-html`, `upload-to-stitch`
- **Build** — `react-components`, `react-native`, `remotion`, `shadcn-ui`
- **Utilities** — `design-md`, `enhance-prompt`, `stitch-loop`, `taste-design`

### Prerequisite

Most of these skills call out to the **Stitch MCP server**. Follow the
[Stitch MCP setup instructions](https://stitch.withgoogle.com/docs/mcp/setup/)
to register the server and credentials before using skills that generate,
edit, or sync Stitch designs (`shadcn-ui` and `enhance-prompt` work without it).
