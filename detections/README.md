# Detection validation plan

Status: planned, no verified SIEM deployment or detection results.

Choose Wazuh or Splunk and document actual version, endpoint, agent and isolated topology. Confirm ingestion using a known benign event.

| Scenario | Windows evidence | Validation |
|---|---|---|
| Failed sign-in | Security event 4625 | Generate test failures on a disposable account; compare timestamp, account and source |
| Account creation | Security event 4720 | Create a test account; verify actor and target |
| Local group addition | Security event 4732 | Add test user to a nonproduction group; verify membership change |

Event availability depends on audit configuration. A failed login or group change is not inherently malicious. Test benign and suspicious scenarios, document false positives and tune thresholds.

Record query/rule, sample event, alert screenshot, expected versus actual result, triage verdict and cleanup. Link investigation reports after completion.
