# dida-trade · Distributed Trading with Paxos

A fault-tolerant distributed trading application developed for Design and Implementation of Distributed Applications at Instituto Superior Técnico (2026/2027).

The system replicates a trading service across multiple servers using Paxos-based consensus, allowing clients to submit buy and sell orders while preserving a consistent execution history.

## Features

- State-machine replication and quorum-based consensus.
- Multi-Paxos recovery and concurrent consensus instances.
- Fast Paxos and collision recovery.
- Causally consistent balance queries.
- Vertical Paxos and dynamic membership.
- State transfer across changing acceptor configurations.
- Automated validation of concurrency, communication failures and recovery.

## Repository guide

| Directory | Responsibility |
| --- | --- |
| `app/` | Interactive trading clients |
| `server/` | Consensus, replicated state and request execution |
| `console/` | Configuration and debugging console |
| `contract/` | Protocol Buffers and gRPC interfaces |
| `configs/` | Replica configurations and quorum definitions |
| `core/` | Trade matching and application state |
| `util/` | RPC response processing and collection |
| `validation/` | Automated validation scenarios |
| `report/` | Original technical report |

## My Contributions

My work focused on consensus correctness, concurrent execution and fault-tolerant reconfiguration.

See [My Contributions](REPORT.md#7-my-contributions) for a detailed account of my individual work.

## Documentation

- [Technical report](REPORT.md): architecture, algorithms and design decisions.
- [Installation](INSTALLATION.md): setup, execution and validation.
- [Original academic report](report/report.tex): submission report and authorship statement.

## Team

Developed collaboratively by Filip Dubjak, Cátia Zharko and Joana Cardoso, building on the course's original starter code.

This academic prototype implements all five project stages, including dynamic membership. It is not a production trading system.
