# CLAUDE.md — chatops-series

**Organization rules (mandatory): https://github.com/nlink-jp/.github/blob/main/CONVENTIONS.md**

## Non-negotiable rules

- **Tests are mandatory** — write them with the implementation. A feature is not complete without tests.
- **Design for testability** — pure functions, injected dependencies, no untestable globals.
- **Never `go build` directly** — always use `make build` (outputs to `dist/`). `go build` without `-o dist/...` drops the binary in the project root, polluting the working tree.
- **Docs in sync** — update `README.md` and `README.ja.md` in the same commit as behaviour changes.
- **Small, typed commits** — `feat:`, `fix:`, `test:`, `chore:`, `docs:`, `refactor:`, `security:`

## This series

Pipe-friendly Slack tools for ChatOps automation and monitoring.

```
chatops-series/
├── swrite/         github.com/nlink-jp/swrite          (Go — Slack writer for bot pipelines)
├── stail/          github.com/nlink-jp/stail           (Go — Slack tail -f)
├── scat/           github.com/nlink-jp/scat            (Go — Slack CLI for services, bot token)
├── slack-router/   github.com/nlink-jp/slack-router    (Go — Slash Command daemon)
├── md-to-slack/    github.com/nlink-jp/md-to-slack    (Go — Markdown → Slack Block Kit)
├── slack-mcp-extender/  github.com/nlink-jp/slack-mcp-extender  (Go — official Slack MCP proxy + upload tools; user-token by design)
└── slack-bot-mcp/  github.com/nlink-jp/slack-bot-mcp  (Go — Slack MCP + watch for an AI agent as its own bot; bot token)
```

## Release checklist

The steps are [CONVENTIONS.md §Release Checklist](https://github.com/nlink-jp/.github/blob/main/CONVENTIONS.md#release-checklist) —
open it for each release. This is its outline, not a substitute.

1. Update `CHANGELOG.md` → commit `chore: release vX.Y.Z` (do not push yet)
2. `make vuln` (Go: `govulncheck`; Python: `uv audit --frozen`). A finding
   stops the release before the version is spent: `git reset --soft HEAD~1`,
   fix it in its own commit, commit the release again
3. Tag → push (the build reads its version from the tag)
4. `make clean && make package` — builds every platform, notarizes darwin/arm64
5. `make verify-release`
6. `gh release create` (no assets) — only after step 5 passes
7. Upload each archive one by one (`gh release upload`)
8. `make brew` for tap-eligible tools
9. Update umbrella submodule pointer in this repo
10. Update `nlink-jp/.github/profile/README.md` if new tool
11. Feed new knowledge back to `nlink-jp/knowledge` if any arose
12. Run `check-org.sh` to verify all green
