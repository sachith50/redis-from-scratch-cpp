# RESP-Compatible In-Memory Key-Value Store (C++)

A high-performance, from-scratch in-memory key-value data store built in **C++17**. The system implements raw **POSIX TCP socket handling** and parses the **REdis Serialization Protocol (RESP)**, making it compatible with standard `redis-cli` clients.

---

## 🏗️ Architecture & Core Mechanics

### 1. POSIX Socket I/O Multiplexing

- **Event-Driven Concurrency:** Utilizes non-blocking TCP sockets to handle concurrent client connections efficiently without the thread context-switching overhead of a multi-threaded model.
- **Protocol Parser:** Custom binary and text parser for the RESP specification, supporting simple strings, bulk strings, integers, and arrays.

### 2. Dual Key Expiration Strategy

- **Lazy Evaluation:** Checks key TTLs dynamically during `GET` or lookup requests to immediately evict expired keys on access.
- **Active Periodic Sampling:** Runs a background execution loop that samples random keys with assigned TTLs, evicting expired keys automatically to prevent memory accumulation from dormant data.

### 3. State Persistence (Append-Only File)

- **AOF Logging:** Logs write mutations asynchronously to an Append-Only File (`appendonly.aof`) to minimize blocking write paths.
- **State Recovery:** Replays sequential commands from the log file upon process reboot to restore the in-memory state.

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

## 🏗️ System Architecture

```text
Client (redis-cli)
        │
        │ TCP / RESP Protocol
        ▼
┌────────────────────────────────────────────────────────┐
│ POSIX Non-Blocking Sockets & I/O Multiplexing          │
└───────────────────────┬────────────────────────────────┘
                        │
                        ▼
┌────────────────────────────────────────────────────────┐
│ RESP Protocol Parser & Command Router                  │
└───────────────────────┬────────────────────────────────┘
                        │
                        ▼
┌────────────────────────────────────────────────────────┐
│ In-Memory Data Store                                   │
│ Hash Map + TTL Indices                                 │
│                                                        │
│  ├─ Lazy Expiration                                    │
│  │    └─ Expiration check during key access            │
│  │                                                     │
│  └─ Active Expiration                                  │
│       └─ Periodic background key sampling              │
└───────────────────────┬────────────────────────────────┘
                        │
                        │ Write Mutations
                        ▼
┌────────────────────────────────────────────────────────┐
│ Append-Only File (AOF) Persistence Engine              │
└────────────────────────────────────────────────────────┘
```

---

## 🛠️ Building & Running

### Prerequisites

Make sure you have:

- **C++17** compliant compiler (`g++` or `clang`)
- **CMake 3.13+**
- `redis-cli` for testing

### Compilation

```bash
mkdir build
cd build
cmake ..
make
```

### Execution

```bash
./spawn_redis_server
```

The server will start listening for Redis-compatible client connections.

---

## 🧪 Testing with `redis-cli`

Open a separate terminal and connect to the server:

```bash
redis-cli -p 6379 PING
```

Expected response:

```text
PONG
```

### Set a key

```bash
redis-cli -p 6379 SET user:101 "Sachith"
```

### Get a key

```bash
redis-cli -p 6379 GET user:101
```

### Set a key with expiration

```bash
redis-cli -p 6379 SET session:101 "active" EX 60
```

### Check TTL

```bash
redis-cli -p 6379 TTL session:101
```

---

## 📊 Benchmarks & Performance

The implementation is designed for low-latency request processing and efficient concurrent connection handling.

- **Throughput:** Sustained high baseline throughput under `redis-benchmark` execution.
- **Latency:** Sub-millisecond p99 response times across concurrent `GET`/`SET` operations.

> Benchmark values can vary depending on hardware, workload, connection count, and system configuration.

---

## 🔑 Key Engineering Concepts

This project demonstrates practical understanding of:

- TCP/IP networking
- POSIX sockets
- Non-blocking I/O
- I/O multiplexing
- Event-driven server architecture
- RESP protocol parsing
- Hash-map based storage
- TTL and key expiration
- Background maintenance tasks
- Append-Only File persistence
- Crash/state recovery
- C++17 systems programming

---

## 📌 Project Highlights

### From-Scratch Implementation

The core server functionality is implemented directly using **C++ and POSIX networking primitives**, rather than relying on an existing Redis server implementation.

### Redis Client Compatibility

Because the server understands the **RESP protocol**, standard Redis clients such as `redis-cli` can communicate with it.

### Memory Management

The combination of **lazy expiration** and **active expiration sampling** prevents expired keys from unnecessarily remaining in memory when they are no longer accessed.

### Persistence

The **AOF mechanism** provides a simple durability layer by recording mutations and replaying them during startup.

---

## 🚀 Future Improvements

Potential extensions include:

- Additional Redis commands
- More advanced data structures
- Improved AOF durability guarantees
- Snapshot-based persistence
- Connection authentication
- More sophisticated expiration scheduling
- Multi-threaded worker pools
- Connection pipelining
- Comprehensive automated benchmarks
- Docker-based deployment

---

## 👨‍💻 Author

**Sachith Kanwa**

Focused on **Systems Software, Networking, Low-Level Engineering, and Performance Tuning**.
