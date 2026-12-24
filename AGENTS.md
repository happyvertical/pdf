# Repository Agent Instructions

<!-- hv-managed-policy:start revision=2.0.0 sha256=bd76dc0b759c026883bd7ed2348fe19939938f724d762b77262163804e70a686 -->

## Shared development kernel

- Be concise. Load detailed SOP skills only when the task triggers them.
- Read `.agents/project.yaml` and nearest `AGENTS.md` files before work; when `work-happy-cli` is configured, read project SDD, Roadmap, and Facts at task start.
- Claim tracked work before editing (`$claim-issue`: `agent: implementation` + `<!-- hv-claim -->` on GitHub, or fenced `work_items_claim` on Work). Never overlap a live claim. Bundle related small fixes on one branch and pull request (`$implement`).
- Read and edit directly for single-slice tasks; use `$foreman` or subagents mapped via `$HV_CONFIG_DIR/generated/model-targets.yaml` (`fastest`, `balanced`, `advanced`, `smartest`) when fanning out across multiple items or noisy builds.
- Treat local validation as the authoritative quality gate (do not rely on automated forge CI or paid PR review bots, which may be quota-exhausted): run affected build, typecheck, lint, and tests locally (`cluster-test` or `hv-heavy -- CMD` when heavy), syntax-check touched `.github/workflows/*` files, and update affected docs before shipping.
- Run a bounded independent read-only local diff review (`$review-cycle` / `hv-review`, hard cap 2 passes) on behavior-changing changes after local tests pass: Pass 1 reviews `base..HEAD` (`CLEAN` -> ship); if Pass 1 requires code fixes for reachable bugs, security/auth/tenancy flaws, data loss, or contract breaks, commit them in one batch, rerun affected tests, and run 1 delta-only verification pass (`hv-review --verify-fix --base PRE_FIX_SHA --head HEAD --summary "..."`) — no multi-round recall loops.
- Open pull requests ready for review (never draft) via `$ship` with exact local validation commands recorded in the PR body. Watch running repository CI (`hv-watch-pr` or PR monitor) until mergeable — no base conflicts, no unresolved review threads, the repository's required checks green, its required approvals satisfied — or, if automated CI/PR review is quota-exhausted, disabled, or runner-starved, hand off immediately without stalling on the strength of local validation + `hv-review` proof (or report `status: blocked` with a concrete handoff).
- Agents own routine engineering sequencing, branch and stack ordering, and merge order unless the owner explicitly opts in. Merge, deploy, secrets, payments, DNS, and other reserved actions still require their own authorization in the current session, and then only when the repository's own required checks and approvals pass.
- Retire clean, pushed session-owned worktrees with `git worktree remove` and stop session-owned compose stacks (`services:down`) and trial server PIDs at handoff; leave dirty or concurrent sessions' worktrees untouched. Reserve `$disk-cleanup` for explicit storage reclamation.
- Strategy transparency: when strategizing or planning with the owner, never silently filter out options because of an inherited handbook note, budget default, or technical blocker — state the existing constraint in one line and present the unconstrained option alongside it.
- Preserve unrelated work. Never expose or retain secrets. Use repository Hindsight memory for durable, provenance-linked knowledge; do not store transient logs or duplicate canonical docs.
- Shared SOPs and portable skills come from `happyvertical/have-config`. Repositories choose their own technology and may add stricter local rules.

<!-- hv-managed-policy:end -->

## Repository-specific guidance

### Runtime and architecture

- Treat `@happyvertical/pdf` as Node-first. The public package combines direct
  text extraction, OCR fallback through `@happyvertical/ocr`, image extraction,
  metadata analysis, and PDF generation.
- Prefer direct text extraction for text PDFs, OCR for scanned PDFs, and the
  existing hybrid path for mixed documents. Do not duplicate OCR provider logic
  in this package.
- Preserve UUID and binary data types; do not weaken schemas to accommodate bad
  fixtures or malformed inputs.

### Validation

- Run `pnpm typecheck`, `pnpm lint`, `pnpm test`, and `pnpm build` for code
  changes.
- Run `pnpm docs:api` after public API or JSDoc changes and
  `pnpm docs:api:check` before shipping. Do not hand-edit generated API docs.
- Use the repository's 120-second Vitest timeout for PDF/OCR integration tests;
  keep narrower unit tests fast.

### Publishing

- Releases publish `@happyvertical/pdf` to the primary registry
  `https://npm.happyvertical.com/` with `NPM_HAPPYVERTICAL_PUBLISH_TOKEN`; the
  version commit and tag are pushed atomically, only after that publish
  succeeds. A rerun resumes: a version already on the primary must have the
  same `dist.integrity` as the freshly packed tarball (otherwise the job stops
  and the version must be bumped), and an existing tag must have the expected
  tree. npmjs is a separate non-blocking job (`NPM_TOKEN`) that publishes the
  exact tarball the primary serves, integrity-checked. The allowed hosts live in
  `scripts/release-registry.mjs`. No pull-request workflow may reference a
  publish secret (a PR runs its own copy of the workflow file, so it could read
  it); `Publish Dry Run` is secretless (build, pack, registry resolution), and
  the token is proven by `npm whoami`, the first credentialed step of the
  Publish workflow on `main`. The publish secrets belong to the `release`
  GitHub Environment, whose deployment-branch rule allows only `main`
  (iac#2165): both publish jobs declare `environment: release` and run only on
  `refs/heads/main`. Store a token with
  `gh secret set NPM_HAPPYVERTICAL_PUBLISH_TOKEN --env release --repo happyvertical/pdf`
  (likewise `NPM_TOKEN`); an environment secret takes precedence over an
  organisation secret of the same name, which is otherwise readable by any
  same-repository pull-request workflow.
- Keep OCR behavior behind `@happyvertical/ocr`. Dependencies still install from
  npmjs, which the primary registry mirrors.
