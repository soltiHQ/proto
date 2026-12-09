---
title: Internal Raft state
description: Encode atomic control-plane FSM commands and guarded full-state snapshots without treating them as a public API.
---

# Internal Raft state

`solti.raft.v1` is the internal serialization contract for control-plane Raft state. It declares log-entry and snapshot messages. It does not declare an RPC service and is not part of the public agent API.

Only control-plane code that applies Raft commands or persists and restores FSM snapshots should generate this package.

## Separate incremental commands from full snapshots

```text
state changes ──► Command { repeated Op } ─────────► one atomic Raft log entry

all FSM objects ──► Snapshot { header + collections } ──► compaction or restore
```

Every `Op` in one `Command` applies in a single all-or-nothing transaction on each replica's FSM. Preserve operation order when encoding and applying the repeated field.

`Snapshot` carries the complete set of object collections declared by the schema. `SnapshotHeader` guards the snapshot format before restoration.

## Choose one operation variant

`Op` is a `oneof`. Exactly one mutation variant is selected for each entry in `Command.ops`.

| State area | Operation families |
|---|---|
| Agents | upsert or delete an agent; upsert or delete its stored credential |
| Users and access | upsert or delete users, roles, credentials, and verifiers |
| Sessions | create or delete sessions, delete by user, rotate refresh hash, or revoke |
| Desired delivery | upsert or delete Specs; upsert or delete Rollouts; delete Rollouts by Spec |
| Store identity | upsert the store meta |
| Reported tasks | upsert or delete one reported agent task; delete all reported tasks of an agent |
| Logs | append a batch of log records; delete log records by id |
| Workload schemas | record a workload JSON Schema once per fingerprint |
| Events | notify a transient event, append an event record, or delete matching issue events |

Upsert variants carry full message snapshots. Delete variants carry the target identity or a typed parameter message.

## Understand the persisted models

| Message | Stored purpose |
|---|---|
| `AgentMsg` | Agent poll state, metadata, labels, runner capabilities, and the desired-state revision issued to it and the revision it reported as applied. |
| `AgentCredentialMsg` | Per-agent bearer credential: a derived generation and secret ID, or the raw token of an agent that enrolled without the enrollment secret. |
| `UserMsg` | External subject, profile, direct permissions, and assigned roles. |
| `RoleMsg` | Named permission set. |
| `CredentialMsg` | Authentication mechanism and mechanism-specific secrets. |
| `VerifierMsg` | Verification material associated with a credential. |
| `SessionMsg` | Session ownership, refresh hash, expiration, revocation, and timestamps. |
| `SpecMsg` | Desired task specification, target selection, runner labels, and revision counters. The workload is a GVK, a JSON body, and the fingerprint of the schema it was validated against. Field numbers 7 and 8, and the names `kind_type` and `kind_config`, are reserved: they held the former built-in task kind. |
| `WorkloadSchemaMsg` | One workload JSON Schema keyed by its fingerprint, with the GVK, the first time it was recorded, and the Agent that first sent it. |
| `RolloutMsg` | One Spec's synchronization state on one target agent, with the manifest the agent should run and the revision and cancel epoch that last changed it. |
| `StoreMetaMsg` | The store identity (`store_id`), its creation time, the last issued revision, and the last issued log record id. |
| `AgentTaskMsg` | One task an agent reported, of this store or an orphan of another store, with its status and apply error. |
| `AgentTaskKey` | The agent and task name that identify one reported task. |
| `LogRecordMsg` | One retained log record of an agent task. |
| `LogBatchMsg` | Records to append in one operation. |
| `LogDeleteMsg` | Record ids to delete. |
| `ExecutionRecordMsg` | Retained terminal run observation and its capture provenance. |

`AgentMsg` and `RolloutMsg` no longer carry the agent address and push-attempt state of the former push model. Those field identities are reserved and are not reused.

These messages mirror internal control-plane models. They are not replacements for the public `TaskManifest`, `Task`, or `AgentService` messages.

## Handle special mutation payloads

`SessionRotateRefreshMsg` carries a new refresh-token hash, expiration time and optional producer-captured `updated_at_ns`. It never carries the raw refresh token. The control-plane implementation preserves the stored modification time when replaying a legacy command without that field. A present zero represents the Unix epoch. `SessionMsg` has additive timestamp presence flags for modification, revocation, expiration and creation. They preserve valid epoch instants in snapshots without changing existing scalar fields or their nonzero legacy meaning. A missing zero retains the historical unset interpretation.

`SessionRevokeMsg` identifies the session and its revocation time. The implementation uses that explicit operation time for modification metadata; replicas must not derive persisted metadata from their local clocks.

`EventRecordMsg` carries an activity-event kind and payload. `EventDeleteIssuesMsg` removes issue-ring entries matching both kind and target ID. `event_notify` carries a transient UI refresh event name.

The schema defines the serialized payloads. Ring capacity, event delivery, and subscriber behavior belong to the control-plane implementation.

## Restore only a compatible snapshot

`SnapshotHeader` currently declares:

- `magic = "SOLTI-SNAP"`;
- writer `version = 5`; the current implementation also reads versions 3 and 4.

Validate both fields before applying snapshot contents. This format version is independent of the repository release and the `solti.raft.v1` package suffix.

The declared snapshot collections contain agents, agent credentials, users, roles, credentials, verifiers, sessions, Specs, Rollouts, retained execution observations, workload schemas, the store meta, reported agent tasks, and retained log records. The exact field numbers and types in [`raft.proto`](../solti/raft/v1/raft.proto) are the persistence contract.

## Protect secret-bearing state

The internal messages include credential secrets, verifier material, refresh-token hashes, and the raw bearer tokens of agents that enrolled without the enrollment secret. A derived `AgentCredentialMsg` carries only a generation and a secret ID, from which a holder of the enrollment secret recomputes the token. In particular, `AgentCredentialMsg.token` must never be exposed or logged.

Treat Raft logs, snapshots, diagnostics, backups, and generated debug output as potentially secret-bearing. Encryption, access control, redaction, and key lifecycle are deployment and implementation responsibilities.

## Generate one coherent internal package set

`solti.raft.v1` imports `solti.agent.v1.AgentCapabilities`, `solti.task.v1.TaskManifest` and `solti.task.v1.TaskStatus`, and `google.protobuf.Struct`. Generate those dependencies from the same Contracts checkout and the selected Protobuf runtime.

Do not mix Raft messages from one repository release with public agent types from another. Follow [Generate bindings](generate-bindings.md) and [Versioning](versioning.md).
