# VAPT Findings Report — Internal Lab Network Assessment

**Status:** Completed (authorized, owned, isolated lab environment)
**Date:** 2026-12-02
**Analyst:** Bharath G
**Scope:** 6 hosts on an isolated, internet-less Docker network (`172.28.0.0/24`), owned and built for this assessment. No external systems were accessed or scanned.

## 1. Executive Summary

A vulnerability scan (Greenbone/OpenVAS Community Edition) was run against 6 deliberately vulnerable hosts, followed by manual verification of the three most exploitable findings to confirm they were real and not scanner false positives. The scan returned 269 results across the 6 hosts, of which 60 were rated High (CVSS ≥ 7.0). Three findings were manually confirmed to grant unauthenticated or default-credential access: an unauthenticated Redis instance, an anonymously-writable Samba share on a Samba build vulnerable to SambaCry (CVE-2017-7494), and a Tomcat Manager application reachable with default credentials.

## 2. Scope and Rules of Engagement

| Item | Detail |
|---|---|
| Targets | 172.28.0.9–14 (MariaDB, DVWA, Juice Shop, Samba 4.6.3, Redis 4.0.14, Tomcat 8) |
| Network | Isolated Docker bridge network, `internal: true` — no route to the internet or the host LAN |
| Authorization | Self-owned lab, built specifically for this test; no third party involved |
| Out of scope | Anything outside the 172.28.0.0/24 lab network |

## 3. Methodology

1. Stood up the targets and an internal attacker/toolbox container on the isolated network.
2. Ran a full-port `nmap -sV` service scan from the toolbox to confirm reachability and fingerprint services.
3. Ran an OpenVAS "Full and fast" scan (all 6 hosts, full IANA TCP port list) using the Greenbone Community Edition containers.
4. Manually re-verified the top findings using independent tools (`redis-cli`, `smbclient`, `curl`) rather than trusting the scanner alone — the same "always verify live" discipline applied in the Wazuh and AWS labs.

## 4. Scan Results Summary

| Severity | Count |
|---|---|
| High (CVSS ≥ 7.0) | 60 |
| Medium (4.0–6.9) | 46 |
| Low | 15 |
| Log / informational | 148 |
| **Total** | **269** |

## 5. Manually Verified Findings

### Finding 1 — Redis 4.0.14: No Authentication Required
**Host:** 172.28.0.13:6379 · **CVSS:** 7.5 (OpenVAS: "Redis Server No Password (TCP)")

**Evidence:** `redis-cli -h 172.28.0.13 CONFIG GET requirepass` returned empty, confirming no password is set. A test key was written, read back, and deleted with no authentication of any kind.

**Impact:** Anyone who can reach port 6379 has full read/write/delete access to the database, and — depending on Redis configuration — potential routes to remote code execution (the scan also flagged several Redis RCE CVEs, e.g. GHSA-39h2-x6c4-6w4c, CVSS 9.8).

**Remediation:** Set `requirepass` (or use Redis ACLs), bind to localhost/private interfaces only, and never expose Redis directly to an untrusted network.

### Finding 2 — Samba 4.6.3: Anonymous Guest Share + SambaCry (CVE-2017-7494)
**Host:** 172.28.0.12:445 · **CVSS:** 9.8 (OpenVAS: "Samba RCE Vulnerability (SambaCry)")

**Evidence:** `smbclient -L //172.28.0.12 -N` (null/anonymous session) listed the `myshare` disk share with no credentials. A file was then written to, listed in, and deleted from that share anonymously — confirming guest write access, which is the delivery path SambaCry abuses (an attacker-writable share lets a malicious shared library be uploaded and then loaded by the server). Full remote-code-execution exploitation was not attempted; this report verifies the precondition (anonymous writable share + vulnerable version) rather than claiming the RCE itself was triggered.

**Impact:** An unauthenticated attacker can write to the share; combined with the vulnerable Samba version (4.6.3, fixed in 4.6.4+), this is a known path to remote code execution as root.

**Remediation:** Upgrade Samba to a patched version, disable guest/anonymous access, and never allow anonymous write to a share on an internet- or LAN-reachable host.

### Finding 3 — Tomcat 8: Default Manager Credentials
**Host:** 172.28.0.14:8080 · **CVSS:** 9.8 (OpenVAS: "Apache Tomcat Manager/Host Manager/Server Status Default/Hardcoded Credentials")

**Evidence:** `GET /manager/html` returned `401 Unauthorized` with no credentials, and `200 OK` with `tomcat:tomcat`. OpenVAS independently confirmed this by actively logging into `/host-manager/html` with the same credentials — not just a version check.

**Impact:** The Tomcat Manager application can deploy WAR files, which is a direct path to remote code execution on the host once logged in.

**Remediation:** Remove or change default credentials in `tomcat-users.xml`, restrict Manager access to trusted IPs, and disable the Manager app entirely where it isn't needed.

## 6. Other Notable High-Severity Findings (scanner-reported, not manually exploited)

- Multiple Samba RCE/privilege-escalation CVEs for 4.6.3 (CVE-2022-45141, CVE-2021-44142, CVE-2018-1050/1057, CVE-2017-14746) — all fixed by upgrading past 4.6.4+.
- Apache Tomcat Ghostcat (AJP RCE) active check flagged on 8009/tcp — CVSS 9.8.
- Multiple Redis RCE/overflow CVEs for 4.0.14, consistent with it being an intentionally outdated build.
- Cleartext HTTP transmission on DVWA (80/tcp) and Tomcat (8080/tcp) — expected for lab targets with no TLS configured.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Observed as |
|---|---|---|
| Exploit Public-Facing Application | T1190 | Samba SambaCry precondition, Tomcat Manager default creds |
| Valid Accounts: Default Credentials | T1078.001 | Tomcat `tomcat:tomcat` |
| Unsecured Credentials | T1552 | Redis with no `requirepass` |
| Remote Services | T1021 | SMB (445) and Tomcat Manager used as access paths |

## 8. Recommendations (priority order)

1. **Set credentials/auth on every exposed service** — Redis `requirepass`, Tomcat Manager non-default password, Samba guest access disabled.
2. **Patch to current versions** — Samba ≥ 4.6.4 (minimum), ideally the latest stable; Tomcat 8 is past end-of-life and should be upgraded to a supported major version.
3. **Network segmentation** — services like Redis and SMB should never be directly reachable from an untrusted network; this lab's own isolation is the pattern to follow.
4. **Least-exposure by default** — disable unused management interfaces (Tomcat Manager, Host Manager) in production.

## 9. Lessons Learned

1. **A scanner finding and a confirmed finding are different things.** OpenVAS flagged 60 "High" results; only the ones independently re-verified with real tools (not just the scanner's own check) were written up as confirmed — the same discipline from the Wazuh and AWS labs ("prove it live, don't just trust the tool").
2. **Version-based detections need honest framing.** The Samba SambaCry finding is a version match, not a triggered exploit; the report says exactly that rather than overstating it.
3. **The scanner itself can provide stronger evidence than expected** — OpenVAS's Tomcat check actively logged in with the default credentials rather than just checking a banner, which is a more convincing proof than a version string alone.
