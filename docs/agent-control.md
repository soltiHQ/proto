---
title: Agent control
description: Poll for desired state, report observed state, and upload logs over connections that the agent always opens.
---

# Agent control

`solti.agent.v1.AgentService` is the whole control channel between an agent and a control plane. It is served by the control plane and called by the agent. It has three RPCs:

| RPC | Purpose |
|---|---|
| `Poll` | Heartbeat, capability advertisement, and long-poll of the agent's desired state. |
| `Report` | Observed state of the agent's control-plane tasks and their finished runs. |
| `UploadLogs` | Captured task output, in batches. |

## Follow the connection direction

```text
agent ── Poll ────────► control plane
      ◄─ DesiredState ──┘

agent ── Report ──────► control plane
agent ── UploadLogs ──► control plane
```

The agent opens every connection. The control plane never connects to an agent, and the agent listens on no control port.

Control still flows from the control plane to the agent. The control plane decides what should run. The agent receives that decision as the answer to its next `Poll`. Only the direction of the connection changed.

## Poll for desired state

`Poll` is a heartbeat and a long-poll in one call. Each `PollRequest` carries:

- stable agent identity, display name, uptime, operating system, architecture, and platform;
- agent-supplied metadata;
- current runner capabilities in `AgentCapabilities`;
- in `schemas`, the JSON Schemas the control plane asked for in an earlier response;
- `store_id` and `applied_revision`, the desired state the agent last applied.

Before the agent has applied any desired state, `store_id` is empty and `applied_revision` is 0.

The control plane answers at once with the complete `DesiredState` when either condition holds:

- its `store_id` differs from the request's;
- its revision is greater than `applied_revision`.

Otherwise it holds the call for up to 25 seconds, waiting for a change. When the wait ends, it answers without `desired`. The agent then polls again. An agent never receives an older revision than the one it applied.

`PollResponse` always carries the current `store_id` and `revision`, and may carry `want_schemas`. `DesiredState` is always the complete set. It is never a delta.

## Compare revisions only with the store

A revision is a counter of one control-plane store. Revisions increase strictly within that store. `store_id` identifies the store: 32 lowercase hexadecimal characters.

Compare a revision only together with its `store_id`. A different `store_id` means a different store. Revisions of two stores are not ordered, and the new store may issue a smaller number than the agent has applied. This is why a store change alone makes the control plane answer at once.

Do not parse or derive anything from `store_id` beyond comparing it for equality.

## Apply the desired state

`DesiredState.tasks` lists every task the control plane wants on this agent. Each `DesiredTask` carries a `TaskManifest` and a `cancel_epoch`. The manifest carries the label of its store:

```text
solti.io/managed-by=podium.<store_id>
```

The agent follows these rules:

1. Apply every desired manifest. A manifest must carry the label of its store.
2. Delete its tasks of the same store that are no longer desired.
3. Never touch a task without the `solti.io/managed-by` label key. Those tasks belong to someone else.

A task labeled by another store is an orphan. An orphan keeps running. It is reported in full reports and is deleted only when `DesiredState.purge_orphans` is set. A desired manifest with the same name as an orphan adopts it.

If the agent refuses a desired manifest, it reports the refusal in `TaskReport.apply_error` and keeps polling.

## Cancel the current runtime

`DesiredTask.cancel_epoch` requests cancellation without changing the desired manifest. The agent remembers the epoch it first saw for a task and does not act on that first value. When a later value is greater, the agent cancels the task's current runtime. Reconciliation of the desired manifest can then start a new one.

As everywhere in Contracts, cancellation is a logical outcome. It does not prove that task code has physically stopped. See [Production boundaries](production-boundaries.md).

## Report observed state

`ReportRequest` carries the agent id, the `store_id` and `applied_revision` the report refers to, and three lists:

| List | Content |
|---|---|
| `tasks` | Changed task statuses, in batches. An entry can mark a task as `deleted` or carry `apply_error`. |
| `runs` | Finished runs only, each bound to a task name and UID. |
| `orphans` | Tasks labeled by another store. Sent only when `full` is set. |

A report with `full` set is a complete picture of the agent:

