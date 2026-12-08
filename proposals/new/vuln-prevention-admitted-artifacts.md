# Proposal: Do not block images that already passed vulnerability prevention

Author: Yevhenii Hyzyla / [@hyzyla](https://github.com/hyzyla)

Discussion: https://github.com/goharbor/harbor/issues/24548

## Abstract

We'd like to add an opt-in project setting: once a digest passes "Prevent vulnerable images from running", Harbor keeps it pullable. New digests would still get the full check.

## Background

The check runs on every pull, but scan results can change over time. When a rescan finds a new CVE in an image that already runs, Harbor refuses all new pulls of it. Then an HPA scale-up, a node replacement or a pod eviction might end in `ImagePullBackOff`. Nobody deployed anything, but the service can't scale.

We can use the CVE allowlist as a workaround, but it's manual and opens the CVE for the whole project. We can also turn the setting off, but then we lose the protection.

## Proposal

When the new setting is on:

- A pull that passes the check marks the digest as admitted.
- Later pulls of an admitted digest skip the check. Other digests still get the full check, as today.
- Rescans and webhooks still report new CVEs, so teams still learn about them.
- A project admin can remove the mark from a digest if they need to stop it.
- Turning the setting on starts a one-time job. It admits the artifacts whose latest scan passes today, and lists the ones it didn't admit.

## Non-Goals

- We don't want a bypass for users, robots or admins.
- Nothing changes when the setting is off.

## Rationale

We looked at a few other options:

- A robot permission that skips the check. It's simpler, but it would remove the protection for the whole cluster.
- A manual label or a per-digest allowlist. It would need an extra step for every release.
- The existing `pull_time`. We don't think it's reliable here: it updates in the background, and the scanner's own pull can set it.

## Compatibility

The setting is off by default. We'd need one migration: a nullable timestamp on the artifact, or a small separate table.

## Implementation

We can implement it: the migration, the middleware change, the setting in the API and UI, the one-time job, and tests.

## Open issues

- Would you prefer a column on `artifact` or a separate table?
- Should the job run again when the policy severity changes?
