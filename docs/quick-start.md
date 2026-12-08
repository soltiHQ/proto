---
title: Quick start
description: Pin one Contracts release, validate it with Buf, and inspect AgentService.
---

# Quick start

This flow checks out one immutable schema snapshot, compiles it with Buf, and optionally prints the `AgentService` contract without generating language bindings.

## Get one release

You need Git and [Buf](https://buf.build/docs/cli/installation/). Clone the repository, inspect the available release tags, and enter the exact tag your application will consume:

```sh
git clone https://github.com/soltiHQ/proto.git solti-proto
cd solti-proto
git fetch --tags
git tag --list 'v*'
printf 'Contracts release tag: '
read -r SOLTI_PROTO_REF
git checkout --detach "$SOLTI_PROTO_REF"
```

Do not enter `main` or another moving branch. Record the selected tag in the consuming application's dependency or build configuration.

## Validate the schema

Run the checks that do not need another repository revision:

```sh
buf lint
buf build
```

`buf lint` checks the repository's `STANDARD` lint policy. `buf build` resolves imports and compiles every package in this snapshot.

The repository's full CI also checks formatting and compares schema compatibility with `main`.

## Inspect the agent service

With [`grpcurl`](https://github.com/fullstorydev/grpcurl), this command prints the service and its RPCs from the checkout. It makes no network call:

```sh
grpcurl \
  -import-path . \
  -proto solti/agent/v1/service.proto \
  describe solti.agent.v1.AgentService
```

The service is served by the control plane and called by agents. There is no read-only call to make against an agent, because an agent serves no control port. Read [Agent control](agent-control.md) for the calls.

## Generate application bindings

The repository contains schemas rather than checked-in Rust or Go bindings. Continue with [Generate bindings](generate-bindings.md) and generate only the package set needed by the application:

| Integration | Entry schema |
|---|---|
| Agent or control-plane client or server | `solti/agent/v1/service.proto` |
| Internal Raft persistence | `solti/raft/v1/raft.proto` |

Imports must come from the same checkout. Keep the checkout reference and generator versions independently pinned.

## Continue with one workflow

- To poll, report, and upload logs, read [Agent control](agent-control.md).
- To describe desired Task state, read [Task resources](task-resources.md).
- To persist control-plane FSM state, read [Internal Raft state](raft-state.md).
