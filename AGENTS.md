# Repository agent instructions


## Mandatory Master CI source continuity (2026-12-01)
Before source-dependent work, read [the fleet DNS-independent recovery policy](MASTER_CI_DNS_POLICY.md). If direct GitHub DNS or private-clone authentication fails, use the authorized connector and verified persistent project workspace; do not request a new PAT or repeat DNS troubleshooting. Require exact commit/tree, complete hash-verified bytes, clean checkout, Git fsck and project-specific tests; preserve scope, quota, privacy, history, release and no-Actions/no-CircleCI gates. Policy notice is staged for adoption; do not bypass owner authorization or project-specific restrictions.
