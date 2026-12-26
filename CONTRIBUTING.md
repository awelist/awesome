# Contributing to Awesome Lists

Thank you for your interest in contributing! 🎉

This repository curates a directory of topic-specific Awesome Lists that meet shared governance, link-hygiene, and editorial quality standards.

> **Issue-First Workflow:** All new list submissions and updates go through **GitHub Issues**, not pull requests. If your submission is accepted, a maintainer will update the repository accordingly. (First-party `awelist` repos compile docs from `src/` using [`mdsc`](https://mdsclang.com) and [`loom`](https://loomcfg.com), though third-party lists are **not** required to use either tool.)

## What You Can Contribute

- **A new Awesome List** (first-party or third-party) under a new or existing category.
- **Updates to an existing entry** (e.g., description, category, or formatting corrections).
- **Suggestions** for improving categories, governance, or organization.

## Third-Party List Requirements

Before submitting a third-party Awesome List, make sure it meets the [External List Inclusion & Conformance Spec](EXTERNAL_LISTS.md):

1. **Conformance Badge:** Displays the `awelist` conformance badge near the top of `README.md` (you may also include Sindre Sorhus's `awesome` badge alongside it).
2. **Automated Link Checking:** Runs scheduled link validation covering both **dead links and redirects** (e.g., `lycheeverse/lychee-action@v2` with `lychee.toml`) and tracks failures so link rot is actively resolved.
3. **Clear Governance & Issue-First Submissions:** Includes a valid `awesome-lists.json`, a clear `CONTRIBUTING.md` with inclusion/exclusion criteria, and a structured Issue-first submission workflow (one resource per issue, canonical URL, and contributor disclosure).

*(Using `mdsc` and `loom` is optional for third-party repositories—flat Markdown and JSON files are completely fine.)*

## How to Submit

1. **Check for duplicates** to make sure the list is not already indexed.
2. **Open a GitHub Issue** in this repository with:
   - Repository URL (must be a public GitHub repository).
   - Proposed category (existing or new).
   - A concise, neutral description of the list's scope.
   - Confirmation that the list meets the conformance requirements above (badge, scheduled link checks, `awesome-lists.json`, and Issue-first contribution criteria).
3. **Wait for maintainer review.** Submissions are evaluated on editorial quality, maintenance, and conformance—not just link count.

## Checklist Before Opening an Issue

- [ ] The repository is public on GitHub and actively maintained.
- [ ] The list follows a clear structure with curated, high-quality entries (not a link dump).
- [ ] The `awelist` conformance badge is displayed near the top of `README.md`.
- [ ] Automated link checking for dead links and redirects is configured and active.
- [ ] `awesome-lists.json` is present and valid at the repository root.
- [ ] `CONTRIBUTING.md` clearly states scope, inclusion standards, and Issue-first submissions.
- [ ] Proposed description is factual, concise, and non-promotional.

## Ongoing Conformance

Listed repositories remain included as long as they continue to meet these standards. Lists that drop automated link checks, remove required governance files, or drift into unvetted link accumulation may be delisted until brought back into compliance.

Let’s build an outstanding, trustworthy directory of Awesome Lists together! 🙌
