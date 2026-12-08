# Codex model selection

Primary and Plan Mode use `gpt-6.2-astra / high`. Primary handles routine work directly.
Developer uses `gpt-6.2-sol / low`. For complex implementation or debugging, set
`medium` for that assignment only. Keep the default at `low`.
Use the read-only Architect for significant design or compatibility questions and the
read-only Security Auditor for changes to trust boundaries, permissions or sensitive data.
Both use `gpt-6.2-astra / high` and participate only when needed. Primary verifies the result.
