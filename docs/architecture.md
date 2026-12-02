# Lab Architecture

## Overview

```mermaid
flowchart LR
    subgraph lab["Isolated Docker network (172.28.0.0/24, internal: true — no internet, no LAN route)"]
        TB["toolbox (.20)\nnmap, redis-cli,\nsmbclient, curl"]
        DVWA["dvwa (.10)\n+ mariadb (.9)"]
        JS["juice-shop (.11)"]
        SMB["samba 4.6.3 (.12)\nCVE-2017-7494"]
        R["redis 4.0.14 (.13)\nno password"]
        TC["tomcat 8 (.14)\ndefault creds"]
    end

    OV["OpenVAS scanner\n(Greenbone CE containers)\njoins the lab network"]

    OV -- "Full and fast scan" --> DVWA & JS & SMB & R & TC
    TB -- "manual verification" --> SMB & R & TC
    GSA["Greenbone Web UI\nhttps://127.0.0.1:9392\n(host-only)"] --> OV
```

## Components

| Component | Role |
|---|---|
| **vapt-lab-net** | Isolated Docker bridge network, `internal: true` — containers on it cannot reach the internet or the host's LAN |
| **Target containers** | DVWA, Juice Shop, Samba 4.6.3, Redis 4.0.14, Tomcat 8 — each a known-vulnerable version from its own vendor/Vulhub image, not a repackaged "Metasploitable" image |
| **toolbox** | A small Alpine container (nmap, curl, redis-cli, smbclient) used for manual verification, playing the "attacker" role from inside the isolated network |
| **Greenbone Community Edition** | The official OpenVAS containers (manager, scanner, web UI). Only the web UI port (9392) is published, and only to `127.0.0.1` on the host |

## Why this design

- **No VM software needed** — everything is Docker, which was already installed for the Wazuh lab, so no new hypervisor or licence was required.
- **No internet exposure** — the target network is `internal: true`; a misconfigured or genuinely-exploited target cannot reach out.
- **Vendor/Vulhub images, not unofficial "Metasploitable" repacks** — each target's Dockerfile/compose source was read before use (DVWA's own repo, OWASP Juice Shop, Vulhub's maintained vulnerable-service images).
- **Wazuh was stopped, not deleted** — stopping the Project 1 Wazuh containers freed enough RAM for the OpenVAS scan engine and its multi-GB vulnerability-test/CVE database; the containers and their data were restarted afterwards.

## Data flow for the scan

1. The Greenbone `ospd-openvas` container is attached to both its own default network and the isolated `vapt-lab-net`, so it can reach the targets without exposing them.
2. A scan task (profile: "Full and fast", full IANA TCP port list) is created against all 6 target IPs via the GMP API (`gvm-cli` over the manager's Unix socket).
3. Results are stored by `gvmd` and retrieved as an XML report, then parsed to rank findings by CVSS severity.
4. The top findings are independently re-verified from the `toolbox` container using the service's own client tools, not the scanner.
