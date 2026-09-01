# RESP-Compatible In-Memory Key-Value Store (C++)

A high-performance, from-scratch in-memory key-value data store built in C++17. The system implements raw POSIX TCP socket handling and parses the REdis Serialization Protocol (RESP), making it fully compatible with standard `redis-cli` clients.

---

## 🏗️ Architecture & Core Mechanics

### 1. POSIX Socket I/O Multiplexing
- **Event-Driven Concurrency:** Utilizes non-blocking TCP sockets to handle concurrent client connections efficiently without the thread context-switching overhead of a multi-threaded model.
- **Protocol Parser:** Custom binary and text parser for the RESP specification, supporting simple strings, bulk strings, integers, and arrays.

### 2. Dual Key Expiration Strategy
- **Lazy Evaluation:** Checks key TTLs dynamically during `GET` or lookup requests to immediately evict expired keys on access.
- **Active Periodic Sampling:** Runs a background execution loop that samples random keys with assigned TTLs, evicting dead keys automatically to prevent memory leaks from dormant data.

### 3. State Persistence (Append-Only File)
- **AOF Logging:** Logs write mutations asynchronously to an Append-Only File (`appendonly.aof`) to minimize blocking write paths.
- **State Recovery:** Replays sequential commands from the log file upon process reboot to restore data state.

---

## ⚡ Supported Commands

| Command | Description | Example |
|---|---|---|
| `PING` | Tests server connection | `PING` → `+PONG` |
| `SET` | Stores a key-value pair with optional TTL | `SET mykey "hello" EX 60` |
| `GET` | Retrieves the value of a key | `GET mykey` |
| `DEL` | Deletes a specified key | `DEL mykey` |
| `EXPIRE` | Sets an explicit timeout on a key | `EXPIRE mykey 120` |
| `TTL` | Checks remaining time-to-live | `TTL mykey` |

---

## 🛠️ Building & Running

### Prerequisites
- C++17 compliant compiler (`g++` or `clang`)
- CMake (v3.13+)

### Compilation
```bash
mkdir build && cd build
cmake ..
make
Execution
Bash
./spawn_redis_server
Testing with redis-cli
Open a separate terminal and connect using the official Redis client:

Bash
redis-cli -p 6379 PING
redis-cli -p 6379 SET user:101 "Sachith"
redis-cli -p 6379 GET user:101
📊 Benchmarks & Performance
Throughput: Sustained high baseline throughput under redis-benchmark execution.

Latency: Sub-millisecond p99 response times across concurrent GET/SET operations.
