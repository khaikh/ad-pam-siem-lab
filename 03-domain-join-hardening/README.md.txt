# 3. Domain Join & DC Visibility Hardening

CLIENT01 (Windows 11) joined to `cs407.local`, plus three additional measures applied on DC01 afterward to give the domain visibility rather than just functionality.

## Key finding: RPC dynamic port range

Domain join failed with "The RPC server is unavailable" even though LDAP/DNS connectivity had already been verified. Root cause: joining a domain uses RPC beyond the fixed ports already opened — the client contacts the RPC endpoint mapper on port 135, which then hands off to a **dynamic** port (49152–65535 by default). Only port 135 itself had been opened.

**Fix applied:** the full dynamic range was opened on the firewall to complete the join.

**Documented trade-off:** this is a wide attack surface (~16,000 ports). The production-correct approach is to first constrain the DC's own dynamic port range via registry/`netsh` to a small window (~100 ports) and only open that narrow range — reducing exposure by roughly two orders of magnitude. Left as the wide range here due to project time constraints; noted as a known limitation rather than fixed.

## Additional hardening applied on DC01

- **Guest account disabled and renamed** (to `NoAccess`) via Default Domain Policy — CIS Benchmark Level 1 baseline requirement.
- **Advanced Audit Policy Configuration** — Success + Failure enabled for Credential Validation, User Account Management, Logon, Logoff (Success only), File System, Policy Change, and Sensitive Privilege Use. This is what gives Section 6's SIEM layer something meaningful to ingest from DC01.
- **DNS debug logging enabled** on DC01 (also the domain's DNS server) — full query/response logging, capped at 50 MB. DNS is typically the first thing any activity on a network touches, malicious or not, which makes it a primary source for retrospective threat hunting.

## Screenshots

- Failed vs. successful connectivity test (ping vs. `Test-NetConnection -Port 389`)
- RPC dynamic port range added to the firewall alias
- Advanced Audit Policy categories enabled
- DNS Debug Logging configuration