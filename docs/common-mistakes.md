---
title: Common mistakes
description: Avoid version, revision, ownership, routing, observation, and internal-state mistakes when integrating Contracts.
---

# Common mistakes

Most integration failures come from mixing boundaries that look similar on the wire but have different ownership or lifetime rules.

## Using `v1` as an exact dependency version

`solti.task.v1` identifies a wire API generation. It does not select one exact schema snapshot.

Pin a repository release and generate every imported package from that release. Read [Versioning](versioning.md).

## Mixing packages from different releases

`AgentService` imports Task types. Internal Raft state imports both the agent and Task packages. Generating imports from another checkout can create a binding set that never existed as one schema snapshot.

Use one root checkout and one generation invocation per package set.

## Copying schema or generated code into a consumer

Copied `.proto` files create a second source of truth. Committed generated bindings can silently drift from the selected release.

Keep generator configuration in the consumer. Fetch the canonical Contracts release and regenerate into ignored build output during local and CI workflows.

## Comparing a revision without its store

A revision is ordered only within one `store_id`. After a store change, a smaller revision can be the newer desired state.

Send `store_id` and `applied_revision` together in every `Poll` and `Report`. Apply desired state when either differs from the control plane's.

## Treating a poll without desired state as an error

`Poll` is a long-poll. After up to 25 seconds the control plane answers without `desired`. This means nothing changed. Keep the applied state and poll again.

## Expecting a delta in desired state

`DesiredState` is always the complete set. A task of the agent's own store that is absent from it is no longer desired, and the agent deletes it. Tasks without the `solti.io/managed-by` label key and orphans of other stores are not deleted this way.

## Touching tasks the control plane does not own

An agent applies only manifests of its store and deletes only its tasks of the same store. Never delete a task without the `solti.io/managed-by` label key. Do not delete an orphan unless `purge_orphans` is set.

## Dialing an agent

An agent serves no control port. The control plane cannot call it. Deliver every decision as desired state in the answer to a `Poll`.

## Treating a Task name as permanent identity

A name is a stable address. A UID identifies one incarnation under that name.

Keep the UID with run history and log subscriptions. A deleted and recreated Task is not the same incarnation.

## Treating cancellation as physical process exit

`CANCELED` is a logical phase, and an increased `cancel_epoch` only requests it. Force-aborted task code can remain physically active.

Use a separate implementation-owned barrier when physical exit or external lease release is required.

## Treating uploaded logs as an archive

An agent can drop output. It marks the gap with `Lagged`. There is no replay cursor in v1.

Record gaps and use deployment-owned durable logging when complete output is required.

## Confusing runner routing with slot admission

Workload GVK and `runner_selector` choose an eligible runner. `slot` and `admission` coordinate overlap.

A slot is not a runner selector. Runner labels are not a concurrency key.

## Exposing internal Raft messages

`solti.raft.v1` is an internal persistence contract and contains secret-bearing state. It is not a public service schema.

Generate it only for the control-plane persistence boundary and protect logs, snapshots, backups, and diagnostics.

## Parsing human-readable diagnostics

Status messages, `TaskCondition.message`, `TaskReport.apply_error`, and execution `error` strings are readable diagnostics.

Branch on gRPC status codes, `RetryInfo`, condition type/status/reason, enums, and explicit fields instead.
