# Codex model selection

Primary and Plan Mode use `gpt-6.2-sol / medium`.
Primary owns cross-component integration and final acceptance.
Use `gpt-6-luna / low` for bounded fact-finding.
Developer uses `gpt-6.2-sol / low`. For complex implementation or debugging, assign
`gpt-6.2-sol / medium` for that task.
Use the read-only Architect for significant design or compatibility questions and the
read-only Security Auditor for changes to trust boundaries, permissions or sensitive data.
Both use `gpt-6.2-sol / medium` and participate only when needed. Primary verifies the result.
Use `gpt-6.2-sol / high` for a specific task that requires deeper review of
cross-component compatibility, concurrency, or a trust boundary.
