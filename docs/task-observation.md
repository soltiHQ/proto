---
title: Task observation
description: Read reported Task status, finished runs, conditions, and uploaded output without mixing their identities or guarantees.
---

# Task observation

Task status, finished runs, and captured output travel in separate calls. Each answers a different question and carries its own identity and loss semantics. All of them flow from the agent to the control plane.

## Choose the observation source

| Need | Call | Identity | Completeness |
|---|---|---|---|
| Current status of tasks | `Report` with `tasks` | Task name, UID, generation | Changes; complete only in a `full` report |
| Attempt history | `Report` with `runs` | Task name and UID | Finished runs only |
| Captured output | `UploadLogs` | Task name and UID | Can have gaps; marked with `Lagged` |

## Read task status

`ReportRequest.tasks` carries one `TaskReport` per changed task: name, UID, generation, and `TaskStatus`. A report with `deleted` set says the task left the agent. A report with `apply_error` says the agent refused that desired manifest; its UID, generation, and status are unset.

A `full` report lists every task of the store. A name that is absent from it is gone. Tasks labeled by another store appear in `orphans`.

## Read desired and observed generations

The stored resource separates desired state from controller observation:

```text
Task.metadata.generation ── desired state revision ──► Task.status.observed_generation
```

When both values match, status describes the current desired generation. When they differ, status still describes an older observed generation.

`TaskStatus.attempt` is the current or latest attempt within `observed_generation`. It is not a global attempt counter across every generation.

## Handle conditions as typed status

Each `TaskCondition` carries:

- `type`, a stable condition identity;
- `status`, with `TRUE`, `FALSE`, or `UNKNOWN`;
- `observed_generation`, which binds the condition to desired state;
- `last_transition_time` in Unix milliseconds;
- `reason`, a stable machine-readable category;
- `message`, a human-readable diagnostic.

Branch on condition type, status, observed generation, and documented reason values. Do not parse `message` for application behavior.

## Bind run history to one incarnation

`ReportRequest.runs` carries finished runs only. Each `RunReport` holds the task name, the task UID, and a `TaskRunInfo` with desired-state `generation`, attempt number, phase, timestamps, optional error and exit code, and the workload GVK captured for that run.

The UID identifies the Task incarnation. Deleting and recreating a Task under the same name produces a different UID, so keep name and UID together.

## Treat captured output as lossy

The agent uploads output with `UploadLogs`. Each `LogRecord` names a task and its UID and holds one event:

| Event | Contract |
|---|---|
| `RunStarted` | Opens one generation and attempt and records its start time. |
| `OutputChunk` | Carries one retained stdout or stderr line without its delimiter. |
| `RunFinished` | Closes one generation and attempt and may include an exit code. |
| `Lagged` | Reports the number of events and retained line bytes the agent dropped. |

`OutputChunk.seq` is strictly increasing within one generation, attempt, and stream. `line` contains exact retained bytes. `truncated = true` means bytes were omitted from the end.

A robust consumer tracks output by Task UID, generation, attempt, stream kind, and sequence:

```text
RunStarted(generation, attempt)
├──► OutputChunk(stdout, seq ...)
├──► OutputChunk(stderr, seq ...)
├──► Lagged(skipped, skipped_bytes) ──► record an observation gap
└──► RunFinished(generation, attempt)
```

Records of one task incarnation arrive in capture order. An agent can drop output and must mark the gap with `Lagged`. The Solti SDK agent drops the oldest records first when its bounded buffer is full; the contract does not require that policy. The contract is not an output archive. A deployment that needs complete output uses its own logging.

## Interpret Task phases

`TaskPhase` records logical lifecycle state:

| Phase | Meaning |
|---|---|
| `UNSPECIFIED` | Zero-value sentinel. It is not a lifecycle state. |
| `PENDING` | Desired generation is stored and awaits runtime observation. |
| `RUNNING` | An attempt has started. |
| `SUCCEEDED` | A successful outcome was recorded. |
| `FAILED` | An attempt, fatal, runtime, or non-cancel-like admission failure was recorded. It does not mean retries are exhausted. |
| `TIMEOUT` | An attempt exceeded its configured deadline. Retry policy can still start another attempt. |
| `CANCELED` | Logical cancellation or a cancel-like admission result was recorded. Physical exit is not implied. |
| `EXHAUSTED` | An eligible failure stopped because restart policy allowed no further attempt or the retry budget was reached. |

`TaskRunInfo.phase` describes one attempt. `TaskStatus.phase` is the latest recorded logical state of the Task. A later retry or reconciliation can start another attempt after a terminal-looking phase.

Use recorded resources and run history for logical outcomes. Do not infer physical process state from a phase alone.

## Use the exact schema

- [`Report`, `UploadLogs`, and their messages](../solti/agent/v1/service.proto)
- [`TaskStatus`, conditions, phases, run history, and output events](../solti/task/v1/types.proto)
