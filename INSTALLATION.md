# Installation and Validation

## Requirements

- Java 22 JDK
- Apache Maven 3.8.4 or compatible version
- Python 3
- Bash
- Ubuntu or WSL recommended

The contract module includes architecture-specific Maven configurations. The current configuration targets Linux x86-64; an alternative ARM/macOS configuration is provided.

## Build

From the repository root:

```bash
java -version
mvn -version
mvn clean install
```

## Run the application

Start the replicas in separate terminals, using the same base port and the appropriate replica IDs for the selected schedule.

```bash
cd server
mvn exec:java -Dexec.args="8080 0 A"
```

Start the client in another terminal:

```bash
cd app
mvn exec:java -Dexec.args="1 localhost 8080 A"
```

Start the configuration console:

```bash
cd console
mvn exec:java -Dexec.args="localhost 8080 A"
```

Schedule A uses three replicas, Schedule B uses five and Schedule C uses seven.

## Automated validation

Build the project before running validation scenarios from the repository root.

```bash
python3 validation/part1/run.py processors
python3 validation/part1/run.py multiprepare
python3 validation/part1/run.py pipeline
python3 validation/part1/run.py debug

bash validation/step3/fast_paxos.sh all

python3 validation/step4/run.py
python3 validation/step5/run.py
```

The validation directories contain detailed scenario descriptions and reproduction instructions. Run the tests in an isolated local development environment.

All eight Maven modules built successfully on 23 December 2026 using Java 22.0.2 and Maven 3.6.3 under WSL. Integration tests were not rerun.

## Further reading

See [REPORT.md](REPORT.md) for the architecture and algorithm design.
