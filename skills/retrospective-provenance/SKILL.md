---
name: retrospective-provenance
description: Use when analyzing how a codebase was built, which skills/plugins/tools contributed, what their ecosystem origin is, or when conducting a development retrospective - traces provenance through git history, dependency manifests, plugin artifacts, and commit patterns
---

# Retrospective Provenance Analysis

Trace *how* a codebase was built — which skills, plugins, tools, and ecosystems contributed — and assess their effectiveness with evidence, not opinion.

**Core principle:** Every claim must point to a specific commit, file, or artifact. If you can't cite it, don't assert it.

## When to Use

- User asks "what tools/skills helped build this?"
- User wants a development retrospective or post-mortem
- User asks about plugin/skill effectiveness
- User wants to understand ecosystem dependencies or vendor lock-in
- Onboarding someone who needs to understand how the project was developed

## When NOT to Use

- Code quality review (use superpowers:requesting-code-review)
- Debugging a specific issue (use superpowers:systematic-debugging)
- Planning future work (use superpowers:writing-plans)

## The Five-Layer Analysis

A complete retrospective requires ALL five layers. Skipping any layer produces an incomplete picture.

```dot
digraph layers {
  rankdir=LR;
  node [shape=box];
  "1. Forensics" -> "2. Provenance" -> "3. Timeline" -> "4. Effectiveness" -> "5. Gap Analysis";
}
```

### Layer 1: Forensics (What exists)

Gather raw data from multiple sources. Do NOT interpret yet.

**Required commands:**
```bash
# Commit history with authors, dates, full messages
git log --all --format="%H|%s|%ae|%aI"

# Two-author vs solo project
git log --all --format="%ae" | sort | uniq -c | sort -rn

# Dependency manifest
cat package.json  # or Cargo.toml, go.mod, requirements.txt

# Plugin/skill artifacts
find . -path './.claude/*' -o -path './docs/superpowers/*' -o -path './docs/prd/*' | head -50
ls .claude/ 2>/dev/null
cat .claude/settings.json 2>/dev/null

# Framework config files
cat components.json vercel.json next.config.* tsconfig.json 2>/dev/null

# Project structure
find src -type f -name '*.ts' -o -name '*.tsx' | sort
find . -name '*.test.*' -o -name '*.spec.*' | wc -l
```

**What you're looking for:**
- Commit message prefixes that signal skill usage (`refine(cycle-N)`, `docs: add ... design spec`, `docs: add ... implementation plan`)
- `docs/superpowers/` directory = Superpowers brainstorming/planning was used
- `docs/prd/` directory = PRD plugin was used
- `.claude/settings.json` with `enabledPlugins` = community plugins active
- `Co-Authored-By` trailers = explicit AI attribution (check all three: `git log --all | grep "Co-Authored-By"`)
- Multiple commit authors = collaborative or agent-assisted development
- **Multi-agent attribution:** If multiple email addresses commit, check Co-Authored-By trailers per author. An author with 100% Co-Authored-By trailers is likely an autonomous agent. An author with mixed trailers is human-assisted. Report what you find factually — do not speculate on human vs agent without evidence.

### Layer 2: Provenance Classification (Where things came from)

Classify every dependency and tool by ecosystem origin. This is NOT "just list npm packages." Group by the *ecosystem that owns and maintains* the component.

**Classification categories:**

| Category | Examples | Signal |
|----------|----------|--------|
| **Platform vendor** | Next.js, Vercel Blob, Vercel Deploy, shadcn/ui | `@vercel/*`, `next`, framework configs |
| **AI provider (direct)** | @anthropic-ai/sdk, @openai/sdk | Direct API SDK, not routed through gateway |
| **AI provider (gateway)** | AI SDK + AI Gateway, `@ai-sdk/*` | Provider-agnostic, OIDC auth |
| **Agent skills (LFA/Superpowers)** | superpowers:brainstorming, prd:explore | `docs/superpowers/`, `docs/prd/`, plan artifacts |
| **Agent plugins (community)** | website@ai-advanced-futures, custom plugins | `.claude/settings.json` enabledPlugins |
| **OSS ecosystem** | Prisma, Zod, Playwright, Vitest | npm packages with no vendor affiliation |

**Common mistake:** Treating all npm packages as the same category. `@vercel/blob` is Vercel ecosystem. `zod` is community OSS. They have different vendor risk, support models, and lock-in profiles.

**Common mistake:** Missing skill artifacts entirely. The `docs/superpowers/` directory contains design specs and implementation plans that are EVIDENCE of skill usage. If you only look at `package.json`, you will miss the most impactful tools.

### Layer 3: Timeline Reconstruction (When and in what order)

Map commits to a timeline and correlate with skill/plugin usage phases.

**What to extract:**
- Date ranges of major development phases
- Commit velocity per phase (commits/day)
- When skills were first used (did planning happen before or after implementation?)
- Test-before-code vs code-before-test ordering (compare timestamps)

