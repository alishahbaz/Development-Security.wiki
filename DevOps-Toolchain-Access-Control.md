# DevOps Toolchain Access Control

[Home](README)

This page covers how to assess, document, and maintain access controls for all tools used to support software development and operations.

---

## 1. Mandatory Baseline Controls

### Multi-Factor Authentication (MFA)

- **Enable MFA** as mandated by [SDOL-016 Cloud Account Management](SDOL-016-Cloud-Account-Management).

### Software Bill of Materials (SBOM)

- **Maintain an SBOM** for all tools used in the DevOps toolchain.
- Must include:
  - Tool **versions**
  - **Used plugins**
- Teams can decide **where** to maintain the SBOM:
  - Excel sheet
  - GitHub
  - Wiki
  - Or any other persistent location

---

## 2. Required Documentation

As a result of the access assessment, development teams **SHOULD** have the following documented:

| # | Item | Detail |
|---|------|--------|
| 1 | **List of used tools** | Complete inventory of DevOps tools in use |
| 2 | **Access by development role** | Access needed, based on development roles, for each tool (to support software development and operations) |
| 3 | **Code repository permissions** | Pull requests vs. push changes / merge; restrictions on branches, including which branches are used for **staging** and **production** ([GitHub Docs – About branches](https://docs.github.com/en/enterprise-server/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)) |
| 4 | **Access control procedures** | Procedures applying the necessary (minimum) access controls for development tools |
| 5 | **Off-boarding procedures** | Process to remove excessive access (e.g., when an employee changes role/team, or leaves SAP) |

### Documentation Structure Diagram

```mermaid
flowchart TD
    ASSESS[Access Assessment] --> DOC[Access Control Documentation]

    DOC --> D1[1. Tool Inventory]
    DOC --> D2[2. Role-based Access Matrix]
    DOC --> D3[3. Repo Permissions<br/>PR vs Push / Merge<br/>Staging and Prod branches]
    DOC --> D4[4. Minimum Access Procedures]
    DOC --> D5[5. Off-boarding Procedure]

    D1 --> EVID[Evidence Package]
    D2 --> EVID
    D3 --> EVID
    D4 --> EVID
    D5 --> EVID
    EVID --> SIRIUS[Upload to Sirius]
```

---

## 3. Access Hygiene and Re-assessment

### Remove Excessive Access

- **All excessive access** to development tools (used to support software development and operations) **MUST be removed**.

### Re-assessment Schedule

Permissions **MUST be re-assessed**:

- **At the end of the project**, for example when:
  - An on-premise product completes a release
  - The product is handed over to support
  - The project is transferred to another team or organization
- **OR** at least **every 12 months** (whichever comes first)

### Re-assessment Cycle

```mermaid
flowchart LR
    START[Project Start] --> ASSESS[Initial Access Assessment]
    ASSESS --> REMOVE[Remove Excessive Access]
    REMOVE --> OPERATE[Normal Operations]
    OPERATE --> TRIGGER{Trigger Event?}
    TRIGGER -->|Project end / Handover / Transfer| REASSESS[Re-assess Permissions]
    TRIGGER -->|12 months elapsed| REASSESS
    TRIGGER -->|No| OPERATE
    REASSESS --> REMOVE2[Remove New Excessive Access]
    REMOVE2 --> OPERATE
```

---

## 4. Supply Chain Malware Scanning

> **Malware** poses a significant threat to SAP.

### Why It Matters

- When **new resources** are pulled into the pipeline (e.g., software dependencies or third-party libraries), **malware may be introduced** into the supply chain.

### Recommended Action

- **Executing malware scanning as a pipeline step** is recommended to mitigate the risk of introducing malware.
- Malware scanning tools are recommended to ensure that **no malware is introduced during build pipeline execution**.

### Safeguards

- Safeguards to prevent the consumption of **malicious packages** are described in [SDOL-025](SDOL-025-Supply-Chain-Safeguards).

### Pipeline Position

```mermaid
flowchart LR
    SRC[Source Code] --> DEPS[Pull Dependencies / 3rd-party Libs]
    DEPS --> SCAN[Malware Scan<br/>Pipeline Step]
    SCAN -->|Clean| BUILD[Build]
    SCAN -->|Infected| FAIL[FAIL - Block Pipeline]
    BUILD --> ART[Artifact]
```

---
