# VAPT Lab — Vulnerability Assessment & Penetration Testing

A hands-on vulnerability-assessment project: an isolated, deliberately vulnerable Docker lab scanned with Greenbone/OpenVAS, with the top findings manually re-verified — the third part of a connected home-lab story alongside [wazuh-home-soc-lab](https://github.com/bharathg2004/wazuh-home-soc-lab) (on-prem SIEM) and [aws-cloud-security-lab](https://github.com/bharathg2004/aws-cloud-security-lab) (cloud security), built alongside a Check Point CCSA R82 certification.

**All testing in this repo was performed against containers I built and owned, on an isolated network with no internet or LAN access. No external systems were accessed or scanned.**

## What this demonstrates

- Designing an isolated test network (Docker, `internal: true`) so vulnerable targets and scanning activity can never reach the internet or the host LAN
- Deploying and operating the Greenbone Community Edition (OpenVAS) vulnerability scanner via its official containers, including changing the default admin credentials
- Running a full vulnerability scan against 6 deliberately vulnerable services (DVWA, OWASP Juice Shop, Samba 4.6.3, Redis 4.0.14, Tomcat 8) and triaging 269 results by CVSS severity
- **Manual verification**: independently confirming the top 3 findings with real client tools (`redis-cli`, `smbclient`, `curl`) rather than trusting the scanner alone — unauthenticated Redis access, an anonymously-writable Samba share on a SambaCry-vulnerable version, and default Tomcat Manager credentials
- Mapping findings to [MITRE ATT&CK](https://attack.mitre.org/) techniques (T1190, T1078.001, T1552, T1021)
- Writing a findings report with evidence, impact, and remediation for each confirmed finding

See [`docs/findings-report.md`](docs/findings-report.md) for the full writeup, and [`docs/architecture.md`](docs/architecture.md) for how the lab is wired together.

## What's in this repo

| Path | What it is |
|---|---|
| `targets/compose.yaml` | The isolated target network and 6 vulnerable services + the toolbox container |
| `targets/toolbox/Dockerfile` | The verification toolbox (nmap, redis-cli, smbclient, curl) |
| `greenbone/compose.lab.yaml` | Override on Greenbone's official compose file — joins the scanner to the isolated network, binds the web UI to localhost only |
| `evidence/` | Raw command output from the manual verification steps and the full OpenVAS XML report |
| `docs/findings-report.md` | The full findings report: evidence, impact, remediation, MITRE mapping |
| `docs/architecture.md` | Lab architecture and data flow |

## Lab setup (summary)

- **Scanner:** Greenbone Community Edition (OpenVAS), official Docker containers, admin credentials rotated from default
- **Targets:** DVWA + MariaDB, OWASP Juice Shop, Samba 4.6.3, Redis 4.0.14, Tomcat 8 — each from its own vendor or the maintained [Vulhub](https://github.com/vulhub/vulhub) project, not a repackaged "Metasploitable" image
- **Network:** a single isolated Docker bridge network (`172.28.0.0/24`), `internal: true` — no route out
- **Scan profile:** OpenVAS "Full and fast" against all 6 hosts and the full IANA TCP port list

To reproduce: `docker compose -f targets/compose.yaml up -d`, then follow [Greenbone's official container docs](https://greenbone.github.io/docs/latest/22.4/container/index.html) for the scanner, apply `compose.lab.yaml` as an override, and create a target/task via the GMP API or web UI against the target subnet.

## Key findings (the useful part)

1. **An automated scan result and a confirmed finding are not the same thing.** OpenVAS flagged 60 "High" severity results; only the 3 independently re-verified with the service's own real client tools were written up as confirmed in the findings report — the same "verify live, don't just trust the tool" discipline carried over from the other two labs.
2. **Version-detected CVEs deserve honest framing.** The Samba SambaCry (CVE-2017-7494) finding is reported as "vulnerable version + confirmed anonymous-write precondition", not as a triggered remote-code-execution exploit, because that RCE step wasn't attempted.
3. **A scanner can sometimes prove more than a version check.** OpenVAS's Tomcat finding actively logged into the Host Manager with the default credentials — stronger evidence than a banner match, and it matched my own manual `curl` verification exactly.
4. **Stopping (not deleting) another lab's containers is a legitimate resource-management move.** The Wazuh SIEM from Project 1 was paused to free RAM for OpenVAS's scan engine, then restarted afterwards with its data intact.

## Certifications

- Check Point Certified Security Administrator (CCSA R82)

## Author

Bharath G — [github.com/bharathg2004](https://github.com/bharathg2004) — [linkedin.com/in/bharathg2004](https://linkedin.com/in/bharathg2004)