**Critical check — test ordering:**
```bash
# Look for implementation then test commits on the same day
# If feat: comes before test: on the same date, TDD was NOT used
git log --all --format="%aI|%s" | sort | grep -E "feat:|test:" | head -30
```

**Critical check — planning phase:**
```bash
# Were design/plan docs committed BEFORE implementation?
git log --all --format="%aI|%s" | grep -iE "docs:|spec:|plan:|design:" | sort
```

If implementation commits precede planning docs, the project was built *then* documented, not designed *then* built. This is a key finding.

### Layer 4: Effectiveness Scoring (Did it work?)

Score each skill/tool using EVIDENCE, not intuition. Every rating must cite specific commits, files, or measurable outcomes.

**Scoring criteria:**

| Score | Definition | Evidence Required |
|-------|-----------|-------------------|
| **High** | Directly produced a measurable outcome | Cite the outcome: accuracy target met, deliverable shipped, bug class prevented |
| **Medium** | Improved quality or velocity but outcome is indirect | Cite the artifact and what it influenced |
| **Low** | Used but minimal measurable impact | Cite what was produced and why impact was limited |
| **Not used** | Available but not invoked | Cite what it would have caught and evidence it was needed |

**Do NOT:**
- Rate something "HIGH" because it's a popular tool
- Rate something "LOW" because you personally wouldn't use it
- Rate without citing a specific commit, file, or test result

**Do:**
- Correlate skill usage with quality signals (test coverage, bug-fix commits, accuracy)
- Check if planned features had fewer bugs than unplanned features
- Count fix/bug commits per phase to measure quality impact

### Layer 5: Gap Analysis (What should have been used)

Identify skills and tools that were AVAILABLE but NOT used, where evidence suggests they would have helped.

**How to find gaps:**

1. **Check installed plugins:** `cat .claude/settings.json` — what's enabled?
2. **Check available skills:** List all skills in the agent's plugin ecosystem
3. **Match gaps to evidence:**
   - Tests written after code? Gap: `superpowers:test-driven-development`
   - Bugs found post-deploy? Gap: `superpowers:verification-before-completion`
   - No design doc for a feature? Gap: `superpowers:brainstorming`
   - No CLAUDE.md? Gap: project context is lost between sessions

**Common mistake:** Suggesting tools that aren't relevant to the project's actual constraints. Don't suggest "add Sentry" for a Phase 1 prototype. Don't suggest "use Pinecone" for a project with no vector search needs. Match recommendations to the project's actual scope and phase.

**Common mistake:** Not checking what skills actually exist in the ecosystem. Before recommending "they should have used X," verify X is an actual available skill.

## Output Format

Produce a self-contained HTML document (not markdown) with:

1. **Hero stats** — Line count, test count, commit count, date range, key metrics
2. **Provenance table** — Every dependency classified by ecosystem with impact rating
3. **Timeline** — Visual chronology showing when skills/phases occurred
4. **Effectiveness scorecard** — Each skill/tool with evidence-backed rating
5. **What worked / What to improve / Recommendations** — Actionable findings
6. **Provenance summary** — Ecosystem share breakdown

Generate a PDF version alongside the HTML for offline sharing.

**Why HTML not markdown:** Retrospectives are consumed by executives and cross-functional teams. Tables, color-coding, and visual hierarchy matter for comprehension. Markdown renders differently everywhere. HTML is self-contained and visually consistent.

## Red Flags — You're Doing It Wrong

- **Listing dependencies without classifying ecosystem origin** — That's `package.json`, not analysis
- **Saying "inferred but not proven"** — Run `git log --format="%ae"`, check for Co-Authored-By, look at `.claude/` — the evidence exists or it doesn't
- **Rating effectiveness without citing evidence** — "HIGH IMPACT" means nothing without a commit SHA or test result
- **Missing the docs/ directory** — Skill artifacts (specs, plans, PRDs) live here, not in package.json
- **Suggesting tools without checking project constraints** — Phase 1 scope, timeline, team size all matter
- **Producing text instead of a visual deliverable** — A retrospective that can't be shared defeats its purpose

## Quick Reference

| Analysis Step | Key Command/Location | What You're Looking For |
|---------------|---------------------|------------------------|
| Commit forensics | `git log --all --format="%H\|%s\|%ae\|%aI"` | Authors, dates, message patterns |
| Dependencies | `package.json`, `Cargo.toml`, `go.mod` | Library versions, ecosystem affiliation |
| Skill artifacts | `docs/superpowers/`, `docs/prd/`, `.claude/` | Design specs, plans, plugin configs |
| Test ordering | Compare `feat:` and `test:` timestamps | TDD compliance |
| Plugin usage | `.claude/settings.json` `enabledPlugins` | Community plugins active |
| Framework config | `components.json`, `vercel.json`, `next.config.*` | Platform choices, shadcn style, deploy config |
| Code volume | `find src -name '*.ts' \| wc -l` | Scale of implementation |
| Test volume | `find . -name '*.test.*' \| wc -l` | Coverage signal |
