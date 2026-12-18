# Giji — TODO

What's being worked on and what's next. Owner: Yustina, unless noted otherwise.

## Now

### Jira client certificate auto-renewal — due 2027-02-15
Both bot certificates were renewed manually on 2026-12-18 and are valid until **2027-03-18**.

Done:
- [x] Network path from the cluster to the tools Vault (VPCEP + private DNS zone `vault.tsi-dev.otc-service.com`).
- [x] Vault policy and Kubernetes auth role `giji-cert-renew` (`kubernetes_otcinfra2`) with write access to `secret/jira/autoecobot` and `secret/jira/autoecobot2` only.
- [x] Manual renewal of `gigi_first` and `gigi_second`.

To do:
- [ ] CronJob `giji-cert-renew` (daily): read cert/key from our Vault, run `hv-renew-certificate --renewal-days-before-expiration 30`, `kv patch` `jira_pem`/`jira_key` back.
- [ ] Image with `hv-cert-renew` (package from the tools GitLab).
- [ ] Alert before expiry: the job fails when a certificate has less than 14 days left.
- [ ] Ask tools to enable Jira access for `gigi_second` (the 2FA gate returns 403 for it; Giji currently uses `gigi_first` for Jira).

### Reconcile follow-ups (from the review of the reconcile PR)
- [ ] Reopened PR whose row is in `manual`: log it and/or comment on the Demand instead of ignoring it silently.
- [ ] tests: scenario 12 should assert that the Demand created before the failed row write is cancelled, and that a later run imports a fresh, tracked Demand.
- [ ] tests: cover `_reset_row` matching 0 rows (new Demand cancelled, retried on the next scan).
- [ ] (maybe) Back off re-imports while the DB refuses writes, to avoid a create+cancel pair per run.

## Next

### Jira assignee = PR author
- [ ] Static mapping of GitHub PR authors to Jira users for the squad members (Yustina, Vladi, Sebastian, …).
- [ ] Everyone else (Lukas and authors without a mapping) is assigned to `autoecosquad`.

### Revert PRs
- [ ] Link a revert PR to the Jira ticket of the PR it reverts. Scope to be clarified.

### Jira SLA tracking in Matrix
- [ ] Track SLAs of our Jira tickets and post them to the team Matrix room, with one-click status transitions via reactions. SLA values to be collected.
