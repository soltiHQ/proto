---
title: Agent API errors
description: Branch on gRPC status codes and the RetryInfo pause hint without parsing diagnostic messages.
---

# Agent API errors

Use the gRPC status code as the top-level machine-readable category. Treat status messages as operator diagnostics, not as a client decision API.

All `AgentService` errors are gRPC statuses. The contract defines no typed error details of its own. The only structured detail is the standard pause hint.

## Handle status categories

| gRPC code | Contract meaning |
|---|---|
| `InvalidArgument` | The request is invalid. |
| `Unauthenticated` | The configured authentication boundary did not accept the bearer token. |
| `PermissionDenied` | The authenticated identity is not allowed to perform the operation. |
| `ResourceExhausted` | A request is too large, or configured service capacity is exhausted. |
| `Unavailable` | The service is shutting down or cannot currently accept work. |
| `Internal` | An unexpected server failure occurred without exposing an internal diagnostic. |

Authentication and authorization policy are deployment-owned. `Unauthenticated` and `PermissionDenied` apply when the control plane enables those boundaries.

## Read the pause hint

On `Unavailable` and `ResourceExhausted`, the control plane can attach `google.rpc.RetryInfo` to the status details. Its delay is the shortest pause before the agent calls again. Use the gRPC status-details mechanism of the selected runtime to decode it.

A status without `RetryInfo` leaves the pause to the agent's own policy.

## Use a deliberate client decision tree

```text
RPC result
├── success ──► continue the poll, report, and upload loop
├── Unavailable / ResourceExhausted ──► wait for RetryInfo if present, then retry
├── InvalidArgument ──► fix the request; do not retry unchanged
├── Unauthenticated / PermissionDenied ──► fix deployment access
└── other status ──► handle by typed code and operation context
```

The schema declares no universal retry policy beyond the pause hint. A poll that ends without `desired` is not an error. It is the normal end of a long-poll.

## Retry reports and uploads safely

`Report` and `UploadLogs` carry state, not commands. A failed call can be repeated: the agent keeps its changes and output until a call succeeds, and sends a `full` report after a reconnect. Output that the agent cannot keep is marked with `Lagged`. See [Agent control](agent-control.md).

## Use the exact schema

- [`AgentService` and its messages](../solti/agent/v1/service.proto)
