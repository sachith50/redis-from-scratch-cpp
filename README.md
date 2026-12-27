# RESP-Compatible In-Memory Key-Value Store (C++)

A learning-oriented Redis-compatible server implemented using C++ and POSIX TCP sockets. It accepts RESP requests from standard Redis clients and stores key/value pairs in memory.

## What is implemented

- POSIX TCP listener on port 6379 with a detached thread per connection.
- Per-client input buffer for incomplete RESP messages and parsing multiple commands from accumulated data.
- A RESP parser and command dispatcher with synchronized access to a hash-map-backed store.
- Conditional writes and lazy key expiry in the running server; a separate `KVStore` class also provides shared/exclusive locking, removal and expiry cleanup.
- Unit tests using GoogleTest and end-to-end test files for Redis clients.

| Command | Example |
| --- | --- |
| `PING` | `redis-cli PING` |
| `ECHO` | `redis-cli ECHO hello` |
| `SET` | `redis-cli SET mykey hello` |
| `SET ... PX` | `redis-cli SET session active PX 60000` |
| `SET ... NX` | `redis-cli SET mykey value NX` |
| `GET` | `redis-cli GET mykey` |

## Architecture

```text
redis-cli
    | TCP / RESP
    v
POSIX socket listener
    |
    v
Per-client thread + input buffer
    |
    v
RESP parser -> Command dispatcher
    |
    v
Shared in-memory hash map + mutex + lazy expiry
```

### Source map

- [Server.cpp](src/Server.cpp): TCP listener, connections and request buffering.
- [resp_parser.cpp](src/resp_parser.cpp): RESP parsing.
- [handle_command.cpp](src/handle_command.cpp): command handling and synchronized store access.
- [kv_store.cpp](src/kv_store.cpp): separate reader/writer-lock KVStore abstraction.
- [src/tests](src/tests): unit tests; [tests](tests): client integration tests.

## Build & run

Use a Linux/POSIX environment (or WSL), a C++23-compatible compiler, CMake 3.13+, vcpkg (with `VCPKG_ROOT` configured), and `redis-cli`.

```bash
git clone https://github.com/sachith50/redis-from-scratch-cpp.git
cd redis-from-scratch-cpp
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build
./build/redis-server
```

In a second terminal:

```bash
redis-cli -p 6379 PING
redis-cli -p 6379 SET mykey hello
redis-cli -p 6379 GET mykey
redis-cli -p 6379 SET session active PX 60000
redis-cli -p 6379 GET session
```

## Tests & evaluation

```bash
ctest --test-dir build --output-on-failure
```

The repository also provides JavaScript integration tests documented in [tests/README.md](tests/README.md). A benchmark report with hardware, workload, connection count, throughput and p99 latency would be a valuable next step; this README does not claim measured performance without that evidence.

## Current limitations and roadmap

The public version uses **blocking socket I/O and thread-per-client concurrency**, rather than epoll or a non-blocking event loop. Expired values are removed lazily on access in the command path; background expiry sampling and append-only persistence are not integrated into this server version. It implements a small Redis command subset rather than full compatibility.

Planned extensions:

- epoll/poll-based I/O multiplexing and connection pipelining.
- Active expiration and append-only log persistence with replay and durability testing.
- Additional commands (including DEL, EXPIRE, TTL), authentication, automated benchmarks and Docker deployment.
- Stronger handling of malformed requests and production resource limits.

## Author and context

Sachith Kanwa — systems software and networking learning project. The repository includes CodeCrafters challenge scaffolding.
