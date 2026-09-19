# Safeguard Source Code Integrity

> **Not applicable for ABAP.**

[Home](README)

This page defines how to protect the integrity of your source code through repository controls, peer review, version accountability, and secure credential handling.

---

## 1. Branch Protection

Configure branch protection rules on branches hosting code used in **production** and other **sensitive systems**.

| Rule | Requirement |
|------|-------------|
| Pull requests | **MUST** be required before merging |
| Bypass prevention | Branch protection **MUST NOT** be bypassed by contributors or admins |
| Monitoring | Force pushes and changes to branch protection rules **SHOULD** be monitored via audit logs |

### Visual Flow

```mermaid
flowchart LR
    DEV[Developer] -->|Push / PR| BR[Protected Branch]
    BR --> CHECK{Branch Protection}
    CHECK -->|PR Required| REVIEW[Peer Review]
    REVIEW -->|Approved| MERGE[Merge]
    REVIEW -->|Rejected| DEV
    CHECK -->|Direct Push?| BLOCK[BLOCKED]
    MERGE --> LOG[Audit Log]
    BLOCK --> LOG
```

---

## 2. Pull Requests Review

- **All pull requests MUST be reviewed and approved before merging.**

No exceptions. This applies to every repository, every branch under protection.

---

## 3. Version Control

- Use version control features of the repository to track **all changes** made to the code.
- Every change must have **accountability to the individual account** that made it.

> In practice: no anonymous commits, no shared accounts for pushing code.

---

## 4. Commit Signing *(Optional but Recommended)*

- It is **recommended** to use commit signing for code repositories when possible.
- Commit signing cryptographically verifies the identity of the committer.

---

## 5. Archive Non-Active Repositories

- **Regularly review** non-active repositories.
- **Archive** or **deprecate** repositories that are no longer in use.

> Why? Forgotten repos are attack surfaces. They accumulate stale credentials, old dependencies, and unused access grants.

---

## 6. Access and Credential Management

Apply the necessary safeguards to protect project artifacts from **unauthorized or accidental access and alteration**.

### 6a. Organization-Level Defaults

- Repositories **SHOULD always be in an organization**.
- Organization owners **SHOULD set base permissions to "Read"** rather than "Write" or "Admin".
- Members only get read access **unless explicitly granted higher permissions**.
- This minimizes the risk of unauthorized changes.

### 6b. Admin and Secret Access

- **Limit** and **document** which users have admin privileges.
- **Limit** and **document** which users can view or alter secrets.

### 6c. Least Privilege for Workflow Credentials

- Credentials used within workflows **SHOULD have the minimal privileges required** to perform the tasks the workflows are designed to do.

### 6d. Auto-Created Tokens (e.g. GITHUB_TOKEN)

- **Limit** permissions of automatically created tokens within the workflow.
- Default example: `GITHUB_TOKEN` → **read-only**.
- Increasing these permissions **SHOULD be managed individually for specific jobs**.

### 6e. Prevent Secret Leakage

- **Prevent** the output of any credentials or sensitive data in any console or logs.

### 6f. Audit Secret Usage

- Audit how secrets are used to confirm they are being handled as expected.
- Examples:
  - Check that secrets are **not sent to unintended hosts**.
  - Check that secrets are **not logged inadvertently**.

### 6g. Secret Rotation

- **Regularly validate** the rotation of secrets.

### Credential Management Flow

```mermaid
flowchart TD
    subgraph Organization
        BASE[Base Perm: READ]
    end

    BASE -->|Explicit Grant| WRITE[Write Access]
    BASE -->|Explicit Grant| ADMIN[Admin Access]

    WRITE --> WF[Workflow Runs]
    ADMIN --> SECRETS[View / Alter Secrets]

    WF --> TOKEN[GITHUB_TOKEN: read-only default]
    TOKEN -->|Job-specific increase| JWT[Job Token: scoped perm]

    SECRETS --> AUDIT[Audit Usage]
    AUDIT -->|Unintended host?| ALERT[Alert]
    AUDIT -->|Logged?| ALERT
    AUDIT --> ROTATE[Validate Rotation]
```

---