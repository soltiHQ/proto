---
title: Production boundaries
description: Understand what the wire schema guarantees and what each integration or deployment must decide before production.
---

# Production boundaries

Contracts makes message and service boundaries explicit. It does not make every runtime, storage, security, or scheduling decision for applications that use those messages.

## Separate schema guarantees from deployment policy

| Defined by Contracts | Owned elsewhere |
|---|---|
| RPC names, directions, request and response shapes | Control-plane address, network topology, and reachability |
| Field numbers, types, optional presence, enums, and `oneof` identities | Authentication, authorization, TLS, and credential transport |
| Desired Task, observed status, and report shapes | Control-plane storage durability and recovery policy |
| Runner capability and selector messages | Runner implementation and tie-breaking among matches |
| Revision and `store_id` semantics | Poll cadence, report cadence, retention windows, and storage capacity |
| Logical Task phases and log-gap events | Agent output buffer size, process isolation, and external-side-effect fencing |
| Raft command and snapshot serialization | Raft transport, encryption, backup, and restore procedures |

Do not claim a deployment property from the presence of a schema field alone.

## Keep the agent unreachable from outside

The agent opens every connection and listens on no control port. A deployment needs no inbound route to an agent for control. It needs an outbound route from the agent to the control plane. Agents authenticate with a bearer token whose issue and rotation the deployment owns. The contract does not use client certificates for agents.

## Treat cancellation as logical state

An increase of `DesiredTask.cancel_epoch` cancels the current runtime. Removing a manifest from the desired state deletes the Task. Both can request a terminal logical outcome while force-aborted task code remains physically active.

If correctness depends on a process having stopped or an external lease having been released, use an implementation-owned confirmation or fencing mechanism. The cancellation response is not that barrier.

## Treat uploaded output as best-effort observation

The agent uploads output with `UploadLogs`. Output the agent drops is marked with `Lagged`, which reports the dropped events and retained bytes. Retention and drop policy belong to the agent; the Solti SDK agent drops the oldest records first when its bounded buffer is full. The schema does not define an output archive or a replay cursor.

Use reported Task status and finished runs for logical outcomes. Use a deployment-owned logging system when complete or durable output is required.

## Compare revisions only with the store

`PollResponse.revision` is ordered only within one `store_id`. A different `store_id` is a different store, and its revision is not comparable with an applied one. Never apply or skip desired state by comparing revisions alone.

## Keep the managed-by label intact

An agent touches only tasks that carry the `solti.io/managed-by` label key. Tasks of another store are orphans and are deleted only when `DesiredState.purge_orphans` is set. Do not remove the label from a desired manifest, and do not set `purge_orphans` unless deleting every foreign-store task on the agent is intended.

## Preserve opaque identities

Do not parse or synthesize:

- Task `uid` values;
- `store_id` values, beyond comparing them for equality.

Store and return them as issued. Keep Task name and UID together whenever deletion and recreation can occur.

## Respect time units

The schema uses several explicit time units:

| Area | Unit |
|---|---|
| Poll uptime | Seconds |
| Poll long-wait | 25 seconds, fixed by the contract |
| Public Task timestamps, timeouts, intervals, and backoff | Milliseconds |
| Internal Raft model timestamps and heartbeat interval | Nanoseconds unless the field name says `ms` |

Do not infer units from the language's generated integer type. Use the field comment and suffix.

## Protect internal state

`solti.raft.v1` contains secret-bearing fields and complete internal model snapshots. It is not a public API surface.

Do not expose Raft payloads through agent responses, public logs, or unredacted diagnostics. The schema does not provide encryption or redaction.

## Check before deployment

- Pin one exact Contracts release and generate all imports from it.
- Pin generator and runtime versions independently.
- Run `AgentService` on the control plane only. Give agents an outbound route to it.
- Configure bearer-token issue, authorization, TLS, and network reachability.
- Define retry and deadline policy for every RPC, and honor `RetryInfo`.
- Treat Task cancellation, log loss, and capability freshness according to their documented limits.
- Protect Raft logs and snapshots as internal secret-bearing state.
- Test schema generation, consumer compilation, and client/server interoperability together.

Read [Common mistakes](common-mistakes.md) for failure patterns found at integration boundaries.
