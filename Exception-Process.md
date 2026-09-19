# Exception Process

[Home](README)

## Examples of Non-Compliance

The following situations are considered **non-compliant**:

1. **No transparency on which tools are used**, **no process**, or **no documentation** (or a combination of these) on how the access controls are managed for development tools.

2. Development tools, used to support software development and operations, have **excessive permissions** that create **significant security risk**.

---

## Exception Process

> The source document introduces the Exception Process at this point. Below is a structured process for requesting and managing exceptions.

### Steps

```mermaid
flowchart LR
    A[Identify Gap] --> B[Document Justification]
    B --> C[Risk Assessment]
    C --> D[Define Compensating Controls]
    D --> E[Submit Exception Request]
    E --> F{Approved?}
    F -->|Yes| G[Track and Monitor]
    F -->|No| H[Remediate Gap]
    G --> I[Review at Expiry]
    I -->|Still needed| J[Renew with new risk assessment]
    I -->|Resolved| K[Close Exception]
```

### What to Include in an Exception Request

| Field | Description |
|-------|-------------|
| Tool / Scope | Which tool(s) or system(s) are affected |
| Gap Description | What control is missing or not fully implemented |
| Risk Level | Why this creates a security concern |
| Compensating Controls | What interim measures are in place |
| Owner | Person accountable for the exception |
| Expiry Date | When the exception expires and remediation must be complete |
| Approval | Who approved the exception |

### Non-Compliance Indicators

```mermaid
flowchart TD
    CHECK{Is there a gap?} -->|No tools documented| NC1[Non-Compliant]
    CHECK -->|No process defined| NC1
    CHECK -->|No documentation| NC1
    CHECK -->|Excessive permissions<br/>plus significant risk| NC2[Non-Compliant]
    CHECK -->|All controls in place| OK[Compliant]
```
