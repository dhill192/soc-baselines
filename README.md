
# SOC Baselines Monitoring Lab

**Case 001: Localhost Baseline (Mac mini, macOS 12.7.6)**

This project documents a simple host-baselining exercise performed on a local macOS system. The goal was to capture a snapshot of normal local activity by reviewing listening ports, ambient loopback traffic, and active listening processes.

## Overview

Baselining is a basic but useful blue-team habit. Before suspicious behavior can be identified, it helps to know what "normal" looks like on a system.

In this case, I collected and reviewed three types of local evidence:

- Open localhost ports
- A short loopback packet capture
- Processes associated with listening ports

## Executive Summary

No malicious activity was observed during the local baseline review. A localhost scan of the default Nmap top-1000 TCP ports found no open ports, and the 60-second loopback capture showed only normal local discovery-style traffic.

This project was built to practice host-level observation, evidence collection, and documenting normal system behavior in a SOC-style workflow.

## Key Findings

- **Open ports:** documented in `01_nmap_localhost.txt`
- **Packet capture:** saved as `02_lo0_60s.pcapng`
- **Listening processes:** exported to `03_processes_listening.json`

Observed traffic included service discovery behavior such as:

- mDNS
- NBNS
- SMB-related local discovery traffic

These findings were assessed as typical background activity for a macOS host in a local network environment.

## Evidence Notes

### 1. Open Ports

The localhost scan did not identify open TCP ports within Nmap's default top-1000 port range at the time of testing. This suggested there were no commonly exposed local services listening on localhost during the baseline.

### 2. Loopback Packet Capture

The packet capture contained typical local discovery traffic rather than signs of suspicious outbound communication or obvious exploitation attempts.

Examples noted during review:

- `_ipp._tcp.local`
- `_printer._tcp.local`
- `WORKGROUP<1d>` NBNS queries

### 3. Listening Processes

The listening process review helped map open ports back to running processes, which is a useful step when validating whether a service is expected or unfamiliar.

## Recommendations

- Keep the macOS firewall enabled
- Disable SMB or file sharing when not needed
- Re-baseline the system after major software or OS changes
- Re-check any newly opened ports against known installed services

## Tools Used

- `nmap`
- `tshark`
- `osquery`
- `jq`

## Commands Used

```bash
nmap -sV -Pn -oN 01_nmap_localhost.txt localhost

tshark -i lo0 -a duration:60 -w 02_lo0_60s.pcapng

osqueryi --json "
SELECT
  p.pid,
  p.name,
  p.path,
  p.cmdline,
  lp.port,
  lp.protocol
FROM processes p
LEFT JOIN listening_ports lp USING(pid)
ORDER BY lp.port;
" | jq '.' > 03_processes_listening.json
