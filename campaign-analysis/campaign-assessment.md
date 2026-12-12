# Campaign Assessment — LockBit 3.0

## Scope
This is a source-based synthesis of public LockBit 3.0 reporting, not a reconstruction of one named victim intrusion. The primary technical reference is joint advisory AA23-075A.

## Reported behaviours
The advisory describes initial-access methods including exploitation of public-facing applications, phishing, abuse of valid accounts, drive-by compromise and remote access pathways. It also discusses discovery, execution, privilege escalation, lateral movement, exfiltration and impact behaviours.

## Analytic judgments
**AJ-01 — Defensive relevance (Moderate):** LockBit 3.0 reporting is a useful ransomware threat model where organizational exposure makes the risk relevant. Applicability depends on local sector, assets and controls.

**AJ-02 — Behavioural correlation (High):** Correlation across identity, endpoint, network and file telemetry is more defensible than attribution based on a single static IOC. This is an analytic principle derived from the affiliate model and varied TTPs.

**AJ-03 — IOC freshness (High):** Historical indicators require revalidation before operational use because the advisory is a dated snapshot.

## Not established
This report does not claim that every technique occurs in every intrusion, that historical indicators remain active, or that a particular victim was compromised by LockBit.
