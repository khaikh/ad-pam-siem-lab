# 6. Network IDS + Centralized SIEM

Suricata (IDS mode) on opnSense, feeding a dedicated Wazuh Server (Manager/Indexer/Dashboard) via a Wazuh agent. Extended with host-level agents, File Integrity Monitoring, custom detection rules, a correlation rule, custom dashboards, and Telegram alerting.

## Pipeline

```
Network traffic (CLIENTS ↔ SERVERS)
    → opnSense / Suricata (IDS, detection-only)
    → eve.json
    → Wazuh Agent
    → Wazuh Server (Manager + Indexer)
    → Wazuh Dashboard
```

## Key decisions

- **IDS mode, not IPS.** Suricata inspects and alerts but never blocks live traffic — appropriate for a lab where breaking traffic flow is a bigger risk than a missed block.
- **URLhaus over broader rulesets (ET Open, Snort VRT).** Every URLhaus entry is manually verified before listing, which keeps false positives low for a small network where every alert gets individually reviewed. Updated hourly.
- **Bridged networking for the Wazuh Server**, not NAT — chosen specifically after the NAT-related outbound TCP issues already seen on PAM01, for a more reliable install-time internet connection.
- **Host-level agents extended to DC01, CLIENT01, and PAM01**, not just opnSense — network IDS alone has no visibility into what happens *inside* a machine (e.g. an AppLocker block event only exists in the local Windows Event Viewer without an agent).
- **File Integrity Monitoring scoped to four AD-critical paths on DC01** (NTDS, SAM/SECURITY/SYSTEM hives, `drivers\etc`, SYSVOL) rather than the whole filesystem, to keep signal-to-noise usable — mapped against specific MITRE ATT&CK techniques (T1003.003, T1565.001, T1484.001).
- **Four custom Suricata rules** (SSH brute force, Nmap-style scan, LDAP enumeration, RDP brute force), SID range 1000001–1000004, reserved specifically so they never collide with an installed ruleset.

## Known limitation: correlation rule threshold

The Wazuh correlation rule was originally planned at `frequency="8"` against one specific local SID within a 300-second window. In practice, Suricata's own per-rule `threshold` clause already rate-limits alert output to roughly once every 60 seconds — making 8 repeats of one narrow rule within 5 minutes unrealistic to generate at lab scale. Adjusted to match the general Suricata alert decoder (`if_matched_sid 86601`) at `frequency=2` instead. Documented here as a lab-scale adjustment, not a production tuning recommendation.

## Files

- `local.rules` — the four custom Suricata detection rules
- `local_rules.xml` — the Wazuh correlation rule (ID 100100)

## Screenshots

- Wazuh Dashboard, 4 active agents (opnSense, DC01, CLIENT01, PAM01)
- FIM test — added/modified/deleted events attributed to a user
- Suricata alert confirmed end-to-end via `data.alert.signature_id` search
- Custom dashboard: alerts over time, top source IPs, alert signatures
- Telegram notification for a level 10+ alert