- `tasks` contains every task of the store;
- a task name that is absent from `tasks` is gone;
- `orphans` is the complete orphan list.

The agent sends a full report periodically and after a start, a reconnect, a store change, or a newly applied desired state, so the control plane can check every task against that revision. Other reports carry only changes. `ReportResponse` is empty on success.

## Upload logs

`UploadLogsRequest` carries a batch of `LogRecord` values. Each record names a task and its UID and holds one event in `kind`:

| Event | Contract |
|---|---|
| `OutputChunk` | One retained stdout or stderr line without its delimiter. |
| `RunStarted` | Opens one generation and attempt. |
| `RunFinished` | Closes one generation and attempt and may include an exit code. |
| `Lagged` | The agent dropped output before this record. |

Records of one task incarnation are sent in capture order. An agent that drops output must mark the gap with `Lagged`, which carries the number of dropped events and line bytes. How much output an agent keeps is its own policy. The Solti SDK agent uses a bounded buffer and drops the oldest records first.

`Lagged` is a gap in captured output. It is not an error. See [Task observation](task-observation.md) for how to read output events.

## Handle errors

Every RPC reports failure as a gRPC status. Branch on the status code, not on the message.

| gRPC code | Contract meaning |
|---|---|
| `Unauthenticated` | The bearer token is missing or not accepted. |
| `PermissionDenied` | The authenticated identity is not allowed to perform the call. |
| `InvalidArgument` | The request is invalid. Do not retry it unchanged. |
| `ResourceExhausted` | A request is too large, or the control plane is out of capacity. |
| `Unavailable` | The control plane cannot accept the call now. |
| `Internal` | An unexpected failure that exposes no internal diagnostic. |

On `Unavailable` and `ResourceExhausted`, the control plane can add a pause hint as `google.rpc.RetryInfo` in the status details. Wait at least that long before the next call. Without a hint, the retry policy belongs to the agent.

## Authenticate with a bearer token

An agent authenticates with a bearer token sent with each call. The token, its issue, and its rotation are owned by the deployment. Agents do not use client certificates. Transport security for the channel is also a deployment decision.

## Advertise routing capabilities

`AgentCapabilities.runners` contains registered runner instances. Each `RunnerCapability` declares:

- a unique runner name;
- labels matched by `TaskSpec.runner_selector`;
- accepted workload API-version and kind pairs.

A capability snapshot describes what the agent advertises at poll time. It does not itself select a runner for a task. Routing also uses the workload GVK and the optional structured runner selector.

## Exchange workload schemas

A poll's capabilities carry only fingerprints, never schema bodies. A schema body travels in `PollRequest.schemas`, and only after the control plane asks for it. `WorkloadType.schema_fingerprint` is the lowercase hex sha256 of the RFC 8785 canonical JSON of the type's JSON Schema. It is required for placement: a type without a fingerprint cannot be matched to a workload.

The agent requests no schema itself. When the control plane sees a fingerprint it does not hold, it lists it in `PollResponse.want_schemas`. The agent answers in its next `PollRequest.schemas` with one `WorkloadSchema` per requested fingerprint. A schema is sent in response to a request, not unprompted in every poll.

The limits are:

- one schema is at most 64 KiB;
- the control plane accepts only schemas whose fingerprint the same request declares in its capabilities. A schema that no declared workload type references is ignored.

Read [Workloads and routing](workloads-and-routing.md) for selector and slot behavior.

## Keep deployment policy outside the payload

The contract does not define:

- how tokens are issued or rotated;
- TLS identity or trust roots;
- network reachability from the agent to the control plane;
- how the control plane marks silent agents stale;
- how often the agent polls after an answer without `desired`, or how often it sends full reports;
- the size of the agent's output buffer;
- runner tie-breaking when several capabilities match.

Those policies must be agreed by the agent and control-plane deployments.

## Use the exact schema

- [`AgentService`, poll, desired state, report, and log messages](../solti/agent/v1/service.proto)
- [`AgentCapabilities` and runner types](../solti/agent/v1/types.proto)
- [`TaskManifest` and the output event types](../solti/task/v1/types.proto)
