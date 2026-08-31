# 4. Privileged Access Management — Apache Guacamole

PAM01 (Ubuntu + Docker) runs Apache Guacamole as a clientless RDP gateway, sitting between the CLIENTS zone and the SERVERS zone so no administrative session reaches DC01 directly.

## Key decisions

- **Fully offline build.** PAM01 has no outbound internet access by design — the firewall only permits the specific ports it needs toward DC01 (53, 389, 636, 3389). Docker packages and Guacamole images were pulled on the host machine and transferred in via a VMware Shared Folder.
- **Three-container stack** (guacd, guacamole, PostgreSQL) — matches Guacamole's own official distribution model, so one component crashing doesn't take down the others.
- **LDAP for authentication, PostgreSQL for authorization.** Guacamole's LDAP extension only verifies identity; connection permissions live in a separate PostgreSQL extension, linked only by matching usernames ("layered authentication"). A user authenticated via LDAP gets zero connections until explicitly granted one.
- **Dedicated low-privilege LDAP bind account** (`svc-guacamole-ldap`) — the initial setup bound to AD using the `Administrator` account, meaning Domain Admin credentials sat in the compose file. Replaced with a read-only service account, so a PAM01 compromise no longer means a Domain Admin compromise.
- **TOTP MFA + session recording + clipboard disabled** on every connection profile — the gateway is a single point of failure for every privileged session, so it's treated accordingly.
- **30-day recording retention via cron** — recordings are never auto-deleted by Guacamole itself; unbounded retention both fills the disk and conflicts with data-minimization practice.

## Files

- `docker-compose.yml` — sanitized (all credentials replaced with placeholders, referencing a `.env` file that is not committed)

## Screenshots

- Guacamole stack running (`docker compose ps`)
- LDAP + PostgreSQL layered permission grant
- TOTP enrollment screen
- Session recording folder listing