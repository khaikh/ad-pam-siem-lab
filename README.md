\# AD / PAM / SIEM Lab



A segmented enterprise security lab built from scratch in VMware Workstation, covering network segmentation, Active Directory, endpoint hardening, privileged access management, and centralized threat detection.



This was built as a hands-on lab project (originally for a Blue Team course), then extended independently to its current, fuller state.



\## Architecture



Four network zones behind an opnSense firewall, default-deny between all of them:



| Zone | Subnet | Host | Role |

|---|---|---|---|

| SERVERS | 192.168.10.0/24 | DC01 (Windows Server 2022) | AD DS, DNS — `cs407.local` |

| CLIENTS | 192.168.20.0/24 | CLIENT01 (Windows 11) | Domain-joined workstation |

| PAM | 192.168.30.0/24 | PAM01 (Ubuntu + Docker) | Guacamole PAM gateway |

| PAM | 192.168.30.0/24 | Wazuh-Server (Ubuntu) | SIEM — Manager/Indexer/Dashboard |

| WAN | — | opnSense | NAT / IDS enforcement point |



!\[Network topology](assets/topology-diagram.png)



\## What's inside



| # | Section | Covers |

|---|---|---|

| 1 | \[Network \& Firewall](01-network-firewall/) | opnSense NGFW, zone segmentation, default-deny firewall rules |

| 2 | \[Active Directory](02-active-directory/) | Domain controller deployment, forest/domain setup |

| 3 | \[Domain Join \& Hardening](03-domain-join-hardening/) | Client domain join, Advanced Audit Policy, DNS logging |

| 4 | \[PAM / Guacamole](04-pam-guacamole/) | Apache Guacamole, LDAP integration, MFA, session recording |

| 5 | \[Client GPO Hardening](05-client-gpo-hardening/) | AppLocker, FGPP, Restricted Groups, CIS-aligned baseline |

| 6 | \[IDS / SIEM](06-ids-siem/) | Suricata custom rules, Wazuh, FIM, correlation, Telegram alerting |



Each section folder has its own README with the relevant configs (sanitized) and a short write-up.



\## Tech stack



`opnSense` · `Active Directory / GPO` · `Apache Guacamole` · `Docker` · `Suricata` · `Wazuh` · `VMware Workstation`



\## Known limitations



Documented honestly rather than hidden:



\- \*\*RPC dynamic port range\*\* left fully open (49152–65535) on the firewall rather than narrowed first — a documented time-constraint trade-off, not an oversight (see \[Section 3](03-domain-join-hardening/)).

\- \*\*AppLocker's Default Rule #3\*\* allows `BUILTIN\\Administrators` to bypass application control — this is a Windows-by-design behavior, not a misconfiguration.

\- \*\*SMBv1\*\* is disabled on the server component only, not fully removed as an optional feature.

\- \*\*Wazuh correlation rule\*\* tuned to a lower, lab-scale threshold (`frequency=2` against a general alert decoder) rather than the originally planned narrower rule — Suricata's own rate-limiting made the stricter version impractical to trigger at this scale.



\## License



MIT — see \[LICENSE](LICENSE).

