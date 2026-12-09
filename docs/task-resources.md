---
title: Task resources
description: Describe desired Task state, tell a manifest from stored state, and distinguish cancellation from deletion.
---

# Task resources

A Task is a named desired-state resource that the control plane wants an agent to run. The control plane sends a `TaskManifest` inside `DesiredState` in the answer to `Poll`. The agent runs the task and reports its status with `Report`. No RPC of the agent manages Tasks: the agent serves nothing.

## Follow a Task through the contract

| Step | Message | Carried by |
|---|---|---|
| Desired state | `DesiredTask` with a `TaskManifest` and a `cancel_epoch` | `PollResponse.desired` |
| Observed status | `TaskReport` with name, UID, generation, and `TaskStatus` | `ReportRequest.tasks` |
| Finished attempts | `RunReport` with a `TaskRunInfo` | `ReportRequest.runs` |
| Captured output | `LogRecord` | `UploadLogsRequest.records` |

Read [Agent control](agent-control.md) for the three calls.

## Separate write input from stored state

```text
TaskManifest
├── api_version
├── kind
├── user metadata
└── spec
      │
      └── stored by agent ──► Task
                                  ├── api_version and kind
                                  ├── ObjectMeta
                                  ├── spec
                                  └── status
```

`TaskManifest` contains only user-owned metadata and desired `TaskSpec`. It deliberately excludes agent-owned identity and status. `Task` is the agent's stored form of a manifest. It adds identity, generation, timestamps, and observed status.

`Task.metadata.uid` identifies one resource incarnation. Deleting and recreating the same name produces a different incarnation. `generation` identifies a revision of desired state.

`Task.status.observed_generation` identifies the latest desired generation processed by the controller. A report is not proof that execution has already reached the latest generation the control plane desires.

## Build one manifest

This Protobuf text-format example shows the complete shape of an extension workload:

```protobuf
manifest {
  api_version: "solti.io/v1"
  kind: "Task"
  metadata {
    name: "daily-report"
    labels { key: "team" value: "billing" }
    annotations { key: "owner" value: "reporting-service" }
  }
  spec {
    slot: "billing-report"
    workload {
      api_version: "example.workloads/v1"
      kind: "Report"
      extension {
        spec { raw: "{\"format\":\"pdf\"}" }
      }
    }
    timeout_ms: 30000
    restart: RESTART_POLICY_ON_FAILURE
    backoff {
      jitter: JITTER_POLICY_FULL
      first_ms: 1000
      max_ms: 30000
      factor: 2.0
    }
    admission: ADMISSION_POLICY_QUEUE
    max_retries: 3
    runner_selector {
      match_labels { key: "runtime" value: "extension" }
    }
  }
}
```

`example.workloads/v1`, `Report`, and the labels are illustrative values. A real workload API version and kind must match a pair advertised by the selected runner. The extension `raw` field contains one UTF-8 JSON value.

Read [Execution policies](execution-policies.md) for timeout and restart rules, and [Workloads and routing](workloads-and-routing.md) for workload and runner selection.

## Mark the Task as control-plane managed

Every manifest in `DesiredState` carries the label `solti.io/managed-by=podium.<store_id>`. The agent applies only manifests that carry the label of the current store, and it never touches a task without the `solti.io/managed-by` label key. A task labeled by another store is an orphan. Read [Agent control](agent-control.md) for adoption and purge.

## Distinguish cancel from delete

A control plane stops the current runtime of a Task by increasing `DesiredTask.cancel_epoch`. The manifest stays desired, so reconciliation can start a new runtime. Removing the manifest from `DesiredState` deletes the Task from the agent.

In both cases, a force-aborted logical outcome does not prove that task code has physically stopped. Do not use a cancellation as a process-isolation or external-side-effect barrier.

## Use the exact schema

- [`DesiredState` and `DesiredTask`](../solti/agent/v1/service.proto)
- [`TaskManifest`, `Task`, metadata, and status](../solti/task/v1/types.proto)
