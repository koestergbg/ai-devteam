# Scanner Integration

Security and quality scanning tools are integrated into the
development lifecycle to detect vulnerabilities, secrets and
license issues early.  This document explains how to configure and
interpret results from common scanners.

## Tools

| Tool | Purpose |
|------|---------|
| **Semgrep** | Static code analysis; finds common patterns, insecure code, secrets. |
| **Trivy** | Scans container images and filesystems for OS and language package vulnerabilities; can also detect misconfigurations. |
| **gitleaks** | Detects secrets (API keys, passwords) committed to the repository. |
| **Dependency scanners** | Tools such as Dependabot or Snyk check dependencies for known vulnerabilities and licenses. |
| **SBOM generators** | Tools like CycloneDX create software bills of materials. |

## Configuration

1. **Semgrep:**
   - Place `.semgrep.yml` at the root of your repository.  Use
     recommended rulesets (e.g. `p/ci`, `p/security-audit`) and tailor
     them to your languages.
   - Exclude generated files and third‑party code via `ignore` patterns.
   - Run `semgrep --config auto --severity=ERROR` in CI to fail on
     high severity findings.
2. **Trivy:**
   - For filesystem scans: `trivy fs --severity HIGH,CRITICAL .`.
   - For image scans: `trivy image --severity HIGH,CRITICAL <image>`.
   - Use ignore policies to suppress false positives and add
     time‑bound exceptions.
3. **gitleaks:**
   - Create a `.gitleaks.toml` config with allowed patterns and
     exclusions (e.g. tests containing dummy keys).
   - Run `gitleaks detect --source=. --no-git` to scan working
     directories and commit history.
4. **Dependabot/Snyk:**
   - Enable dependency scanning on GitHub.  Configure update
     frequency and PR behaviour.  For Snyk, run `snyk test` in CI.
5. **SBOM:**
   - Generate an SBOM using CycloneDX CLI (`cyclonedx-node`,
     `cyclonedx-py`) after build.  Upload SBOMs to artifact
     repositories or compliance portals.

## Handling findings

- Review scanner reports regularly.  High severity vulnerabilities
  must be addressed or triaged before merging code.
- Document accepted risks and mitigations.  In the threat model,
  record why certain vulnerabilities are deferred.
- For secrets detection, rotate the exposed key immediately and
  update configuration.
- Integrate scanning results with CI status checks to block
  insecure code.

## Continuous improvement

- Keep scanner rulesets up to date to benefit from new patterns.
- Tune rules to reduce false positives and noise.
- Collect metrics on vulnerabilities found and time to remediate.