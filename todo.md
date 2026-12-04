# Giji - TODO

What's being worked on and what's next. Owner: Yustina, unless noted otherwise.

## Now

### Reconcile follow-ups (from the review of the reconcile PR)
- [ ] Reopened PR whose row is in `manual`: log it and/or comment on the Demand instead of ignoring it silently.
- [ ] tests: scenario 12 should assert that the Demand created before the failed row write is cancelled, and that a later run imports a fresh, tracked Demand.
- [ ] tests: cover `_reset_row` matching 0 rows (new Demand cancelled, retried on the next scan).
- [ ] (maybe) Back off re-imports while the DB refuses writes, to avoid a create+cancel pair per run.

### Jira client certificate auto-renewal — due 2026-12-25
The current Jira mTLS client certificates expire on 2026-12-29.
- [ ] Find out how the certificates are issued and whether renewal can be automated.
- [ ] Automate renewal and the update of the certificates in Vault.
- [ ] Alert before expiry, so a missed renewal doesn't silently stop the import.

## Next

### Jira assignee = PR author
- [ ] Static mapping of GitHub PR authors to Jira users for the squad members (Yustina, Vladi, Sebastian, …).
- [ ] Everyone else (Lukas and authors without a mapping) is assigned to `autoecosquad`.

### Revert PRs
- [ ] Link a revert PR to the Jira ticket of the PR it reverts. Scope to be clarified.
