# LockBit 3.0 — Threat Actor / RaaS Profile

## Profile
The joint CISA/FBI/MS-ISAC advisory AA23-075A describes LockBit 3.0 as a continuation of earlier LockBit versions and an affiliate-based Ransomware-as-a-Service operation. Affiliates deploying the service have used varying TTPs and targeted a broad range of organizations.

## Analytic implications
- Affiliate-based operations can produce variation in initial access, tooling and post-compromise activity.
- A single technique or IOC match is insufficient for confident attribution.
- Defensive analytics should correlate endpoint, identity, network and file activity.

## Confidence and limits
- RaaS / affiliate characterization: High; directly stated in AA23-075A.
- Variation among affiliate TTPs: High; directly stated in AA23-075A.
- Current operational status of infrastructure: Not assessed.
- Attribution of any individual incident: Outside scope.

Primary source: S1, CISA/FBI/MS-ISAC AA23-075A, 16 March 2023.
