# GitHub Copilot instructions — infra-devtools

Read `AGENTS.md` first; it is the bridge to this repository's sources of
truth. For any human-driven implementation, workflow change, merge
orchestration, or promote, also follow
`.cursor/rules/issue-first-delivery.mdc` exactly, including its exceptions.

Essentials if this file is read on its own:

- Work branches target `sandbox` with `Refs #<issue>`; `main` receives promote
  PRs from `sandbox`, preferably with `Closes #<issue>` when the slice is
  complete. Do not target `main` directly outside a documented emergency.
- Never merge on red required checks and never push or merge silent work
  without an issue link.
- Keep one source of truth per subject: link to ADRs, guides, scripts, and
  gates instead of duplicating their content.
- `VERSION` is the SemVer source of truth, synchronized with `package.json`
  and `sonar.projectVersion`; follow `docs/guides/releases.md` for bumps.
- Published Compose ports bind to localhost by default through
  `HOST_BIND_ADDR` (default `127.0.0.1`). Do not widen exposure silently.
- Never commit filled `.env` files, credentials, tokens, or secret values.
  `.env.example` is an empty template only.
- Verify repository facts in the repository and tool behavior in official
  documentation. Mark unverified claims as unverified; do not invent metrics,
  versions, EOL dates, or support status.
- Prefer small, reversible changes that reuse existing scripts and gates. Do
  not rewrite working parts for aesthetics.
- Commit, push, merge, promote, tag, or release only when the human asks for
  that step.

Before suggesting a merge, run the relevant local checks
(`scripts/check-pr-delivery-gate.sh`, `scripts/preflight.sh`, and
`scripts/version.sh check`) and report actual results, including failures.
