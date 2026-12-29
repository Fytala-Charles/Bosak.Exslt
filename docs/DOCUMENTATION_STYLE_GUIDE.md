<div align="center">
  <img src="../assets/logos/fytala-logo-color-dark.svg" width="100" alt="Fytala documentation style guide">
  <br><br>
  <h1>Fytala Documentation Style Guide</h1>
  <p>Branding, diagrams, and accessible presentation for Fytala projects</p>
</div>

---

## Purpose

This guide defines shared Markdown conventions for Fytala projects. Prime maintains the versioned kit. It keeps documents recognizably Fytala while preserving readable source text and compatibility with GitHub, IDE previews, generated HTML, and PDF output.

## Document Scope

The full branding contract applies to these canonical documents:

- `README.md`
- `docs/ARCHITECTURE.md`
- `docs/FEATURE_REQUESTS.md`
- `docs/INTEGRATION.md`
- `docs/MIGRATION.md`

Internal handover notes and package-level READMEs may use a compact heading without a branded banner. They should still use clear structure, accessible images, and the Fytala palette when they contain custom diagrams.

## Document Purpose and Evidence Placement

Canonical documents inform readers about the project as it currently stands. They may be lengthy when that detail serves their audience. Do not use byte, word or line counts as acceptance criteria; assess purpose, clarity, navigation, accuracy and accessibility instead.

| Document | Primary reader need |
|---|---|
| README | Purpose, current availability, getting started, build/verification and key links |
| ROADMAP | Priorities, milestones, dependencies, exit criteria and current delivery status |
| ARCHITECTURE | Current design, boundaries, responsibilities, dependency rules and decision links |
| INTEGRATION | Available integration paths, configuration, practical examples and limitations |
| FEATURE_REQUESTS | Requirement identity, scope, status and acceptance links |
| Evidence index and reports | Observations, experiments, previews, reconciliation/review findings and validation results |
| Agent handover | Current working state, blockers, next actions and pointers to evidence |
| Implementation log or history archive | Chronological delivery records and superseded handover entries |
| ADRs | Significant decisions, context, alternatives and consequences |

Use existing project equivalents where available; these responsibilities do not require creating empty files or imposing one folder layout.

**Reusable rule for agents, automation and reviews:** Keep README, ROADMAP, ARCHITECTURE and INTEGRATION focused on current capabilities, plans, design and usage. Do not prepend execution logs, observations, reconciliation notes, test counts or review histories. Store detailed evidence in dedicated reports and link to it. Update canonical documents only when their meaning changes. Preserve unresolved limitations and historical evidence.

Give each fact one authoritative home. A canonical document may summarize a material result or limitation in its relevant section and link to supporting evidence; it must not duplicate the report's running chronology. A concise release history may describe user-visible changes and link to detailed records. Dates in release histories, specifications or examples are not inherently clutter.

For long documents, organize sections around reader questions, provide a useful contents/navigation structure, explain concepts before implementation detail and keep examples close to the instructions they support. Prefer descriptive links to repeated status paragraphs. Use Mermaid when a relationship, dependency, boundary, process or state transition is clearer as a diagram. Keep diagrams focused, distinguish implemented and proposed elements, and explain their meaning in nearby prose. Follow the diagram, accessibility and renderer conventions below; essential meaning must remain available without diagram rendering.

When archiving, preserve evidence provenance, unresolved findings, stable anchors and links. Label historical status so readers do not mistake it for current capability. Do not silently revise frozen reports, accepted references or governed files. Keep handovers useful for resuming work and move superseded chronology into linked history rather than growing an indefinite current-state log.

Review canonical documents after an implementation step, but edit only those whose meaning changed. A successful test run or review alone normally belongs in evidence or handover records. Automated workers must follow the same placement rule; do not interpret a documentation-sync checklist as an instruction to append the same progress notice everywhere.

### Visual architecture across Fytala projects

Use `docs/ARCHITECTURE.md` to answer three questions at a glance. What does the system own? How does one operation work? Where does responsibility pass to another component or system?

