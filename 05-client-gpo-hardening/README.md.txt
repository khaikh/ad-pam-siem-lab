# 5. Client Hardening via Group Policy

CLIENT01 moved into a dedicated `Workstations` OU, with a `Client-Security-Baseline` GPO enforcing a centrally managed configuration the user cannot override locally.

## Key decisions

- **Account Policies set in Default Domain Policy, not the OU-linked GPO.** This is a documented, long-standing Windows behavior: for domain accounts, Password Policy / Account Lockout Policy / Kerberos Policy only take effect from a GPO linked at the domain root. An OU-linked GPO setting these only affects the local SAM database of machines in that OU — it silently does nothing for domain accounts.
- **Loopback Processing (Merge mode)** used for the enforced wallpaper — ensures User Configuration settings apply based on the *machine's* OU rather than the logged-in user's own OU, which matters for any shared or multi-user workstation. Merge (not Replace) was chosen so the user's other legitimate settings aren't wiped.
- **USB storage restricted at the access level, not the device level** — the drive still mounts and gets a letter, but read/write is denied. Confirmed at the registry level (`Deny_All : 1`), not just assumed from the GPO setting.
- **Restricted Groups used to lock local Administrators membership** — Windows fully replaces the group's contents with what's defined in the GPO on apply, so membership can't silently drift over time from manual ad-hoc additions.
- **Fine-Grained Password Policy (PSO)** applied to an `IT-Admins` security group with a stricter policy (15-char minimum) than the domain default — since Account Policies can't be scoped per-OU, Microsoft's PSO object is the actual mechanism for differentiated password policy by risk tier.
- **AppLocker enforced, not just audited** — default rules created, then explicitly switched from Audit-only to Enforce; tested by attempting execution from `Downloads`, confirmed both blocked and logged (Event ID 8004).

## Known limitation

**AppLocker's Default Rule #3** allows `BUILTIN\Administrators` to bypass all restrictions. This is Windows' documented default behavior, not a misconfiguration — noted here rather than attempted to be worked around.

## Screenshots

- RSoP report confirming both `Client-Security-Baseline` and `Default Domain Policy` applied
- AppLocker enforcement blocking an unauthorized executable
- Restricted Groups membership before/after