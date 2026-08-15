# design-audit

**Most codebases have a design system. Nobody wrote it down.**

It exists in the sense that matters — there are colors that keep reappearing, a
spacing rhythm people copy, a Button everyone imports. It just isn't documented
anywhere, so every new feature re-derives it from whatever file the author happened
to open first, and the drift compounds.

`design-audit` scans the repo and writes down what's actually there. Not what should
be there.

---

## The distinction that makes this useful

Every "design system" tool wants to give you a *new* one — a token set, a component
library, a migration plan. That's a different job, and doing it first is backwards:
you can't decide what to change until you know what you have.

This skill is **observational**. It has one rule it will not break:

> If `#dddcd5` is what ships, `#dddcd5` is what the audit shows.

Not `#dcdcdc` rounded for tidiness. Not `var(--border)` substituted because it's
close enough. Not the shadcn-canonical version because that's what the repo "should"
be using. A pretty audit that doesn't match the product is a broken audit.

## Output

Two artifacts from a single analysis pass:

- **`design-system-audit.md`** — the written record. Six sections, every claim carrying
  a `file:line`. Good for PR diffs, grep, LLM context, async sharing.
- **`design-system-audit.html`** — a self-contained, Storybook-style site. Sticky TOC,
  color-swatch grids with usage counts, a component canvas per component recreated
  from the real source, and a gaps panel. Opens with `open design-system-audit.html`
  — no build step, no dependencies beyond system fonts.

The markdown is the source of truth; the HTML renders the same analysis data, so the
two can't disagree.

## The four principles

These override everything else. They're what keep the audit trustworthy.

**1. Purpose — audit, not design system.** It documents what the codebase does today.
It is not a style guide, not a canonical reference, not a blueprint for a rewrite.
Its job is to reflect reality back so *you* can decide what to do. Deciding is not
part of the job.

**2. Fidelity — faithful reproduction over idealized design.** Copy the real classes,
the real hex values, the real arbitrary `text-[13px]` bracket escapes. Two sub-rules
catch the subtle drifts:

- *Token references follow the code, not the value.* If a component hardcodes
  `#e1e4e8`, it's reported as a hardcoded hex — even when that hex happens to equal
  `--border`. The component isn't using the token, and that absence is itself a finding.
- *Translate class strings losslessly or flag the translation.* `h-9` → `height: 36px`.
  But `bg-primary/90` becomes `color-mix()`, never a hand-darkened hex — an
  alpha-composite and a darker color are not the same thing.

**3. Non-normalization — never unify conflicting values.** Three near-identical card
borders stay three distinct values. Don't collapse them, don't average them, don't
pick the one in the token file and call that the system. Render them side by side.
**The fragmentation is the finding.**

**4. No-inference — only report what the code shows.** No invented hover states, no
assumed Esc-to-close. Patterns the repo doesn't implement get labelled *"not found in
repo"* with the grep evidence that produced the negative result.

When something is referenced but can't be reconstructed with confidence, the audit
renders an **"insufficient evidence"** tile showing the exact failed query:

```
rg "FormMessage" src/ → 0 matches outside ui/form.tsx
```

A reader who re-runs that grep gets the same null result. Plausible-looking
inventions are the exact thing this rule exists to prevent.

## What it covers

**In scope** — tokens wherever they live (CSS custom properties, Tailwind config,
theme files, SCSS variables, TS token objects), components, recurring patterns (forms,
tables, filters, navigation, empty states), styling conventions including the ad-hoc
ones, and interaction states actually implemented.

**Out of scope** — prescribing new tokens, fixing inconsistencies, adding missing
variants, opining on taste.

The workflow runs in eight phases: orient on the stack, locate token sources,
inventory components, identify patterns, extract the styling system, catalog
interaction states, record observations and gaps, then write both artifacts.

## Anti-patterns it refuses

- **No "consider X" language.** "Consider extracting a shared Button" is prescriptive.
- **No invented names** for tokens, components, or categories the codebase doesn't use.
- **No migration plans.** No roadmaps, no phasing, no priority rankings.
- **No cross-project comparisons.** Not "this is similar to shadcn" — describe *this*
  repo on its own terms.
- **No taste judgments.** "The palette feels dated" is out of bounds. "The palette was
  last updated in 2021 per git blame" is a fact, and fine.
- **No hallucinated citations.** Every `file:line` must be real.

## When the repo has almost no design system

No central tokens, inline Tailwind everywhere, ad-hoc patterns. That's a valid finding,
not a reason to skip the audit — inventory what does exist, let the observations
section carry the weight, and state the maturity level plainly in the overview so the
reader isn't misled.

A 2-page honest audit beats a 10-page fabricated one.

## Install

```bash
git clone https://github.com/shaheershoaib/design-audit ~/.claude/skills/design-audit
```

Then ask for it by name — "audit the design system", "extract the design system",
"document the UI patterns" — or invoke `/design-audit`.

Requires `Read`, `Glob`, `Grep`, `Bash`, and `Write`.

## Related

For generating a *new* design language rather than documenting the existing one, that's
a different tool — this one only ever describes.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md) — free for noncommercial use: personal
projects, research, education, evaluation. Commercial use requires a separate
licence; open an issue to ask. Same terms as
[fanout](https://github.com/shaheershoaib/fanout) and
[system-explainer](https://github.com/shaheershoaib/system-explainer).
