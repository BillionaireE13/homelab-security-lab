# Enterprise IAM: Joiner, Mover, Leaver

Status: design only; directory deployment and operating effectiveness not verified.

## Scenario
Fictional organization with HR, Finance and IT departments. Use synthetic users and an isolated Active Directory lab.

| Role | Access | Approval |
|---|---|---|
| HR employee | HR test share | HR manager |
| Finance employee | Finance test share | Finance manager |
| IT support | Help desk test group | IT manager |

## Test cases
1. Joiner: create test identity, assign only approved role groups and confirm access.
2. Mover: remove old access, add approved new access, verify both allowed and denied paths.
3. Leaver: disable account, remove unnecessary group access and confirm sign-in fails.
4. Access review: export group membership, compare with approved matrix, flag exceptions.
5. Audit: record actor, approval, timestamp, change and validation.

## Evidence
Sanitized directory screenshots, group membership export, test matrix and audit records. Never publish passwords, real employee records or production domain details.

## Automation backlog
Read-only PowerShell group membership export, stale account review and offboarding verification. Include test data and limitations.
