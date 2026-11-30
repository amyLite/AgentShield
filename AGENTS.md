# AgentShield coding instructions

## Source of truth
- Read `docs/BRD.md` before making changes. Use the existing 30-day guide for milestone order and daily prompts. If they differ, preserve security invariants and record an ADR; ask the owner before expanding scope.
- Target v0.1.0: local-only, defensive, synthetic-data runtime authorization and audit gateway. Not a production security product or general pentester.

## Mandatory engineering rules
- One execution path: HTTP and local MCP go through the same gateway. No direct fallback or public mock handlers.
- Authenticate server-side; never trust caller-supplied identity, tenant, roles or grants. Deny by default; deterministic policy outside the model; deny overrides allow.
- Strict registered input/output schemas and trusted resource ownership. Filter all results; fail closed on unknown schema, policy, identity or failed audit intent.
- Separate human approval role; exact request hash, current policy, TTL, atomic claim, no replay. Pending actions have zero side effects. Local mock write effects must be transactional; do not promise exactly-once external calls.
- Use synthetic data and local/authorized environments only. No employer IP, credentials, personal data, real email/payment APIs, external scanning or arbitrary tool execution.
- No raw arguments/results, credentials or prompts in audit, logs or telemetry. No public network exposure. Keep local secrets ignored, generate tokens separately and use distinct agent/human identities.
- Lock compatible dependencies; verify official library docs for actual versions. Keep domain modules independent of transport and persistence. Use small changes, dependency injection and tests.

## For every task
1. Inspect repository state, git status, current tests and docs; read today's scope from the daily guide.
2. Identify requirements and acceptance criteria from the BRD; implement only the current slice and necessary security prerequisites.
3. Add positive and negative tests, including handler spies and sensitive-data sentinels where applicable. Never weaken controls to make tests pass.
4. Run relevant tests, lint/type checks and migration/clean-install checks when relevant. Report exact commands and results, including failures and unrun checks.
5. Summarize changed files, remaining limitations, design decisions, suggested commit message and evidence suitable for a factual LinkedIn update. Do not claim unverified metrics or completion.
6. Do not commit, push, publish, change license, install unreviewed dependencies or connect real external systems without owner approval. Preserve unrelated changes.

## Release gate
Follow BRD section 13.3. No v0.1 tag until applicable security tests, clean quickstart, documentation and known limitations are verified. If a gate fails, report it and defer release. No security certification or universal protection claims.
