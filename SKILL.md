# SKILL.md: RESP In-Memory Key-Value Store
- Track: Systems Software / Core Backend
- Primary Language: C++17 (Sockets, Mutexes)

## Core Engineering Decisions
- Non-blocking Sockets: Handled concurrent client connections over TCP using I/O multiplexing.
- Expiration Mechanics: Combined lazy evaluation on GET requests with active periodic sampling to reclaim memory from dormant keys.
- Persistence: Append-Only File (AOF) logging to rebuild state on process restart.
