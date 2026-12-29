# Contributing

Thank you for improving **Overdamped Motion**.

## Principles

1. **Physical consistency**: any new parameter must satisfy `ζ ≥ 1` (or bezier `y ∈ 0..1`). Never add a bounce preset "for variety".
2. **Alignment first**: motion must land on the grid and never shift neighbouring geometry.
3. **Framework-agnostic**: do not add Vue / React / uni-app API summaries. Express guidance in CSS / Web Animations concepts and physical parameters; framework facts come from the repository's dependency version and official docs.
4. **Independent**: no hard dependency on any other skill repository; cross-links only.
5. **Confirmation-based**: changes to M1–M5 or the closed parameter table must state their impact explicitly in the PR.

## Suggested workflow

1. Fork / branch
2. Make small changes and explain "why"
3. If adding a recipe: include a before/after pair and the frame-by-frame verification result
4. If changing a parameter: state the damping ratio or bezier control points and confirm zero overshoot
5. Open a PR: problem, solution, whether it becomes a long-term rule

## What not to do

- Pasting an entire external skill or official framework documentation
- Adding spring presets with `ζ < 1` or bezier curves with `y > 1`
- Committing secrets, personal project paths, client data or PII
- Writing a single unverified experience directly into `references/`

Contributors and users are also bound by [DISCLAIMER.md](DISCLAIMER.md) and [LICENSE](LICENSE).
