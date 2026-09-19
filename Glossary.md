# Glossary

[Home](README)

| Term | Definition |
|------|------------|
| **Audit Log** | A system-generated record of events (e.g., force pushes, permission changes) used for monitoring and forensics. |
| **Base Permissions** | The default access level granted to all members of an organization (should be "Read"). |
| **Branch Protection** | Repository rules that restrict how a branch can be modified (e.g., require PRs, block force pushes). |
| **Commit Signing** | Cryptographic signature on a commit that verifies the author's identity. |
| **DevOps Toolchain** | The set of tools used to support software development and operations (CI/CD, repos, build tools, secret managers, etc.). |
| **Excessive Access** | Permissions broader than what a role requires, creating unnecessary security risk. |
| **GITHUB_TOKEN** | An auto-generated token available in GitHub Actions workflows. Should default to read-only. |
| **Least Privilege** | Security principle: grant only the minimum permissions needed to perform a task. |
| **MFA** | Multi-Factor Authentication. Required per SDOL-016. |
| **Off-boarding Procedure** | Defined steps to remove or reduce access when a person changes role, team, or leaves. |
| **Off-boarding Trigger Examples** | Role change, team transfer, leaving SAP, project handover. |
| **Pull Request (PR)** | A proposed code change that must be reviewed and approved before merging. |
| **Re-assessment** | Periodic review of all access permissions to identify and remove stale or excessive grants. |
| **SBOM** | Software Bill of Materials — a list of tools, versions, and plugins in the DevOps toolchain. |
| **Secret** | Sensitive data (API keys, tokens, passwords, certificates) used in workflows or repositories. |
| **Sirius** | Internal platform where compliance evidence is uploaded (`PSC > PS Security > SDOL-012`). |
| **Staging Branch** | A branch used for pre-production testing. |
| **Supply Chain Attack** | Introduction of malicious code via third-party dependencies or packages. |
