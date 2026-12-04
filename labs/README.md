# Network and web security lab portfolio

Status: study and exercise plans; execution not yet verified. Use only owned or explicitly authorized isolated lab systems.

| Lab | Objective | Evidence required |
|---|---|---|
| NSLookup | DNS record analysis and resolver comparison | A, AAAA, MX, NS, PTR output and interpretation |
| Recon-ng | OSINT workflow and scope management | Workspace, module configuration and sanitized results |
| Ettercap | ARP and network interception concepts | Baseline ARP/ICMP capture and defensive analysis |
| Macof | Switch MAC table exhaustion concepts | Isolated switch behavior observation and port-security discussion |
| DNSChef | DNS proxy and spoofing concepts | Synthetic DNS responses and detection discussion |
| DVWA | Web vulnerability identification | Local test result, root cause, remediation and retest |
| bWAPP | OWASP vulnerability assessment | Local test result, HTTP evidence and mitigation |

Supporting tools: Kali Linux, Wireshark, Burp Suite, Nmap. Document actual versions and use only when performed.

For each lab record: date, scope, objective, environment, methodology, commands actually used, actual output, interpretation, business impact, controls, retest, lessons learned. Never invent results.

## Example starter exercise: DNS

Run `nslookup example.com`, `nslookup -type=MX example.com`, and `nslookup 8.8.8.8`. Record returned values and distinguish resolver address from answer. A missing record is not automatically a vulnerability.

## Web finding template
Finding ID / affected lab / observed behavior / evidence / root cause / severity rationale / technical and business impact / recommended fix / retest outcome. For XSS, consider contextual output encoding; for SQL injection, parameterized queries.

References: [DVWA](https://github.com/digininja/DVWA), [bWAPP](https://sourceforge.net/projects/bwapp/), [OWASP](https://owasp.org/), [Kali tools](https://www.kali.org/tools/).
