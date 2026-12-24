# Scanner guide
Detect installed tools and versions first. Read local help to verify supported flags. Never install tools automatically. Prefer targeted local scans; avoid sending source, secrets or dependency inventories externally without approval.
| Tool | Purpose | Example (verify version/options first) |
|---|---|---|
| Gitleaks | Git and working tree secrets | gitleaks git --redact; gitleaks dir --redact |
| Semgrep | SAST | semgrep scan --config <approved-local-rules> |
| npm audit | JS advisories | npm audit --json (contacts registry; approval required) |
| pip-audit | Python advisories | pip-audit (may contact external services; approval required) |
| OSV-Scanner | Dependency advisories | use installed version's local help; check network behavior |
| Trivy | Filesystem/container/config | trivy fs --scanners vuln,misconfig . (check DB/network settings) |
| Checkov | IaC | checkov -d . (verify external integrations disabled) |
| OWASP ZAP | Dynamic testing | approved isolated target only; begin with passive inspection |
| MobSF | Mobile analysis | approved local instance and synthetic artifacts |
Capture sanitized output, exit status, version, date, coverage and failures. Scanner results are leads, not automatic confirmed findings. Avoid auto-fix, dependency installation, remote rule downloads and unapproved network access. If unavailable, perform manual review and explicitly mark missing coverage.
