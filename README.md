# Case 001 — Localhost Baseline (Mac mini, macOS 12.7.6)

**Analyst:** Dante Hill  
**Host:** Dantes-Mac-mini  
**Date (local):** $(date)  
**Scope:** Baseline local services, ambient traffic, and running processes.

---

## 1) Executive Summary
No malicious activity observed during a 60-second loopback capture. Limited open ports expected for macOS services.

## 2) Key Findings
- **Open ports (localhost):** see `01_nmap_localhost.txt`
- **Packet capture:** `02_lo0_60s.pcapng` (typical mDNS/NBNS/SMB discovery)
- **Listening processes:** `03_processes_listening.json`

## 3) Evidence Notes
- mDNS (`_ipp._tcp.local`, `_printer._tcp.local`) and NBNS `WORKGROUP<1d>` queries are typical for Apple printing/SMB discovery.
- If SMB/File Sharing is disabled, port 445 should close on re-scan.

## 4) Recommendations
- Keep firewall enabled (it is).
- Disable SMB sharing when not needed.
- Re-baseline after any major changes (new DAW plugins, OS updates).

## 5) Commands Run (for reproducibility)
\`\`\`bash
nmap -sV -Pn -oN 01_nmap_localhost.txt localhost
tshark -i lo0 -a duration:60 -w 02_lo0_60s.pcapng
osqueryi --json "SELECT p.pid, p.name, p.path, p.cmdline, lp.port, lp.protocol FROM processes p LEFT JOIN listening_ports lp USING(pid) ORDER BY lp.port;" | jq '.' > 03_processes_listening.json
\`\`\`

## 6) Triage Checklist (quick)
- [ ] Unexpected open ports?
- [ ] Unknown process listening?
- [ ] Odd destinations in pcap?
- [ ] New unsigned binaries (if checked with osquery signature table)?

