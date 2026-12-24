# Reporting and verification
Use OWASP Top 10, API Security Top 10, ASVS, MASVS and CWE where applicable; do not invent identifiers or CVSS scores.

## Executive summary
Scope, architecture, audit mode, date, commit if available, severity counts, urgent priorities and limitations. Counts must match deduplicated findings.

## Coverage matrix
Category | Checked / Partial / Not checked / N/A | Evidence and reason
Include tools, versions, sanitized commands, runtime access and missing coverage.

## Finding template
- ID: SEC-001 (reuse existing IDs; allocate unique new IDs)
- Title / affected component / file:line
- Severity: Critical / High / Medium / Low / Info
- Status: Confirmed / Likely / Needs verification / False positive
- Confidence: High / Medium / Low
- Redacted evidence and root cause
- Preconditions, exposure, potential business impact and mitigating controls
- Relevant CWE/OWASP mapping if known
- Recommended fix, regression acceptance criteria and safe verification method
- Lifecycle: Open / In progress / Resolved / Accepted risk (acceptance requires authorized owner)

Severity reflects exploitability and impact, not scanner labels alone. Confirmed requires direct evidence or safe reproduction. Do not confuse confidence with severity. If CVSS is used, provide version, vector and rationale.

## Remediation
P0 immediate containment; P1 high priority; P2 scheduled fixes; P3 defense in depth. Include dependencies, release blockers and human decisions. Do not fix automatically.

## Documentation
Maintain a lightweight security index with latest report path, finding IDs, severity, lifecycle, issue links and verification dates. Preserve historical verification evidence, avoid duplicating unchanged findings, and never store raw secrets. Follow private reporting requirements in SKILL.md. For re-audit, record fixed, still present or unverified with evidence. For ticket handoff use sanitized acceptance criteria and obtain approval before publishing.
