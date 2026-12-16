---
title: Upgrading PostgreSQL to a newer major version
description: Upgrade a Civo managed PostgreSQL database in place to a newer major version, now or at a time you choose, using the Civo CLI, Terraform or the API.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<head>
  <title>Upgrading PostgreSQL to a Newer Major Version | Civo Documentation</title>
</head>

A Civo managed PostgreSQL database can be upgraded in place to a newer major version, for example from PostgreSQL 17 to 18. The database keeps its data, endpoint, credentials, firewall and backups configuration. You decide when it happens: start the upgrade now, or schedule it for a quiet hour.

:::note
Databases on PostgreSQL 14 cannot be upgraded in place. Follow [Migrating Your Database from PostgreSQL 14 to PostgreSQL 17](./migrate-from-14-to-17.md) instead.
:::

## What happens during an upgrade

1. Pre-flight checks run before anything changes. They confirm, among other things, that the database is ready, that the target version is newer and offered in the region, and that every extension you enabled exists for the target version. If a check fails, nothing is upgraded and the response tells you what to fix.
2. A backup of the database is taken and kept. It is normally named `pre-upgrade-pg<version>`; the name carries a suffix when an earlier attempt kept its backup, so use the name the CLI or the API reports. The backup counts against your snapshot quota and is yours to delete once you no longer need it.
3. The database stops for a few minutes while its data is upgraded.
4. The database starts on the new version. Replicas re-sync afterwards; until they are back there is no high availability and no read-only endpoint.

Things to know before you start:

- **There is no downgrade.** The only way back is a new database built from the pre-upgrade backup. See [Going back to the previous version](#going-back-to-the-previous-version) before you commit.
- Point-in-time restore starts again from the first backup taken on the new version. Moments before the upgrade can only be reached through the pre-upgrade backup.
- Test your application against the new version first. Forking the database and upgrading the fork is a safe way to do it.

## Checking that a database can be upgraded

<Tabs groupId="upgrade-postgresql">
<TabItem value="cli" label="Civo CLI">

`civo database show` lists the versions the database can move to as `Major Upgrades Available`. Run the pre-flight checks without changing anything with `--dry-run`:

```bash
civo database upgrade postgres-demo --postgres-version 18 --dry-run
```

Every check is printed with its result, and the command exits with an error when one fails, so it also works in scripts.

</TabItem>
<TabItem value="api" label="API">

The database reports the versions it can move to as `majorUpgradesAvailable`. Run the pre-flight checks without changing anything with `validate_only`:

```bash
curl -X POST "https://api.civo.com/v3alpha1/databases/$DATABASE_ID/upgrade-version" \
  -H "Authorization: bearer $CIVO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_version": "18", "validate_only": true, "region": "lon1"}'
```

The response lists every check under `checks`, each with `passed` and, when it failed, a `message`.

</TabItem>
</Tabs>

## Upgrading now

<Tabs groupId="upgrade-postgresql">
<TabItem value="cli" label="Civo CLI">

```bash
civo database upgrade postgres-demo --postgres-version 18
```

The CLI runs the checks, explains what the upgrade does and asks for confirmation. Follow the progress with `civo database show postgres-demo`: `Version Upgrade` goes through `BackingUp`, `Upgrading` and `Finalizing`, and ends on `Completed` or on `Failed` with a message.

</TabItem>
<TabItem value="terraform" label="Terraform">

Change the `version` of the `civo_database` resource and apply:

```terraform
resource "civo_database" "postgres_demo" {
  name    = "postgres-demo"
  size    = "g3.db.small"
  nodes   = 3
  engine  = "PostgreSQL"
  version = "18" # was "17"
}
```

The apply waits until the upgrade is over. It fails without changing anything when a pre-flight check fails.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -X POST "https://api.civo.com/v3alpha1/databases/$DATABASE_ID/upgrade-version" \
  -H "Authorization: bearer $CIVO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_version": "18", "region": "lon1"}'
```

The response reports `started` and the `backupName`. Follow the progress in the `versionUpgrade` field of the database: its `phase` goes through `BackingUp`, `Upgrading` and `Finalizing`, and ends on `Completed` or on `Failed` with a `message`.

</TabItem>
</Tabs>

## Scheduling the upgrade

An upgrade can be scheduled up to 30 days ahead. The pre-flight checks run when you schedule it. The backup and the upgrade happen at the time you chose, and nothing about the database changes before then. The snapshot quota for the pre-upgrade backup is reserved as soon as the upgrade is scheduled.

Scheduling and cancelling are available in the Civo CLI and the API. Terraform cannot schedule or cancel an upgrade: changing `version` upgrades the database when you apply.

<Tabs groupId="upgrade-postgresql">
<TabItem value="cli" label="Civo CLI">

Give the time with `--at`, in RFC 3339:

```bash
civo database upgrade postgres-demo --postgres-version 18 --at 2026-12-06T02:00:00Z
```

`civo database show` then reports `Version Upgrade` as `Scheduled` with its time.

Running the command again replaces the schedule: with another `--at` the upgrade moves, without `--at` it starts now.

</TabItem>
<TabItem value="api" label="API">

Give the time as `scheduled_at`:

```bash
curl -X POST "https://api.civo.com/v3alpha1/databases/$DATABASE_ID/upgrade-version" \
  -H "Authorization: bearer $CIVO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_version": "18", "scheduled_at": "2026-12-06T02:00:00Z", "region": "lon1"}'
```

The database then reports a `versionUpgrade` with the phase `Scheduled` and its `scheduledAt`.

Sending the request again replaces the schedule: with another `scheduled_at` the upgrade moves, without it the upgrade starts now.

</TabItem>
</Tabs>

## Cancelling a scheduled upgrade

A scheduled upgrade can be cancelled until it starts. The reserved snapshot quota is released. An upgrade that has started cannot be cancelled.

<Tabs groupId="upgrade-postgresql">
<TabItem value="cli" label="Civo CLI">

```bash
civo database upgrade postgres-demo --cancel
```

</TabItem>
<TabItem value="api" label="API">

```bash
curl -X DELETE "https://api.civo.com/v3alpha1/databases/$DATABASE_ID/upgrade-version?region=lon1" \
  -H "Authorization: bearer $CIVO_TOKEN"
```

</TabItem>
</Tabs>

## If an upgrade fails

A failed upgrade is reported as `Failed` with a message explaining why. The pre-upgrade backup is kept. Once the cause is fixed you can request the upgrade again. If you need the data as it was before the attempt, see [Going back to the previous version](#going-back-to-the-previous-version).

## Going back to the previous version

An upgraded database cannot be moved back to its previous version. The data as it was before the upgrade is in the pre-upgrade backup, which holds a data directory of the previous PostgreSQL version:

- It cannot be restored in place: `civo database restore --backup` restores onto the upgraded database, which runs the new version.
- Forking with `--target-time` cannot reach it either, because the restore window starts again from the first backup on the new version.
- `civo database fork` takes the latest backup or a point in time, not a named backup.

To get a database on the previous version with the pre-upgrade data, [contact Civo support](https://www.civo.com/contact) with the database and the backup name. Support restores the backup into a new database, next to the upgraded one. Data written after the upgrade is not in that backup. Keep the backup until you are sure you will not need it.
