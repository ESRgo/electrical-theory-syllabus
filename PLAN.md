# Electrical Theory Syllabus — Initial Implementation Plan

This document is a **proposed** practical plan for implementing the [electrical-theory-syllabus](README.md) repository as a deliverable course package. Work described here is **proposed** unless explicitly marked as already present in the baseline below.

**Scope of this plan:** Derived from `README.md` only. The [CI workflow](https://github.com/ESRgo/electrical-theory-syllabus/pull/1) and [course outline](https://github.com/ESRgo/electrical-theory-syllabus/pull/2) have separate pull requests pending review.

---

## Baseline (accurate as of README)

The repository’s stated purpose is a **practical syllabus** on core electrical theory: math and history through formulas, circuits, and field applications, with explanations paired with workbooks, practice questions, and hands-on labs.

### Pedagogical arc (from README)

1. Tools: scientific calculators and algebra for formulas
2. Fundamental quantities: voltage, current, resistance
3. Core laws: Ohm’s Law, power (Watt’s Law), KCL, KVL
4. Circuits: series, parallel, combination
5. AC theory: capacitance/reactance, inductance/reactance, impedance, power factor
6. Field application: troubleshoot, size conductors/equipment, safe work practices

### Topic inventory (units for implementation mapping)

| Group | Topics (each candidate for workbook / questions / lab) |
|-------|----------------------------------------------------------|
| Foundations | History of Electricity; Scientific Calculators; Algebra & Formulas |
| Fundamental Quantities | Voltage; Current; Resistance |
| Core Laws | Ohm’s Law; Power Formula; KCL; KVL |
| Circuits | Series; Parallel; Combination |
| AC Theory | Capacitance & Xc; Inductance & XL; Impedance; Power Factor |
| Applying It in the Field | Integrated field application (cross-cutting) |

### Learning material types (from README)

- Workbooks (guided problems per topic)
- Practice questions (understanding checks)
- Labs (build and measure circuits)

### Baseline gaps (inferred from README only)

- No file layout, versioning scheme, assessment rubric, static site, CI jobs, or media assets are described in `README.md`.
- Repository automation and outline PRs may exist in the worktree but are **out of scope for this baseline** until reviewed and merged on their own tracks.

---

## Roles and handoff points

| Role | Responsibility | Handoff triggers |
|------|----------------|------------------|
| **Implementation contributor** | Builds proposed phases below; opens PRs; documents how to run checks locally. | PR ready for review; acceptance criteria checklist attached in PR description. |
| **Instructor review** | Pedagogy, accuracy of theory, lab safety wording, assessment fairness, alignment with topic list and learning arc. | After each **content-complete** phase (Phases 2–4); before tagging a syllabus version; before publishing WebM scripts/finals. |
| **Repo maintainer** | Merge policy, GitHub Actions secrets (if any), Vercel project linking, media provider access, release tags, preview URL communication. | After Phase 1 (scaffolding merges); when enabling Vercel (Phase 5); when uploading WebM assets (Phase 6); when cutting version tags (Phase 2). |

**Instructor review gate (minimum):** Content PRs that add or change unit assessments, lab steps, or graded criteria require explicit instructor sign-off (comment or label per repo convention) before merge to the default branch.

**Maintainer gate (minimum):** Configuration that affects previews, Actions, or release tags requires maintainer approval.

---

## Phased deliverables (proposed)

### Phase 0 — Alignment (no code required)

**Goal:** Confirm unit boundaries match the README topic inventory and that “Applying It in the Field” is scoped (capstone vs. distributed exercises).

**Deliverables (proposed):**

- Unit ↔ topic mapping table (maintainer + instructor).
- Decision record: semver for syllabus content vs. site skin version (see Phase 3).

**Acceptance criteria:**

- [ ] Every README bullet maps to exactly one primary unit ID (field application may span multiple units with a documented capstone rule).
- [ ] Instructor confirms topic list is complete for v0.1 scope.

**Handoff:** Instructor review → Maintainer records mapping in repo docs (e.g. `docs/unit-map.md` in a later PR).

---

### Phase 1 — Repository scaffolding and quality bar

**Goal:** Predictable layout, shared assets, and automated checks that do not require deployment secrets for basic CI.

**Deliverables (proposed):**

- Directory convention, for example:
  - `content/units/<unit-id>/` — source for readings, workbook, questions, lab
  - `content/assessments/` — cross-unit or capstone instruments
  - `assets/` — shared styles and behavior
  - `index.html` — syllabus entry point
  - `docs/` — versioning and contributor notes
- Root contributor instructions: how to run local validation scripts.
- **GitHub Actions** workflow(s) on pull request and push to default branch.

**GitHub Actions checks (proposed minimum):**

| Check | Intent |
|-------|--------|
| Link / path validation | Internal links and referenced asset paths resolve. |
| HTML validation | `index.html` (and any included templates) meet basic structural checks (e.g. `html-validate` or equivalent). |
| Markdown lint | Consistent headings and lists where markdown exists. |
| Syllabus manifest | Machine-readable manifest (JSON or YAML) lists all units and matches README inventory count. |

**Acceptance criteria:**

- [ ] CI runs on PR without maintainer-only secrets (or skips optional jobs clearly labeled).
- [ ] Failing check blocks merge per branch protection (**maintainer** enables protection when ready).
- [ ] Local command documented reproduces CI checks within one documented step.

**Handoff:** Maintainer merges scaffolding PR and configures branch protection → Contributor proceeds to Phase 2.

**Note:** If a separate **CI PR** is open, **proposed** Phase 1 workflows should be reconciled with that PR during review rather than duplicated.

---

### Phase 2 — Versioning the syllabus

**Goal:** Traceable releases for instructors and learners.

**Deliverables (proposed):**

- `SYLLABUS_VERSION` or `content/syllabus-version.json` with fields, e.g. `major.minor.patch`, ISO date, changelog pointer.
- `CHANGELOG.md` with Keep a Changelog-style sections.
- Git tag policy: `syllabus-vX.Y.Z` on maintainer-approved releases.
- Manifest includes `syllabusVersion` and per-unit `revision` hashes or dates.

**Acceptance criteria:**

- [ ] Bumping version updates manifest, changelog, and tag instructions in one documented procedure.
- [ ] CI fails if manifest version disagrees with `SYLLABUS_VERSION` file (or single source of truth enforced).
- [ ] README or `docs/versioning.md` explains when to bump major vs. minor vs. patch (content-breaking vs. additive vs. fixes).
- [ ] **Instructor** acknowledges changelog entry for any assessment-affecting release.

**Handoff:** Maintainer creates first tag `syllabus-v0.1.0` after instructor sign-off on scope.

---

### Phase 3 — Accessible `index.html` with shared CSS/JS

**Goal:** One stable entry page listing all units, suitable for keyboard and screen-reader users, styled consistently.

**Deliverables (proposed):**

- `index.html`: semantic landmarks (`header`, `nav`, `main`, `footer`), heading hierarchy matching course groups, links to each unit page or anchor.
- `assets/syllabus.css`: contrast-friendly palette, focus styles, readable line length, reduced-motion respect (`prefers-reduced-motion`).
- `assets/syllabus.js`: progressive enhancement only (e.g. nav toggle if used); no requirement for JS to access core content.
- Per-unit stubs or generated pages linked from index (depth per Phase 4).

**Accessibility acceptance criteria (testable):**

- [ ] Page has unique `<title>` and one `<h1>`.
- [ ] All interactive controls are keyboard operable; visible focus indicator on links/buttons.
- [ ] Images (if any) have alt text; decorative images use empty alt.
- [ ] Color contrast meets WCAG 2.2 Level AA for body text and links (automated scan in CI optional; manual spot-check required before release).
- [ ] HTML validate job passes on `index.html`.
- [ ] With JS disabled, full unit list and descriptions remain available.

**Handoff:** Instructor review of wording on index summaries → Maintainer approves merge → Phase 4 content fills unit pages.

---

### Phase 4 — Assessing all units

**Goal:** Every mapped unit has observable learning checks aligned with workbooks, questions, and labs.

**Deliverables (proposed):**

- Per unit under `content/units/<unit-id>/`:
  - `workbook.md` (or equivalent)
  - `practice-questions.md` with answer key in `instructor/` or separate gated doc per repo policy
  - `lab.md` with materials, steps, and measurement expectations
  - `assessment.yaml` — machine-readable rubric: objectives, point weights, minimum pass threshold for self-check vs. formal (document which is which).
- Capstone or field-application instrument linking multiple units (README “Applying It in the Field”).
- `content/assessments/manifest.json` listing all units with `assessmentStatus: complete|draft`.

**Testable acceptance criteria:**

- [ ] Manifest lists the same unit count as Phase 0 mapping (foundations through AC, plus field application rule).
- [ ] Each unit has ≥3 practice questions with documented correct answers (instructor-accessible).
- [ ] Each unit has ≥1 lab with explicit safety “stop and review” step (**instructor** validates wording).
- [ ] Each unit has an `assessment.yaml` with ≥2 measurable outcomes and a scoring method.
- [ ] CI job validates all `assessment.yaml` files against a JSON Schema committed in `docs/schemas/`.
- [ ] Random or hash spot-check script verifies no unit ID in mapping is missing from assessments manifest.
- [ ] **Instructor** sign-off recorded for assessment keys and lab safety text.

**Handoff:** Instructor review (full packet) → Maintainer merge → bump minor syllabus version if assessments changed (Phase 2).

**Note:** A separate **course outline PR**, if open, should be reconciled with this structure during review (outline vs. on-disk unit IDs); this plan does not assert outline PR content.

---

### Phase 5 — Vercel preview (after project linking)

**Goal:** Shareable preview deployments for PRs once the maintainer links the repository to Vercel.

**Prerequisites (maintainer, outside this plan):** Vercel project created and linked to the GitHub repo; preview deployments enabled for PRs. No deployment credentials are assumed in contributor docs—only “configured by maintainer.”

**Deliverables (proposed):**

- `vercel.json` (or framework defaults) pointing build output to static `site/` (or documented build step that copies `site/` + `assets/` + generated unit HTML).
- PR template line: preview URL expectation when Vercel bot comments.
- Optional GitHub Actions job: **skip** or **comment-only** if Vercel handles previews (avoid duplicate deploy logic).

**Acceptance criteria:**

- [ ] Merged default branch deploys to production URL (maintainer verifies).
- [ ] Open PR receives a Vercel preview link within one maintainer-defined SLA (e.g. 10 minutes) after bot integration.
- [ ] Preview serves `index.html`, shared CSS/JS with correct cache headers for static assets.
- [ ] Accessibility smoke test (manual): keyboard navigation on preview URL before release tag.

**Handoff:** Maintainer confirms linking and posts production + preview policy in `docs/deployment.md` → Instructor optionally reviews production wording once before public announcement.

---

### Phase 6 — Three short WebM assets (after provider access)

**Goal:** Lightweight video supplements; not a substitute for workbooks/labs.

**Prerequisites (maintainer):** Media hosting or CDN access (provider TBD); no credentials in repo.

**Deliverables (proposed):**

| Asset ID | Suggested focus | Max duration (proposed) |
|----------|-----------------|-------------------------|
| `webm-01-foundations` | Calculator + notation + rearranging formulas | 3–5 min |
| `webm-02-dc-circuits` | Series/parallel reduction concept demo | 3–5 min |
| `webm-03-ac-basics` | Impedance and power factor intuition (no live utility work) | 3–5 min |

- Files under `assets/video/` or URLs in `content/media-manifest.json` (preferred if binaries are large).
- Captions: WebVTT per asset (`assets/video/captions/<id>.vtt`).
- `index.html` links with text alternative (summary paragraph) if video unavailable.

**Acceptance criteria:**

- [ ] Exactly three WebM files (or three manifest entries) match IDs above.
- [ ] Each file ≤ agreed size budget (maintainer sets, e.g. 15 MB) and plays in Chrome and Firefox latest.
- [ ] Each has captions file; instructor reviews caption accuracy.
- [ ] `media-manifest.json` validated in CI (schema + MIME type `video/webm`).
- [ ] Pages remain usable with autoplay disabled and without sound (captions + summary).

**Handoff:** Instructor reviews scripts and captions → Maintainer uploads or enables LFS/CDN → Contributor wires manifest and index links.

---

## Cross-phase acceptance summary

| Capability | Phase | Primary verifier |
|------------|-------|------------------|
| All README topics mapped and assessable | 0, 4 | Instructor |
| Syllabus semver + changelog + tag | 2 | Maintainer |
| Accessible index + shared CSS/JS | 3 | Contributor + instructor (copy) |
| GitHub Actions quality gates | 1, 2, 4 | Maintainer (branch protection) |
| Vercel preview | 5 | Maintainer |
| Three WebM + captions | 6 | Instructor |

---

## Suggested implementation order

```mermaid
flowchart LR
  P0[Phase 0 Alignment] --> P1[Phase 1 Scaffolding + CI]
  P1 --> P2[Phase 2 Versioning]
  P1 --> P3[Phase 3 index.html]
  P2 --> P4[Phase 4 Assessments]
  P3 --> P4
  P4 --> P5[Phase 5 Vercel]
  P4 --> P6[Phase 6 WebM]
  P5 --> P6
```

Phases 5 and 6 can proceed in parallel after Phase 4 content is stable enough for meaningful previews and script alignment.

---

## Risks and dependencies (proposed)

- **Pending CI PR:** Duplicate or conflicting workflows if Phase 1 merges before reconciliation; **maintainer** should coordinate a single CI source of truth.
- **Pending course outline PR:** Unit IDs or sequencing may shift; Phase 0 mapping should be updated before locking assessment schema.
- **Large binaries:** WebM in git may require Git LFS or external hosting—**maintainer** decides; CI validates manifest regardless.
- **Assessment security:** Answer keys should not ship in public learner bundles if the repo is public; document split in Phase 4.

---

## Document status

| Item | Status |
|------|--------|
| This `PLAN.md` | **Proposed** initial implementation plan |
| README baseline | **Current** scope reference |
| CI / course outline PRs | **Separate**; pending review |
| Accreditation / regulatory / credentials | **Not addressed** |

*Publication, commit, and push of this plan are out of scope for the authoring step; downstream automation may handle publication.*
