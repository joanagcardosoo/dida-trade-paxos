# dida-trade — Technical Report

## 1. Context and objective

dida-trade is an academic distributed trading application that explores how multiple replicas can agree on the order of operations without relying on a single centralized ordering server.

Users hold currency and stock, submit buy and sell orders, and query their balances. Matching orders are processed according to a shared execution history.

The project implements the five development stages specified in the assignment, culminating in dynamic membership.

## 2. Architecture

The system consists of three main components:

- **Clients:** submit trading requests to replicas and receive responses.
- **Servers:** maintain replicated application state, participate in consensus and execute decided operations.
- **Console:** controls configuration changes and simulated failure conditions.

The components communicate through gRPC and share message definitions expressed in Protocol Buffers.

Each replica has a local Paxos log. Consensus determines which operation belongs in each log slot; execution applies decided operations to the trading state in order.

## 3. Consensus and recovery

### Paxos and quorum validation

A consensus decision must be supported by positive responses from a quorum of distinct acceptors. Communication failures, pending responses and duplicate replies do not constitute additional votes.

The implementation separates accepted values from learned decisions and recovers previously accepted values when a new ballot is prepared.

### Multi-Paxos

Preparing every log slot separately adds unnecessary communication overhead when the leader remains unchanged.

Multi-Paxos reuses preparation across multiple slots. The implementation recovers accepted entries from previous ballots, preserves their ordering constraints and allows multiple consensus instances to progress concurrently.

A bounded pipeline limits outstanding work. Although consensus decisions can finish out of order, replicas execute operations only when the preceding log prefix is available.

Explicit wakeups coordinate the main loop with incoming messages and asynchronous responses, rather than continuously polling for work.

### Fast Paxos

Fast Paxos provides an alternative decision path, using a larger quorum to reduce latency in favorable executions.

When competing proposals prevent a fast decision, the system transitions to recovery using a later ballot. Recovery must preserve values that could already have been chosen.

## 4. Causal consistency

Balance queries do not always need to consume a new consensus log slot.

The client tracks the index of the operations it has observed. A replica can answer a balance query from local state once it reaches the required index.

The balance and its associated index must be obtained consistently. Updates to application state and publication of execution progress are coordinated to avoid returning an outdated state to a client that has already observed a newer operation.

This provides causal consistency rather than general linearizability for local balance reads.

## 5. Dynamic membership and Vertical Paxos

The system supports predefined configuration changes in which the set of acceptors is modified.

Before a new configuration starts accepting new client operations, the leader transfers the relevant accepted history to the incoming acceptors. Completion requires positive quorum evidence from the new group.

Preparation and activation are treated as separate stages. This prevents new operations from being proposed while membership transfer remains incomplete.

Interrupted state transfers require particular care: recovery must account for decisions made during the unfinished transition, not just the previously completed configuration.

The implementation supports recovery across the prescribed configuration changes and automatic continuation in selected recovery scenarios.

## 6. Validation and limitations

Validation combines standalone Java checks, Python-driven gRPC scenarios and shell-based integration tests.

The test suite covers quorum handling, overlapping consensus instances, ordered execution, causal reads, configuration changes and interrupted state transfers.

The original submission report records the observed results. The portfolio version successfully built on 23 December 2026 using Java 22.0.2 and Maven 3.6.3 under WSL. The full integration suite was not rerun.

The implementation uses in-memory state, predefined configurations and full-history state transfer. Durable restart recovery, arbitrary membership changes and production-grade security are outside its scope.

## 7. My Contributions

This project was developed collaboratively by Filip Dubjak, Cátia Zharko and Joana Cardoso. My work focused on consensus correctness, efficient replication and fault-tolerant reconfiguration.

- Implemented Phase 2 quorum validation based on distinct positive acknowledgments.
- Developed Multi-Paxos recovery and pipelining, supporting concurrent consensus instances with ordered execution.
- Corrected synchronization and response-index publication for causally consistent balance queries.
- Implemented dynamic membership and state transfer across changing acceptor configurations.
- Developed recovery mechanisms for interrupted state transfers.
- Contributed to automatic recovery in Schedule C.
- Replaced main-loop polling with explicit wakeups.
- Developed automated validation for consensus, concurrency, causal consistency and membership changes.

## 8. Academic context and attribution

This project was developed for Design and Implementation of Distributed Applications at Instituto Superior Técnico in 2026/2027.

The original scientific report, including the individual authorship declaration and AI usage statement, is retained in `report/report.tex`.
