# pdf-specialist-plugin

[日本語](./README.ja.md)

An all-in-one plugin for **pdf-specialist**, a subagent for working with PDFs. Installing it gives you the agent definition and — through plugin dependencies — the four PDF Family MCP servers and the pdf-trust / pdf-publish / pdf-read Skills, in one step.

> Implements pattern 1 (Claude subagent) of the PDF specialist agent design.
> **v0.4.0 has not been through real use yet either** — the remaining details (model, delegation
> triggers) will be corrected against what actually happens in practice.

## Layout

```
pdf-specialist-plugin/
├── .claude-plugin/plugin.json   # Manifest + dependencies
└── agents/pdf-specialist.md     # Subagent definition (delegation triggers + hard rules)
```

Nothing else is bundled. The four MCP servers and the two Skills are all
[declared as dependencies](#everything-comes-from-dependencies) and installed from the same
marketplace.

## Install

```
/plugin marketplace add shuji-bonji/claude-plugins
/plugin install pdf-specialist
```

The seven dependencies — `pdf-trust`, `pdf-publish`, `pdf-read` and the four MCP plugins — are installed
automatically and listed at the end of the install output. Requires **Claude Code v2.1.110 or
later** (v2.1.143+ for enable/disable to propagate to dependencies).

### Environment

| Variable | Server | Required | Purpose |
|---|---|---|---|
| `PDF_INPUT_DIRS`, `PDF_OUTPUT_DIR` (or the config file) | pdf-reader, pdf-verify, pdf-writer | **Yes** (reader 0.35.0+, verify 0.36.0+, writer 0.35.0+) | The folders to read (absolute, separated by `:`, or `;` on Windows) and the one folder pdf-writer writes to. Without them every tool call that takes a file path is refused (`INVALID_ARGUMENT`, `LOCATIONS_NOT_SET`). When the servers are started by the MCP plugins this plugin depends on, write `{"inputDirs": ["/absolute/folder"], "outputDir": "/absolute/folder"}` to `~/.config/pdf-agent-stack/config.json`, which the three servers share |
| `PDF_SPEC_DIR` | pdf-spec | Yes, to use pdf-spec | Directory holding the specification PDF corpus. Without it pdf-spec fails to start; the other three servers and both Skills still work |
| `PDF_SPEC_CACHE_DIR` | pdf-spec | Optional | Where pdf-spec v0.5.0+ keeps its on-disk index cache (default `${XDG_CACHE_HOME:-~/.cache}/pdf-spec-mcp`). The first `search_spec` / full `get_requirements` on a spec builds an index (6–14 s); every later server process reads it back in under a second. `PDF_SPEC_CACHE=off` disables it |
| `PDF_VERIFY_VERAPDF` | pdf-verify | Optional | Path to the veraPDF executable. Falls back to a PATH lookup, then to the built-in rule subset |
| `PDF_VERIFY_TRUST_ANCHORS` | pdf-verify | Optional | Directory of trust anchor certificates. Without it a verdict cannot go beyond `use_with_caution` |
| `PDF_WRITER_FONT` | pdf-writer | In practice, for Japanese output | A single-face `.ttf` / `.otf` (the static Noto Sans JP build is a good choice) |

Set these in your shell environment (launchd, `.zshenv`, and so on). The servers are started by the four
MCP plugins installed as dependencies, not by this plugin. Their `plugin.json` files differ:

- pdf-reader-mcp, pdf-verify-mcp and pdf-writer-mcp have no `env` block. Their servers inherit the environment of the host that starts them
- pdf-spec-mcp declares `"PDF_SPEC_DIR": "${PDF_SPEC_DIR}"` in `env`, and whether `${PDF_SPEC_DIR}` is substituted is up to the host. Per the table in pdf-spec-mcp's README, Claude Code in a terminal substitutes it; Grok Build 1.0.30 and a cloud session linked through the Claude desktop app ("Link to this computer") do not. When the literal text arrives, pdf-spec (v0.6.2+) answers `REGISTRY_ERROR` with a message starting `PDF_SPEC_DIR is the unexpanded text "${PDF_SPEC_DIR}"`, and its first `next_actions` entry asks for an absolute path in the host's own config

> [!WARNING]
> **In a cloud session linked to a computer through the Claude desktop app ("Link to this computer"), `PDF_WRITER_FONT` and `PDF_SPEC_DIR` did not reach the plugins' servers** (trial E3, 2026-11). This is not about Claude Code in a terminal.
>
> - pdf-writer: the first create call fails with `FONT_REQUIRED`. Passing `fontPath` (an absolute path to the font) on the call works, and the error's `next_actions` suggests the same
> - pdf-spec: `PDF_SPEC_DIR` arrives as the literal string `${PDF_SPEC_DIR}` and the server answers `REGISTRY_ERROR`. No call argument works around it. In E3, pdf-spec was checked through a separately registered server with `PDF_SPEC_DIR` set explicitly
>
> Grok Build 1.0.70 (E4) behaved the same way for the plugins, while a value written in its `config.toml` MCP entry was expanded.

### Version requirements

- pdf-verify-mcp **v0.7.0+** — `evaluate_policy`, which pdf-trust's four-value verdict depends on.
  **v0.10.0+ recommended** — `verify_integrity` then reports an object-level diff of the revision
  chain, so "what changed after signing" can be answered per object. The verdict itself is unchanged.
  **v0.17.0+ recommended for audit reports** — whether the revision list is the whole history
  (`revisionChain`, v0.16.0) and whether the `startxref` count and the listed revisions differ for a
  stated reason (`revisionCountAgreement`, v0.17.0) are then fields; pdf-trust v0.7.0 reads them
  instead of matching prose in `notes`.
  **v0.29.0+ recommended for signature verdicts** — v0.27.0 judges certificate validity and
  revocation at the time of a verified timestamp (ISO 32000-2 §12.8.3.4.5 / §12.8.3.4.6), and a
  revoked signer certificate is `revoked_after_validation_time` only when a timestamp proves the
  signature predates the revocation, `indeterminate` otherwise. v0.28.0 stops using revocation
  information older than `revocation_freshness` (default 24 hours) as evidence for `good`, and
  v0.29.0 stops cutting JSON at a character count. pdf-trust v0.8.1 / v0.8.2 read these
- pdf-reader-mcp **v0.10.0+** recommended — `locate_objects` (object number → page and rectangle),
  which is what turns that diff into a location. **v0.11.0+** adds the other direction:
  `extract_structured_text` with `includeBbox` (`include_bbox` up to v0.38.x) locates a
  *structure element*, so "annotate this paragraph" needs no coordinate from the user either.
  **v0.14.0+ recommended for reading** — every text-returning tool now carries `scope`, saying
  which of the two readings behind its answer were done (taking the characters off the page, and
  observing whether those characters have a route to Unicode). A field whose reading did not
  happen is `null`, never `0`, `false` or `""`, so "not read" no longer looks like "read and found
  nothing". `render_page` also stops a page that does not finish rasterising instead of hanging
  the server.
  **v0.15.1+ recommended for encrypted documents** — from v0.15.0 a document whose key can be
  derived from the empty user password is decrypted and read; v0.15.1 stops `summarize`'s `next`
  from telling the caller to decrypt such a document first.
  **v0.39.0+ recommended** — v0.39.0 renames the arguments to camelCase, and the agent names
  `includeBbox`. v0.39.0 and v0.40.0 still accept the old name `include_bbox` and append a notice
  to the response.
- pdf-writer-mcp **v0.15.0+** recommended — `preserveSignatures`, `tag_form_fields`.
  **v0.16.0+** adds PDF 2.0 output and the PDF/A-4 / PDF/A-4f containers (`ensure_pdfa` `flavour`).
  **v0.21.1+** makes `ensure_tagged` return the "claims, not checked" warning on success as well
  **v0.28.1+ recommended** — v0.27.0 writes PDF/UA-2 (`tagged: true` with `pdfVersion: "2.0"`);
  v0.28.0 returns `output` (the version and declarations of the written file) on every result,
  which the agent uses to pick the flavours to measure; v0.28.1 fixes the `/Contents` of
  annotations and widgets added to a PDF/UA-2 document

- pdf-spec-mcp **v0.7.0+** — required if the agent cites ISO 32000-1 (`spec: "pdf17"`): up to
  v0.6.2 `get_section` / `get_requirements` / `search_spec` on that document carried the
  neighbouring sections' text and `get_tables` returned 0 tables for every section.
  **v0.8.0+ recommended** — `boundary` / `sectionsCutByPage` say whether a section's content was
  cut at a heading or at a page edge, so the agent can tell "no table seen" from "no table".
  **v0.9.0+ recommended** — tables in an annex carry their `caption` (`Table F.5`,
  `Table Annex O.3`); up to v0.8.0 they came back `caption: null` and consecutive annex tables
  sharing a header were merged (Annex F of ISO 32000-1 returned 7 tables for its 12)

- **Node.js 20 or later.** The 2026-08-27 releases (spec 0.6.0, reader 0.13.0, verify 0.18.0,
  writer 0.21.0) put `engines.node` at `>=20` on all four servers; reader still ran on Node 18
  up to v0.12.0. The servers start through `npx`, so the Node that matters is the one running
  Claude Code

Each MCP plugin connects with `@latest`, so these are normally satisfied. No version range is
pinned in `dependencies` (see below).

> The 2026-08-27 releases **reject an argument the input schema does not declare** (until then it
> was silently dropped). The only argument this agent names is `includeBbox` on
> `extract_structured_text` (`include_bbox` up to reader v0.38.x), which is declared.

## Usage

Ask the main agent as you normally would; the description's triggers route the work to pdf-specialist:

- "Can I trust this contract PDF?" → pdf-trust (`profile=contract`)
- "Turn this Markdown into a tagged, PDF/UA-conformant PDF" → pdf-publish
- "Pull the section about X out of this 500-page PDF" / "read this scanned PDF" → pdf-read
- "Is a document title mandatory for tagged PDF? Which clause says so?" → pdf-spec lookup

## Design rules

1. **Never override a verdict** — `evaluate_policy` and veraPDF decide; the agent only explains
2. **Keep declaration and conformance apart** — after any `ensure_*`, run `validate_conformance` with the matching flavour
3. **Always `outputFile`** — a file name relative to the output folder (writer 0.35.0+); otherwise a few MB of PDF comes back as millions of characters of base64
4. **Say what was skipped** — anything an unconnected MCP would have covered is reported as not checked, not as fine
5. **Answer in two layers** — a machine-readable summary, then a report for a human

## Everything comes from dependencies

```json
"dependencies": [
  "pdf-trust", "pdf-publish", "pdf-read",
  "pdf-reader-mcp", "pdf-spec-mcp", "pdf-verify-mcp", "pdf-writer-mcp"
]
```

This plugin ships an agent definition and nothing else. It got there in two steps, both driven by
the same failure mode.

**v0.3.0 — the Skills.** Up to v0.2.0 they were **copies** in `skills/`, re-synced by hand from
[pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill) and
[pdf-publish-skill](https://github.com/shuji-bonji/pdf-publish-skill). A copy silently went stale,
which is what copies do. An installed plugin cannot reference files outside its own directory —
symlinks and submodules do not survive installation, because the external files are never copied
into the cache. So bundling and depending were the only two options, and depending is the one that
cannot drift.

**v0.4.0 — the MCP servers.** The manifest used to define all four inline, which collided with the
standalone MCP plugins: Claude Code skipped this plugin's copies as duplicates of the same command.
Worse, an MCP server's tools are named `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`, so
the prefix depended on **which plugin won the duplicate check** — that is, on what else the user
had installed. A static `tools` allowlist in the agent cannot be correct for both cases. Declaring
the MCP plugins as dependencies makes the names deterministic.

That mattered more than it sounds: through v0.3.0 the agent's allowlist read `mcp__pdf-reader__*`,
which matches nothing under the documented naming, so **the agent had no PDF tools at all**. The
patterns are now spelled out in full in `agents/pdf-specialist.md`.

All six names resolve **within the same marketplace** as this plugin, so no
`allowCrossMarketplaceDependenciesOn` entry is needed. No version range is pinned: each dependency
tracks whatever version its marketplace entry provides. Pinning one would require the marketplace
to carry `pdf-trust--v{version}` git tags, which is a separate convention from the per-repository
release tags in use today.

## Open questions (to be settled by real use)

- [x] **Dependency resolution works** (verified 2026-07-27 on Claude Code v2.1.212): a clean
      `claude plugin install pdf-specialist@shuji-bonji` reported `(+ 2 dependencies: pdf-publish,
      pdf-trust)`; uninstalling reported pdf-trust as an auto-installed dependency eligible for
      `claude plugin prune`; and disabling pdf-trust while pdf-specialist is enabled is refused
      with a chained command. What is *not* yet verified is delegation and day-to-day use
- [x] **The `tools` wildcards did not match** (found 2026-07-27). The documented naming is `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`, so `mcp__pdf-reader__*` matched nothing and the allowlist left the agent with only Read / Glob / Skill. Fixed in v0.4.0 by writing the full prefixes and moving the MCP servers to dependencies so the names stop depending on what else is installed
- [x] This plugin's own `env` block was removed (2026-07-26). At the time this plugin defined the MCP servers itself, and another plugin had shown `"${PDF_SPEC_DIR}"` arriving verbatim and producing a REGISTRY_ERROR. Since v0.4.0 the servers come from the MCP plugin dependencies, and this plugin has neither `env` nor `mcpServers`. Whether `${VAR}` is substituted depends on the host (see Environment)
- [x] **In a remotely linked session the subagent cannot see the MCP servers** (trial E3, 2026-11). When a cloud session is linked to a Mac through Claude Desktop, the plugins' tools are named `mcp__remote-devices__plugin_pdf-*`, which the `tools` allowlist in `agents/pdf-specialist.md` (`mcp__plugin_pdf-*`) does not match. The subagent then sees only Read / Glob / Skill and cannot work with PDFs. The prefix is added by the host and cannot be changed from this plugin's definition. In Grok Build 1.0.70 (E4) delegation worked, and the subagent's Trust Report gave the same verdict and firedRules as the parent session auditing the same file
- [ ] Whether the subagent can call the MCP servers when delegated from a local Claude Code session (no remote link)
- [ ] How reliably delegation fires (wording of the description)
- [ ] Model choice — whether sonnet suffices, or specification-heavy work warrants a stronger model
- [ ] Behaviour when auditing several PDFs at once

## License

MIT
