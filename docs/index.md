---
title: Solti API Contracts
description: Use the versioned Protobuf boundary for agent pull control, Task resources, runner capabilities, and internal Raft state.
---

# Solti API Contracts

This repository is the canonical, implementation-neutral schema for communication between Solti components.
It defines the agent control API and the internal state format used by the control plane.
Consumers generate language bindings from one exact repository release.

## Choose the contract you need

| Package | Audience | Contract |
|---|---|---|
| `solti.agent.v1` | Agents and control planes | `AgentService`: poll for desired state, report observed state, upload logs. Also the runner and workload capability types. |
| `solti.task.v1` | Agents and control planes | Task resource and status types, execution policies, and output event types. It declares no service. |
| `solti.raft.v1` | Control-plane internals only | Encode replicated FSM commands and full Raft snapshots. |

The first two packages are public contracts. `solti.raft.v1` is an internal persistence contract and must not be exposed as an agent API.

## Follow the shortest path

If this is your first time here:

1. Read the [contract model](contract-model.md) to see the connection direction.
2. Follow the [quick start](quick-start.md) to pin and validate one schema snapshot.
3. Use [Generate bindings](generate-bindings.md) for Rust or Go generation.
4. Open the guide for the package or workflow you implement.

| You need to | Continue with |
|---|---|
| Poll, report, and upload logs as an agent | [Agent control](agent-control.md) |
| Describe desired Task state | [Task resources](task-resources.md) |
| Configure retries, timeouts, and restart behavior | [Execution policies](execution-policies.md) |
| Select a workload, runner, and slot policy | [Workloads and routing](workloads-and-routing.md) |
| Read reported status, runs, and output | [Task observation](task-observation.md) |
| Handle gRPC failures and pause hints | [Agent API errors](task-errors.md) |
| Implement Raft persistence inside the control plane | [Internal Raft state](raft-state.md) |
| Prepare an integration for deployment | [Production boundaries](production-boundaries.md) |

## Use the schema as the exact reference

This guide explains relationships, workflows, and operational boundaries. The `.proto` files from the same repository release remain the exact source for RPC signatures, field types, field numbers, enum values, reserved identities, and message comments:

- [`solti/agent/v1/service.proto`](../solti/agent/v1/service.proto)
- [`solti/agent/v1/types.proto`](../solti/agent/v1/types.proto)
- [`solti/task/v1/types.proto`](../solti/task/v1/types.proto)
- [`solti/raft/v1/raft.proto`](../solti/raft/v1/raft.proto)

Do not combine generated packages from different repository releases. Do not use a moving branch as a production dependency.

## Related projects

- [Solti SDK](https://github.com/soltiHQ/sdk)
- [Podium](https://github.com/soltiHQ/podium)
- [Taskvisor](https://github.com/soltiHQ/taskvisor)

Check the pinned Contracts dependency in the exact project release you are integrating.
