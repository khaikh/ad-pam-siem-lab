# 2. Active Directory Domain Controller

DC01 (Windows Server 2022) promoted to the first domain controller of a new forest, `cs407.local`, running AD DS and DNS.

## Key decisions

- **DNS pointed to itself (127.0.0.1) before promotion.** Once a machine becomes a domain controller, domain-aware services expect it to resolve names against itself — pointing at an external resolver first causes promotion warnings and broken domain functions afterward.
- **New forest, not a joined domain.** Since this is the first and only domain controller in the lab, the forest and domain were created from scratch rather than joining existing infrastructure.
- **Forest/domain functional level kept at default (Windows Server 2016).** Already supports every feature the lab needs; raising it would only restrict future flexibility with no practical benefit here.
- **DSRM password set as a distinct credential** from the Administrator password — this is the recovery credential used to boot into Directory Services Restore Mode if AD DS itself becomes unusable.
- **Read-only Domain Controller (RODC) not used** — RODC exists for lower-trust locations like branch offices, which doesn't apply to a single-DC lab forest.

## Screenshots

- AD DS role installation
- Domain Controller Options screen (DNS + Global Catalog checked, RODC unchecked)
- `Get-ADDomain` output confirming `cs407.local`