Lead with a short statement of purpose and a system context diagram. Follow one real operation from entry to result. Show the data that crosses each boundary, who owns it and what happens on refusal, cancellation or failure. Keep the essential conclusions in short captions and nearby text so the page also works without a diagram renderer.

Choose the views that explain the implementation. A small library may need only a context view and a single request path.

| Reader question | Useful view | What to label |
|---|---|---|
| Who uses the system? | Context diagram | Callers, system boundary and external services |
| What can depend on what? | Component or package diagram | Direction of references, contracts and adapters |
| What happens during one request? | Sequence diagram or flowchart | Calls, decisions, results and error paths |
| What changes and who owns it? | State or data-flow diagram | Identity, mutation, lifetime, disposal and recovery |
| Where does it run? | Deployment view | Processes, storage, trust boundaries and communication |

Keep build dependencies separate from runtime call order. State what arrows mean. Give each figure a stable semantic anchor, a descriptive heading and a caption explaining the design consequence. Follow the [Mermaid conventions](#diagram-conventions) and distinguish implemented, optional, external and proposed behavior in words as well as visually. Avoid showing a proposed component as a working path. A newly scaffolded project should say which parts still await implementation.

#### Keep the overview current

- Edit the affected diagram and explanation in place when the implementation changes. Check names and directions against project references, entry points and tests. Link to the relevant source, contracts and architecture decision records.
- Move detailed subsystem views into linked pages under `docs/architecture/` when the overview becomes hard to scan. Link back to the overview. Each page should answer a distinct design question.
- Record dated deliveries, test totals, commit identifiers and release work in the existing development history or implementation log. Use `docs/DEVELOPMENT_HISTORY.md` if no activity record exists. Keep detailed measurements and qualification receipts in their original reports. Keep open proposals in the request registry or roadmap.
- When separating a mixed document, preserve the original evidence and its provenance. Retain important anchors or repair inbound links. Identify historical material clearly and carry current constraints into the new design view.
- Before review, render each changed diagram, inspect labels and contrast at narrow widths, and check links, anchors and captions. Automate structural checks where practical. Review clarity and accuracy without diagram quotas or word limits.

**Reusable contributor rule**

> Update architecture when the design changes. Illustrate the implemented path, link the evidence, and put activity in the project history. Preserve unresolved limitations. Keep the same rule in contributor instructions and automated maintenance prompts.

### Adoption and Verification

During adoption, reconcile project AGENTS.md files, documentation companions and automation prompts with this rule. Kit installation preserves project-owned instructions, so copying the guide alone does not repair conflicting local prompts. Existing projects adopt an explicit kit version through their normal reviewed upgrade process.

Mechanical checks cover kit integrity, links, headings and renderer wiring. Human review assesses document purpose, navigation, duplication and clarity; hashes do not establish readability. Do not add arbitrary document-size gates or reject legitimate dated release notes. Visual renderer acceptance remains separate from static verification.

## Standard Header

Use a centered logo, document title, and one-line purpose. Documents below the repository root use `../assets`; the root README uses `assets`.

```html
<div align="center">
  <img src="../assets/logos/fytala-logo-color-dark.svg" width="100" alt="Fytala [document purpose]">
  <br><br>
  <h1>[Document title]</h1>
  <p>[One-line purpose]</p>
</div>
```

Use the dark logo on light backgrounds and the light logo on dark backgrounds. Approved master logos live in [`assets/logos`](../assets/logos/README.md); avoid copying logos into document-specific folders.

## Canonical About FYTALA Section

Every FYTALA project `README.md` should include the following company statement immediately after the standard header banner, separated by a horizontal rule. Keep the text verbatim unless the FYTALA mission statement changes.

```markdown
---

## About FYTALA

**FYTALA — Feeling Young, Thriving, Active, Learning Always** — is a personal initiative founded after retirement, driven by the belief that curiosity, enthusiasm, and learning have no age limit.

It is about staying engaged, exploring new ideas, and sharing the excitement of technology and innovation with others. A special ambition of FYTALA is to spark that enthusiasm in young people and encourage them to discover how fascinating technology can be—not just by talking about technology, but by making it visible, tangible, surprising, and fun.

My dream captures that ambition perfectly: **to walk into a classroom one day, side by side with a humanoid robot, and make my enthusiasm for technology and innovation contagious.**

If that experience inspires even a few young minds to start asking questions, experimenting, building, programming, or imagining what might be possible, FYTALA has achieved something worthwhile.

Technology, after all, is not just about machines, electronics, or software. It is about curiosity, creativity, and turning ideas into reality. FYTALA therefore takes a deliberately broad perspective, embracing software, electronics, engineering, science, artificial intelligence, robotics, and whatever comes next.

> Experimenting matters.
>
> Making mistakes matters.
>
> Understanding *why* something works matters even more.

Every project is an opportunity to learn something new and, hopefully, to help someone else learn as well.

The cable-stayed bridge in the FYTALA logo represents that philosophy. A bridge connects places, but it can also connect people, ideas, generations, and fields of knowledge. Its strength comes from many individual elements working together—much like technology itself.

FYTALA wants to help build those bridges: between experience and youthful curiosity, theory and practice, and imagination and real-world creation. It encourages looking beyond the obvious, asking questions, taking things apart, and building them again in new ways.

Above all, FYTALA is about keeping the desire to discover alive—and passing that desire on to the next generation.

> Because we never have to stop being curious.
>
> We never have to stop creating.
>
> And we are never too old—or too young—to learn something new.

---

## About PRIME
```

Replace `## About PRIME` with the project-specific about section that follows the FYTALA statement.

## Brand Tokens

| Role | Color | Typical use |
|---|---|---|
| Primary text | `#2F4F4F` ![Dark slate gray swatch](../assets/images/brand-swatches/dark-slate-gray.svg) | Labels and body text |
| Secondary text | `#556B2F` ![Dark olive green swatch](../assets/images/brand-swatches/dark-olive-green.svg) | Titles and strong borders |
| Primary surface | `#F0FFF0` ![Honeydew swatch](../assets/images/brand-swatches/honeydew.svg) | Current Prime components |
| Secondary surface | `#E8F4EE` ![Mint cream swatch](../assets/images/brand-swatches/mint-cream.svg) | Fytala.Platform components and groups |
| Structural accent | `#5178A8` ![Steel blue swatch](../assets/images/brand-swatches/steel-blue.svg) | Connectors and external boundaries |
| Teal accent | `#518D8F` ![Teal swatch](../assets/images/brand-swatches/teal.svg) | Current-component borders |
| Success accent | `#98D481` ![Light green swatch](../assets/images/brand-swatches/light-green.svg) | Successful or completed states |
| Planned surface | `#FDF2CF` ![Light cream swatch](../assets/images/brand-swatches/light-cream.svg) | Proposed or future components |

The complete reusable tokens are in [`fytala-brand.css`](../assets/css/fytala-brand.css). Markdown/HTML and PDF renderers can additionally use [`fytala-markdown.css`](../assets/css/fytala-markdown.css) and the files under `assets/css`.

The [FYTALA Documentation Kit](../docs-kit/README.md) versions the canonical renderer contract. Repositories record the adopted version in `.fytala-docs.json`; `docs-kit/manifest.json` lists required assets, destinations, SHA-256 integrity values, and portable workspace settings. `DocumentationStyleChecker` reports contract drift as advisory warnings during rollout. Validate upgrades with the [renderer test](DOCUMENTATION_RENDERER_TEST.md) before enabling blocking enforcement.

Markdown table headers pair the logo's dark slate (`#2F4F4F`) with its light mint (`#E8F4EE`) for consistent, high-contrast labels. Links and inline code in a header inherit the same light foreground instead of reverting to renderer defaults.

## Mermaid Diagrams

Diagrams should explain a relationship, boundary, or sequence that would otherwise require substantial prose. Keep the accompanying text because diagrams are a visual aid rather than the sole architectural record.

Use these semantic styles consistently:

```mermaid
flowchart LR
    Current["Current Prime component"]
    Platform["Fytala.Platform package"]
    External["External system"]
    Planned["Planned component"]

    Current --> Platform
    Platform --> External
    Current -. future .-> Planned

    classDef current fill:#F0FFF0,stroke:#518D8F,color:#2F4F4F,stroke-width:2px
    classDef platform fill:#E8F4EE,stroke:#5178A8,color:#2F4F4F
    classDef external fill:#FFFFFF,stroke:#293F5F,color:#2F4F4F
    classDef planned fill:#FDF2CF,stroke:#556B2F,color:#2F4F4F,stroke-dasharray:5 5

    class Current current
    class Platform platform
    class External external
    class Planned planned
```

For controlled HTML or PDF rendering, [`mermaid-theme-config.js`](../assets/css/mermaid-theme-config.js) supplies the full shared theme. Embed essential `classDef` declarations in source diagrams because repository Markdown renderers do not automatically load project JavaScript or CSS.

### Diagram conventions

- Use solid arrows for active dependencies or calls and dashed arrows for planned or optional relationships.
- Label boundaries and non-obvious connectors.
- Distinguish current, platform, external, and planned elements by both color and border treatment.
- Keep node labels short; explain qualifications in adjacent prose.
- Give referenceable diagrams a stable semantic anchor, such as `<a id="architecture-provider-routing"></a>`.
- Add a concise caption immediately after each referenceable diagram using the `fytala-figure-caption` class.
- Use semantic names in indexes and links; avoid fragile sequential labels such as “Figure 1.”
- Prefer left-to-right flows for processes and bottom-to-top flows for dependency tiers.

The shared Markdown stylesheet gives Mermaid diagrams a clean white canvas, plus a thin teal border, an 8px corner radius, and a restrained shadow. The neutral canvas keeps the page quiet while semantic node and group fills carry the diagram's meaning. Opt-in `.fytala-figure` containers also retain their white surface. Captions remain in the Fytala type family but use italic text, structural blue, and a stronger upright label to distinguish them without relying on color alone. Do not frame logos, icons, token swatches, or other decorative images.

The repository uses the same canonical stylesheet through three renderer-specific integration points:

| Renderer | Configuration | Notes |
|---|---|---|
| VS Code built-in preview | `.vscode/settings.json` → `markdown.styles` | Reload an open preview after style changes. |
| Markdown Preview Enhanced | `.crossnote/style.less` and `.crossnote/config.js` | Imports the canonical CSS, repeats preview-critical overrides so imported-file changes invalidate its style cache, and supplies Mermaid theme variables directly to the renderer. |
| Markdown PDF | `.vscode/settings.json` → `markdown-pdf.styles` | Uses the extension's platform-specific browser resolution and download behavior. |

Machine-specific browser paths belong in VS Code user settings rather than the shared workspace configuration. GitHub preserves the anchors, index links, caption text, portable Mermaid classes, and local images but does not load repository CSS.

## Accessibility and Portability

- Every image must have meaningful `alt` text; do not use filenames as descriptions.
- Do not communicate status through color alone.
- Maintain readable contrast and avoid text smaller than the surrounding document.
- Use repository-relative asset paths and verify that referenced assets exist.
- Avoid layout-critical inline CSS because Markdown renderers support different HTML subsets.
- Keep headings and prose meaningful when HTML and Mermaid rendering are unavailable.

## Hygiene Enforcement

`DocumentationBrandingChecker` examines changed canonical documents and emits advisory warnings when an approved logo or meaningful Fytala alt text is missing. The rule intentionally starts as advisory so existing workflows remain stable while the branding contract matures.

Broken assets and inaccessible content may become blocking rules after the conventions have been adopted across FYTALA repositories and false positives have been addressed.

---

*Last updated: 2026-11-16*
