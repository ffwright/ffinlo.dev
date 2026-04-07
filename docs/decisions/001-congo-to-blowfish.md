# Decision: Switch Hugo theme from Congo to Blowfish

**Date:** 2026-04-05
**Status:** Accepted

## Context

Building ffinlo.dev as a Hugo static site. Originally chose the Congo theme (https://github.com/jpanther/congo) for:
- Flexible homepage layouts (profile/hero) suitable for portfolio + blog
- Tailwind CSS for easy customisation
- Rich shortcodes (charts, diagrams, buttons)
- Clean, minimal aesthetic that matched the dark/terminal tone I wanted

## Problem

After installing Congo v2.13.0 via Hugo modules and copying the theme config files, `hugo server` failed with:

```
can't evaluate field Author in type *page.siteWrapper
```

Hugo v0.160.0 (released 2026-04-04, installed via Homebrew same day) removed the `.Site.Author` accessor. Congo's `warnings.html` partial references `.Author` on line 10 — ironically, the code that breaks *is itself a deprecation warning about the Author field*.

## Investigation

- **Issue exists:** jpanther/congo#1149 (opened 2026-03-11)
- **Fix exists:** jpanther/congo#1150 — a 3-line deletion, approved by a maintainer, but unmerged for 3+ weeks
- **Congo maintenance:** last release v2.13.0 on 2026-01-20, last commit 2026-03-08. Not dead, but pace has slowed
- **Other themes tested:** PaperMod, Blowfish, and Docsy all work with Hugo 0.160 out of the box

## Options considered

1. **Stay on Congo, apply local patch** — override `layouts/_partials/functions/warnings.html`, delete the 3 offending lines. Trivial fix, but ties us to a theme with slowing maintenance and means carrying a local override indefinitely.

2. **Switch to Blowfish** — a fork of Congo (by Nuno Coracao, since 2022). Same config structure due to shared ancestry. More active: 3 releases in March 2026, ~2,700 GitHub stars vs Congo's ~1,600, Hugo 0.160 supported in v2.101.0. Adds features (article series, multiple authors, zen mode, more shortcodes) without losing anything Congo had.

3. **Switch to PaperMod** — simpler, very popular, but fewer homepage layout options and no Tailwind. Would lose the portfolio-oriented flexibility that was the original reason for choosing Congo.

## Decision

Switch to Blowfish. The reasoning:

- **Zero-friction start**: works with current Hugo version, no patches needed
- **Superset of Congo**: same Tailwind foundation, same config pattern, more features
- **Active maintenance**: responsive to Hugo breaking changes, frequent releases
- **Low switching cost**: no content written yet, config structure is similar enough to migrate easily
- **Same aesthetic range**: supports the dark/minimal look we want

Congo's simplicity was appealing, but a theme that doesn't build on the current Hugo version isn't simple — it's broken. The 3-line fix is easy, but choosing a more actively maintained fork with the same DNA is the better long-term bet.

## Consequences

- Need to replace Congo module dependency with Blowfish in `go.mod` and `config/_default/module.toml`
- Need to re-copy config files from Blowfish's defaults (structure is similar but params differ)
- Blowfish has more config surface area — will need to be deliberate about not over-customising early
