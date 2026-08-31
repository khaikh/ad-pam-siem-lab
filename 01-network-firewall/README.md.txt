# 1. Network & Firewall Segmentation

opnSense as the perimeter firewall/router, with four network zones (SERVERS, CLIENTS, PAM, WAN), each on its own VMnet interface. All inter-zone traffic is denied by default; only explicitly allowed connections pass.

## Key decisions

- **Default-deny, not default-allow.** Every interface starts with zero pass rules. Access is added per-port, per-destination, only when a real need exists.
- **Firewall aliases over inline rules.** Related ports are grouped into named aliases (e.g. `AD_DC_PORTS`: 53, 88, 123, 135, 389, 445, 464) so a rule change is a one-line edit rather than a rewrite.
- **Host-scoped rules over subnet-wide rules.** Where a rule's real purpose is "this machine needs that machine," the destination is a `/32` host address, not the full `/24` — even a fully compromised source zone can't pivot to other hosts in the destination zone.
- **ZFS root filesystem on opnSense**, chosen for snapshot/rollback capability on the single device every other zone depends on.

## Known issue: VMware host-adapter / gateway IP conflict

VMware's host virtual adapter was auto-assigned an IP identical to opnSense's gateway address on the same subnet, causing ARP instability that looked like a firewall rule problem. Resolved by disabling the conflicting host adapter. Hypervisor-specific, not a design flaw — documented here since it's easy to misdiagnose.

## Files

- `firewall-aliases.txt` — alias definitions used across zones (sanitized, no internal-only detail)

## Screenshots

- Network topology (zones, subnets, opnSense interfaces)
- Firewall alias configuration example
- pfctl rule verification output