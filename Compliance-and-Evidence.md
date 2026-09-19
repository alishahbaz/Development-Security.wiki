# Compliance and Evidence

[Home](README)

This page defines what "done" looks like and how compliance is validated.

---

## 1. Done Criteria

All of the following must be true:

| # | Criterion |
|---|-----------|
| 1 | Access control for **all tools** in the DevOps toolchain has been assessed and documented, covering all items listed in the [DevOps Toolchain Access Control](DevOps-Toolchain-Access-Control) page |
| 2 | **All excessive access** to development tools has been removed |
| 3 | Permissions have been **re-assessed** at the end of the project phase **or** within the last 12 months |
| 4 | Branch protection rules are configured on **all branches** used in production environments |
| 5 | Access control documentation is uploaded to **Sirius** (`PSC > PS Security > SDOL-012`) **or** a direct link to the equivalent wiki documentation is provided in Sirius |

---

## 2. Test and Validation

Compliance is validated by reviewing the following evidence:

### Evidence A — Access Control Documentation

The uploaded document or linked wiki entry **MUST**:

- Cover **all tools in use**
- Specify the **access level per development role**
- Include **off-boarding procedures**
- Be **dated**
- Reflect the state within the **last 12 months**

### Evidence B — Excessive Access Removed

Evidence that excessive access has been **identified and removed**, for example:

- A resolved action-item list
- A current role-assignment export

### Evidence C — Branch Protection

**Repository settings screenshots** or **audit log excerpts** confirming that branch protection rules are in place for **all production branches**.

### Validation Flow

```mermaid
flowchart TD
    TEAM[Development Team] --> PREP[Prepare Documentation]
    PREP --> COLLECT[Collect Evidence A, B, C]
    COLLECT --> UPLOAD[Upload to Sirius - PSC / PS Security / SDOL-012]
    UPLOAD --> VALID[Validator Reviews]
    VALID -->|All criteria met| DONE[Status: FULFILLED]
    VALID -->|Gap found| REMED[Remediate and Resubmit]
    REMED --> UPLOAD
```

---

## 3. Upload Requirement

- Upload the access control documentation to **Sirius** (`PSC > PS Security > SDOL-012`), **or**
- Provide a **direct link** to the equivalent wiki page in Sirius.

> 🚫 **Manually setting the status to "fulfilled" without providing evidence is NOT sufficient.**

---

## 4. Template (Quick Reference)

Use this as a checklist when preparing your documentation:

- [ ] Tool inventory (name, version, plugins)
- [ ] Access level per development role per tool
- [ ] Repository permissions (PR vs. push/merge)
- [ ] Branch restrictions (staging, production identified)
- [ ] Minimum access control procedures documented
- [ ] Off-boarding procedure documented
- [ ] MFA status confirmed
- [ ] Excessive access removed (with evidence)
- [ ] Re-assessment date within 12 months
- [ ] Branch protection screenshots / audit logs attached
- [ ] Document dated
