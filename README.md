# Security Operations and Hands-On Security Lab

A practical portfolio focused on network security, identity administration, web application assessment and security monitoring.

**Status:** Lab designs and exercise documentation available; deployment, execution and technical evidence pending verification.

## Projects
| Project | Skills | Status |
|---|---|---|
| [Network and web security labs](labs/README.md) | DNS, OSINT, ARP, OWASP, vulnerability assessment | Exercise plans |
| [Detection validation](detections/README.md) | SIEM, Windows events, alert validation | Test plan |
| [Enterprise IAM](iam/README.md) | Active Directory, RBAC, joiner/mover/leaver, access review | Lab design |

## Proposed architecture
```mermaid
flowchart LR
 W[Windows endpoint] --> S[SIEM]
 L[Linux endpoint] --> S
 S --> A[Alert triage]
 A --> R[Investigation and remediation]
 K[Kali Linux] --> T[Isolated web training target]
```

Choose a single SIEM (Wazuh or Splunk) appropriate for available hardware. Record actual versions, network boundaries and resource allocation before marking deployment complete.

## Completion gates
- [ ] Verify SIEM deployment and endpoint log ingestion
- [ ] Validate failed-login and account-change detections
- [ ] Complete IAM lifecycle tests and access review
- [ ] Complete network and web exercises with actual evidence
- [ ] Document findings, remediation and retests

See [SOC investigations](https://github.com/BillionaireE13/soc-investigation-writeups) and [GRC controls](https://github.com/BillionaireE13/grc-policy-templates) for related deliverables.

Only authorized isolated lab systems; no real employer information. All evidence must be authentic and sanitized.
