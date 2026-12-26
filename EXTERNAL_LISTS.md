# External List Inclusion & Conformance Spec

`awelist/awesome` welcomes curated Awesome Lists maintained by third-party individuals and organizations, provided they meet the governance, link-hygiene, and submission standards below.

> **Authoring toolchain is optional.** First-party `awelist` repositories compile `README.md`, `CHANGELOG.md`, and `awesome-lists.json` from `src/*.mds` and `src/awesome-lists.loom` using [`mdsc`](https://mdsclang.com) and [`loom`](https://loomcfg.com). Third-party lists **do not** need to adopt `mdsc` or `loom`—flat Markdown and JSON files are completely fine as long as the required files and behaviors are in place.

---

## Requirements

To be included in `awelist/awesome`, a third-party repository must meet all three requirements:

### 1. Conformance Badge
- Display the `awelist` conformance badge near the top of the repository's `README.md`, linking back to `awelist/awesome` (or this spec).
- You **may** include Sindre Sorhus's `awesome` badge alongside it if your list is also part of that ecosystem. Co-badging indicates additional index membership, not `awelist` conformance.

### 2. Automated Link Checking (Dead Links & Redirects)
- Configure automated, scheduled link validation covering both **broken/dead links** and **redirects** (for example, `lycheeverse/lychee-action@v2` with `lychee.toml` on a weekly schedule).
- Track failures automatically (e.g., via a scheduled GitHub Issue) so link rot is resolved rather than ignored.
- Document your redirect/exclusion rules clearly in your link-checker config.

### 3. Clear Governance & Issue-First Submissions
- Include a valid `awesome-lists.json` manifest at the repository root declaring your template/compliance configuration (`contributing_required`, `license_required`, `contributor_disclosure_required`, etc.).
- Include a clear `CONTRIBUTING.md` outlining your list's scope, inclusion/exclusion criteria, and editorial standards.
- Use a **structured Issue-first submission workflow** (such as `.github/ISSUE_TEMPLATE/add-resource.yml`) that requires:
  - One distinct resource and canonical URL per submission.
  - Proposed category/section.
  - Concise, neutral description.
  - Contributor disclosure (e.g., owner/maintainer, employee, affiliate, or no affiliation).

---

## How to Apply

1. Open an issue in `awelist/awesome` with your repository URL and a brief note on its scope.
2. Ensure your repo publicly exposes:
   - The `awelist` badge in `README.md`
   - `awesome-lists.json`
   - `CONTRIBUTING.md`
   - Your structured resource-submission Issue template
   - Your scheduled link-check workflow (with a recent passing or actively triaged run)
3. Maintainers will verify those artifacts and editorial clarity before adding your list to the index.

## Ongoing Conformance

Inclusion is maintained as long as a list continues to meet these standards. Repositories that drop automated link checks, remove required governance files, or drift into unvetted link accumulation may be delisted until brought back into compliance.
