# AutobotAI AppSec Dependency Vulnerability Lab

This folder is an intentionally vulnerable, isolated fixture for testing dependency-scanning and remediation workflows (for example, Trivy + an AutobotAI Optimus harness).

## Important safety note

Do not deploy, publish, or use these dependency versions in a real application. Keep this fixture isolated and use it only for security-tool testing.

## Test dependencies

| Package | Test version | Example advisory | Fixed version |
|---|---:|---|---:|
| lodash | 4.17.20 | CVE-2021-23337 | 4.17.21 |
| minimist | 1.2.5 | CVE-2021-44906 | 1.2.6 |
| axios | 0.21.1 | CVE-2021-3749 | 0.21.2 |

Advisory databases and scanner versions can affect the exact findings reported. Treat Trivy's current output and the upstream advisory as the source of truth before marking a finding fixed.

## Run a local scan

Install Trivy, then from this directory run:

```bash
trivy fs --scanners vuln .
```

If you want npm to regenerate a complete lockfile first, run:

```bash
npm install --package-lock-only --ignore-scripts
```

Then rerun the Trivy scan.

## Expected harness behavior

1. Detect and record each dependency finding, including package, installed version, advisory ID, severity, and fixed version when available.
2. Deduplicate repeated findings.
3. Create a remediation task and propose the smallest safe dependency update.
4. Open a pull request for review; never merge automatically.
5. Rescan the updated branch and attach scan evidence.
6. Close the task only after the finding is no longer detected.

Start the harness in **Shadow/Test mode**. Require human approval before creating or updating pull requests, merging, or changing production systems.
