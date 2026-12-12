# AGENTS.md — infra-devtools Compatibility Bridge

This file is a lightweight pointer for AI tools that auto-load `AGENTS.md`.
It is not the only operational source for this repository and does not replace
the detailed rules, ADRs, guides, scripts, or CI gates it points to.

## Mission

Maintain **infra-devtools** as a reproducible local DevOps kit: Docker Compose
services, observability, security checks, and delivery automation that a single
developer can run and verify locally. It is a local development kit, not a
production-hardened platform.

## Source Order

When sources disagree, resolve in this order and record the conflict instead of
silently choosing a convenient answer:

1. **Code and executable configuration** — `docker-compose.yml`, `scripts/`,
   `src/`, `.github/workflows/`, `Makefile`, `sonar-project.properties`.
2. **Architecture decisions** — `docs/adr/`, starting with
   `docs/adr/0001-sandbox-branching-strategy.md` and
   `docs/adr/0002-canonical-semver-releases.md`.
3. **Delivery and operating guides** — `docs/guides/git-workflow.md`,
   `docs/guides/delivery-automation.md`,
   `docs/guides/delivery-verification.md`, `docs/guides/releases.md`, and
   `docs/guides/vault-local.md`.
4. **Agent and contribution rules** — `.cursor/rules/issue-first-delivery.mdc`,
   `CONTRIBUTING.md`, `.github/pull_request_template.md`, and the issue
   templates under `.github/ISSUE_TEMPLATE/`.
5. **Security posture** — `SECURITY.md`.
6. **Historical or summary material** — archived docs and README summaries are
   narrative help only; they never override items 1–5.

## Task Routing

- **Any human-driven implementation, workflow change, merge orchestration, or
  promote**: read `.cursor/rules/issue-first-delivery.mdc` first. That rule is
  the source for the issue-first requirement and its exceptions; do not
  restate or weaken it here.
- **Branches, PRs, merges, and releases**: `docs/guides/git-workflow.md`,
  `docs/guides/releases.md`, ADR-0001, and ADR-0002.
- **Delivery completion evidence**: `docs/guides/delivery-verification.md`.
- **Compose services, ports, profiles, and local runtime**:
  `docker-compose.yml`, `Makefile`, `README.md`, `HELP.md`, and `SECURITY.md`.
- **Environment template and secrets handling**: `.env.example` (template
  only), `scripts/validate-env.sh`, `scripts/setup.sh`, and `SECURITY.md`.
  Never commit a filled `.env` or secret values.
- **Quality and security gates**: `.github/workflows/pr-validation.yml`,
  `scripts/preflight.sh`, `scripts/check-pr-delivery-gate.sh`,
  `sonar-project.properties`, and `pytest.ini`.
- **Vault local operation**: `docs/guides/vault-local.md` and `vault/`.

## Hard Constraints

- Issue-first delivery is mandatory for human-driven work; the Cursor rule
  above defines the only exceptions.
- Work branches target `sandbox`; `main` receives promote PRs from `sandbox`.
  Do not open work PRs straight to `main` outside a documented emergency.
- Never merge on red required checks. Prefer merge commits through the repo
  flow (`scripts/merge-pr.sh`) instead of ad-hoc squash merges.
- One source of truth per subject. Point to the canonical file instead of
  copying its content into a second document or instruction file.
- `VERSION` is the SemVer source of truth, synchronized with `package.json`
  and `sonar.projectVersion`. Do not bump versions outside the release flow in
  `docs/guides/releases.md`.
- Local-first security posture: published Compose ports bind to localhost by
  default (`HOST_BIND_ADDR`, default `127.0.0.1`). Widening the bind is an
  explicit operator decision, never a silent default change.
- Do not invent facts, metrics, versions, EOL dates, or support status. Verify
  repository facts in the repository and tool behavior in official
  documentation; mark anything unverified as unverified.
- Do not deprecate or rewrite working parts for aesthetics. Promote implicit
  rules to explicit artifacts and reuse existing scripts, gates, and docs.
- Apply SOLID/Clean Code to tooling code and gate scripts. Apply Clean
  Architecture/hexagonal boundaries to utilities and future services where
  they solve a concrete problem; do not force them into Compose YAML.
- Commit, push, merge, promote, tag, or release only when the human asks for
  that step. Approval to prepare a change is not approval to publish it.

## Validation

Before proposing a merge, run the checks that match the change and report the
actual results, including failures:

```bash
bash scripts/check-pr-delivery-gate.sh
bash scripts/preflight.sh
bash scripts/version.sh check
```

For Compose changes, also validate the rendered configuration and confirm the
published-port bindings before starting services. For delivery completion,
follow `docs/guides/delivery-verification.md` and record issue/PR/check
evidence instead of claiming completion from intent.

## AI Tooling Boundary

This bridge exists so different agents start from the same sources. It does
not by itself authorize autonomous writes, MCP exposure, RAG indexing, or
fine-tuning. Those capabilities require their own issue, scope, gates, and
human approval when adopted.
