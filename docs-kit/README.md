# FYTALA Documentation Kit

This directory defines the versioned contract for consistent FYTALA documentation rendering. Prime is the canonical source repository for version `1.4.0`; the manifest references authoritative files in their normal repository locations so the live renderer configuration and distributed kit cannot diverge inside Prime.

## Adoption contract

A consumer repository adopts the kit by:

1. Copying every manifest entry from `source` to its declared `destination` and preserving its `sha256` content hash.
2. Merging `workspaceSettings` into its root `.vscode/settings.json` without adding machine-specific browser paths.
3. Adding `.fytala-docs.json` with the adopted `kitVersion` and the location of its copied manifest.
4. Rendering `docs/DOCUMENTATION_RENDERER_TEST.md` in each supported renderer before enabling enforcement.

Repositories may add project-specific Markdown rules after the canonical stylesheet, but must not modify files governed by the manifest. A kit upgrade changes `kitVersion` according to Semantic Versioning: patches preserve appearance and compatibility, minor versions add backward-compatible capabilities, and major versions may change required files or rendering behavior.

`DocumentationStyleChecker` validates this contract as an advisory hygiene rule during rollout. It reports missing adoption metadata, unsupported schema versions, version mismatches, missing or modified governed files, renderer-setting drift, required style-token drift, and machine-specific Markdown PDF browser paths. The rule can be promoted to blocking enforcement after all FYTALA repositories adopt the kit.

## Canonical commands

Install a released tool version and manage the repository without a Prime source checkout:

```bash
dotnet tool install --global Prime.ProjectHygiene.Cli --version <exact-version>
prime-hygiene init --repo-root .
prime-hygiene check --repo-root . --severity-threshold Warning
prime-hygiene sync --repo-root .
```

`init` preserves conflicting consumer files by stopping before it writes. `sync` requires an existing adoption marker and updates only manifest-governed content. Both commands merge portable workspace settings without replacing unrelated editor preferences.

The renderer test is a visual acceptance fixture, not generated documentation. Exported HTML, images, and PDFs are local verification artifacts and should not be committed unless a repository explicitly publishes them.

## Version 1.3.0: document purpose and readable evidence placement

The shared guide now defines canonical-document responsibilities, a reusable agent/automation rule, single-source evidence placement, current-state handovers and linked history. Long documents remain valid: purpose, clarity and navigation determine quality, not size. Mermaid is encouraged where it explains relationships or behavior, with accessible prose and explicit current/proposed status.

No asset, renderer setting, schema or required-file change is introduced. Existing hash/renderer checks remain mechanical checks, not readability certification. Consumers must also reconcile project-owned AGENTS.md and automation prompts; a kit sync deliberately preserves those files. Templates supplies aligned instructions for newly generated projects. Adopt this exact version explicitly and review local differences; no downstream rollout or package publication is implied.

## Version 1.4.0 — Visual architecture

The [shared guide](../docs/DOCUMENTATION_STYLE_GUIDE.md#visual-architecture-across-fytala-projects) now covers context, runtime flow, failure paths and ownership. Keep activity in a separate history and preserve earlier evidence. No new required kit files, asset changes or renderer settings.

For existing projects, adopt 1.4.0 explicitly. Review project-owned architecture, contributor instructions and automation after adoption. A kit sync preserves those files. New Templates projects include a visual starter and a linked development history.
