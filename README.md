# Home SOC Lab

A small, self-built security monitoring lab where I practice log collection, detection, and investigation.

## Goal
Stand up a working SIEM, send real endpoint logs to it, write detections, and document what I find.

## Architecture
> Add a diagram here (draw.io / Excalidraw → export PNG into /docs).

```
[Windows/Linux VM] --logs--> [Wazuh / Splunk Free] --alerts--> [Dashboard]
        ^
        |
 [Attack simulation: Atomic Red Team]
```

## Tools
- Hypervisor: VirtualBox / Proxmox *(pick one)*
- SIEM: Wazuh *(or Splunk Free / Security Onion)*
- Endpoints: Windows 10/11 VM, Ubuntu VM
- Simulation: Atomic Red Team

## Setup steps
1. Install hypervisor and create an isolated network
2. Deploy SIEM server
3. Install agents on endpoints
4. Confirm logs are flowing (screenshot in /docs)

## Detections written
| Detection | MITRE ATT&CK | Result |
|---|---|---|
| Failed-login burst | T1110 | _add_ |
| New local admin created | T1136 | _add_ |

## Findings & lessons learned
- _What worked, what broke, what I'd do differently_

## Next steps
- _Add 2 more detections, build an alert dashboard_

---
*Lab is isolated and contains no real or employer data.*
