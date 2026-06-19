## Plan: Cost-Optimized EC2 Windows Backup

Use a layered AWS-native design for your server in eu-north-1:
- Short-retention frequent incremental snapshots for low RPO (4-6h target)
- Long-retention daily backups for 6-month policy
- Restore runbooks for both full recovery and file-level cherry-pick

This gives the best cost-to-operability balance for your profile (large volumes, low daily change, Windows EC2).

## Options Analysis
1. EBS snapshots with Data Lifecycle Manager
- Pros: lowest cost path, incremental at block level, simple, fast volume restore
- Cons: weaker governance, file-level restore is manual (mount restored volume)
- Best for: cost-first operational backups

2. AWS Backup for EC2/EBS
- Pros: centralized policies, retention lifecycle, vault controls, auditability, cross-account/region copy, restore orchestration
- Cons: slightly more overhead/cost than pure DLM-only setup
- Best for: policy/compliance + easier operations

3. Third-party tools (Veeam/Commvault/Druva)
- Pros: richer granular restore UX, advanced reporting
- Cons: license + infra cost, extra ops overhead
- Best for: strict enterprise features not covered by AWS-native controls

## Recommendation
- Primary: AWS Backup + EBS snapshot lifecycle (hybrid)
- Avoid third-party unless mandated by compliance or tooling standards

## Steps
1. Scope volumes by criticality (dependency: none)
- E and G: highest criticality
- F and D: medium
- C: OS baseline

2. Configure frequent incremental operational snapshots (depends on 1)
- E/F/G: every 6 hours, retain 14 days
- D: daily, retain 14 days
- C: daily or weekly based on patch/rebuild policy
- Outcome: near-point-in-time style recovery without long-retention cost explosion

3. Configure 6-month retention policy in AWS Backup (depends on 1)
- Daily backups retained 180 days for E/F/G/D
- C retained 30-90 days (cost optimization; OS usually rebuildable)
- Outcome: automatic rotation after 6 months

4. Define restore playbooks (parallel with 2 and 3)
- Full restore: recreate volume/instance from backup
- File-level cherry-pick: create temp volume from snapshot, attach, copy required files

5. Add security and reliability controls (depends on 2 and 3)
- Vault encryption with CMK
- Backup notifications and failure alerts
- Optional Vault Lock for immutability
- Optional Windows VSS/application-consistent snapshots for critical workloads

6. Add optional DR copy (decision gate; depends on 3)
- If needed: weekly copy of only E and G to secondary region/account
- Keep D/F/C local-only unless business case justifies copy cost

7. Validate and tune monthly (depends on 4 and 5)
- Test one full restore and one file-level restore
- Track backup storage growth and adjust frequencies by volume

## Verification
1. Full restore drill for E volume to non-prod instance and application validation
2. File-level restore drill (single file and folder) and measure recovery time
3. Confirm automatic expiry at 180 days
4. Simulate backup failure and verify alerting
5. Monthly cost review in Cost Explorer for backup and snapshot line items

## Scope Boundaries
- Included: EC2/EBS incremental backups, daily/near-PIT strategy, 6-month retention, full and file-level restore
- Excluded: database transaction-log PITR design, DR orchestration tooling, third-party deployment

## Cost Optimization Levers
1. Keep 6-hour frequency only on E/F/G (not all volumes)
2. Keep C short retention (30-90d), not 180d unless required
3. Enable cross-region copy only for E/G if DR is required
4. Re-tune after first month based on actual changed-block growth

Plan is saved in session memory and ready for handoff to implementation when you approve.

1. Approve this baseline plan
2. Revise to strict same-region only
3. Revise to include cross-region immutable copy by default