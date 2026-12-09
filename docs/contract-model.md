---
title: Contract model
description: See the connection direction, internal Raft data flow, package imports, and ownership boundaries.
---

# Contract model

Contracts defines one public request path and one internal persistence path. The agent opens every connection. The control plane never connects to an agent.

## Follow the public traffic

```text
agent ── Poll ────────► control plane
      ◄─ DesiredState ──┘
agent ── Report ──────► control plane
agent ── UploadLogs ──► control plane
```

`AgentService` is served by the control plane and called only by agents. `Poll` publishes the agent's heartbeat and runner capabilities and returns the desired Tasks. `Report` carries observed Task status and finished runs. `UploadLogs` carries captured output.

Control still flows from the control plane to the agent, as the answer to a `Poll`. The agent listens on no control port. Read [Agent control](agent-control.md) for the call semantics.

The public schema does not require both sides to use the same implementation language. A Rust client and a Go server interoperate when both generate compatible bindings from the same schema snapshot.

## Follow the internal Raft path

```text
control-plane mutation ──► Command ──► Raft log ──► replica FSMs

full FSM state ──────────► Snapshot ──────────────► compaction or restore
```

`solti.raft.v1` declares messages, not an RPC service. `Command` carries one atomic group of state mutations. `Snapshot` carries the full declared FSM state together with a format guard.

This package is internal to the control plane. It is a persistence and replication boundary, not a public agent contract.

## Understand package composition

```text
solti.task.v1

solti.agent.v1 ──► solti.task.v1

solti.raft.v1 ──┬──► solti.agent.v1
                ├──► solti.task.v1
                └──► google.protobuf.Struct
```

Generate every imported package from the same repository release. An agent or control-plane consumer needs `solti.agent.v1` and `solti.task.v1`. An internal Raft consumer needs those two plus its Protobuf well-known-type dependency.

## Keep version markers separate

Several values contain `v1` or `1`, but they do not select the same thing:

- a repository release selects one exact schema snapshot;
- a Protobuf package suffix such as `solti.task.v1` identifies a wire API generation;
- `TaskManifest.api_version` identifies the Task resource API;
- `SnapshotHeader.version` identifies the internal Raft snapshot format.

Read [Versioning](versioning.md) before upgrading any consumer.

## Know who owns behavior outside the wire

Contracts owns message shapes, service signatures, field identities, and documented wire semantics. Generated-code layout belongs to the selected language tools.

The serving application and deployment own storage, agent authentication, authorization, TLS policy, network reachability, runner implementation, and operational limits unless a schema field states otherwise.
See [Production boundaries](production-boundaries.md) for the complete integration checklist.
