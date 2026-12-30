# Ayamil Defense

**Defensive security engineering · Practical, auditable Python tooling**

Ayamil Defense is the defensive engineering initiative of [Ayamil Coders](https://ayamilcoders.com/ayamil-defense). We publish narrowly scoped utilities for reviewing authorized local artifacts, improving repository hygiene and making engineering decisions easier to verify.

[Official organization page](https://ayamilcoders.com/ayamil-defense) · [Developer profile](https://github.com/ayamilcodersdev) · [Contact Ayamil Coders](https://ayamilcoders.com/contact)

---

## Public engineering toolkit

| Repository | What it reviews |
| :--- | :--- |
| [Python Dependency Lock Audit](https://github.com/ayamil-defense/python-dependency-lock-audit) | Declared dependency constraints and lock-file hygiene |
| [Workflow Policy Audit](https://github.com/ayamil-defense/workflow-policy-audit) | GitHub Actions workflow configuration and defensive CI policy |
| [SBOM Inventory Diff](https://github.com/ayamil-defense/sbom-inventory-diff) | Inventory differences between supplied software bill of materials documents |
| [Backup Integrity Verifier](https://github.com/ayamil-defense/backup-integrity-verifier) | Expected and candidate backup inventories for recovery review |
| [OCI Container Reference Audit](https://github.com/ayamil-defense/oci-container-reference-audit) | Container image reference syntax and declared digest policy |
| [JSON Config Drift Audit](https://github.com/ayamil-defense/json-config-drift-audit) | Structural JSON differences, with aggregate reporting by default |

## Design principles

- **Local-first:** work against explicitly supplied files and repositories you are authorized to review.
- **Minimal access:** avoid unnecessary credentials, external scanning or automated remediation.
- **Reproducible:** document inputs, examples, exit behavior, and the limitations of each utility.
- **Verifiable:** maintain automated tests and review results before changes reach a production system.

These tools assist engineering review. They are not security certifications, penetration-testing services, or substitutes for an independent assessment. Check each repository's README, tests and applicable license terms before reuse.

## Getting started

1. Select the repository relevant to the artifact you want to review.
2. Read its documentation and try the included synthetic examples.
3. Use only authorized local inputs and interpret results against your own requirements.
4. Report reproducible defects through the appropriate repository, omitting secrets or private records.

---

**Ayamil Defense** · Defensive software engineering at Ayamil Coders · Pakistan

[Company website](https://ayamilcoders.com/) · [LinkedIn](https://www.linkedin.com/company/ayamilcoders/)
