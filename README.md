 <div align="center">

# Deepesh Kumar Pandey

### Systems & Backend Engineer | Go · C++ · Infrastructure

**Durable storage · Concurrent pipelines · Reliable backend systems · LLM agent tooling**

Computer Science undergraduate (2023–2027) focused on performance, reliability, and clean, testable code.

</div>

---

## Highlights

| Achievement | Details |
|---|---|
| **14,559 jobs/s** | Webhook Engine ingestion throughput after optimization, up from 9,668 jobs/s (+50.6%) |
| **−41.1% allocations** | Reduced memory allocations in the Webhook Engine ingestion benchmark |
| **2.93M tool calls/s** | Agent Harness sustained throughput with 391 ns P99 latency across 300K concurrent tool calls |
| **2.74M tool calls/s burst** | Agent Harness at 20K concurrent burst load: 621 ns P99 latency, 0 errors |
| **~5.4M ops/s** | LRU cache hit throughput (183 ns) in a Go log engine with an fsync-backed WAL |
| **300K requests** | Load-tested C++ automation engine: 100% success, 1,258 req/s, P99 under 130 ms in steady mode |
| **Race-detector validated** | No data races across tested concurrent workloads; crash recovery, atomic writes, and panic recovery across projects |

---

## About

I build backend and infrastructure software with a focus on **correctness under failure**: crash recovery, thread safety, bounded resource use, and measurable performance.

I started with modern C++ (rate limiters, health monitors, and asynchronous task engines) and now work primarily in **Go** on persistent storage, concurrent pipelines, background job processing, and an LLM agent runtime.

**Focus areas:** backend systems · durable storage (WAL, fsync, recovery) · concurrency · job processing · database internals · agent infrastructure (orchestration, MCP, sessions) · Docker and CI · observability and benchmarking

---

## Featured Projects

### 1. [Webhook Engine](https://github.com/deepesh-kumar-pandey/webhook-engine) · Go

**A crash-safe asynchronous webhook and background job delivery engine.**

A persistent job-processing system designed around reliable delivery, failure recovery, and concurrent execution. Uses SQLite-backed storage, idempotency-key deduplication, lease-based workers, and retry scheduling to process webhook deliveries.

`Go` · `SQLite` · `WAL` · `HTTP` · `Concurrent Workers` · `GitHub Actions` · `Profiling`

**Key features**

- **Persistent job storage:** SQLite with WAL mode and transactional operations.
- **Idempotency:** Idempotency-key-based deduplication to prevent duplicate job creation.
- **Concurrent workers:** Multiple workers claim and process eligible jobs.
- **Lease-based execution:** Expiring processing leases allow recovery of jobs abandoned by interrupted workers.
- **At-least-once delivery:** Jobs remain recoverable until successfully delivered or moved to the dead-letter state.
- **Retry scheduling:** Exponential backoff with jitter for retryable delivery failures.
- **Dead-letter queue:** Permanently failed jobs are moved to a terminal state after exhausting their attempts.
- **Delivery safety:** HTTP target validation and SSRF protection.
- **Lifecycle management:** Graceful worker and application shutdown.
- **Performance analysis:** Benchmarking, CPU profiling, memory profiling, and optimization of ingestion and delivery paths.

**Performance improvements**

| Metric | Before | After |
|---|---:|---:|
| Ingestion throughput | 9,668 jobs/s | 14,559 jobs/s |
| Throughput improvement | — | +50.6% |
| Memory allocations | Baseline | −41.1% |

*Local benchmark measurements; results depend on workload and hardware.*

<details>
<summary><b>Application flow and architecture</b></summary>

```mermaid
flowchart TD
    A[HTTP Request] --> B[API Validation]
    B --> C[Idempotency Check]
    C --> D[Persistent Job Storage]
    D --> E[Worker Pool]
    E --> F[HTTP Delivery]
    F -->|Success| G[Succeeded]
    F -->|Retryable Failure| H[Retry Scheduling]
    H --> E
    F -->|Attempts Exhausted| I[Dead Letter Queue]
    J[Expired Lease Recovery] --> D
```

**Core components**

| Component | Responsibility |
|---|---|
| API | Accepts webhook jobs and validates incoming requests |
| Database | Persists jobs and manages transactional state changes |
| Repository | Handles job creation, retrieval, claiming, and updates |
| Worker | Claims eligible jobs and coordinates delivery |
| Delivery | Executes outbound HTTP requests and handles responses |
| Retry mechanism | Calculates the next eligible delivery time |
| Lease recovery | Makes abandoned processing jobs eligible for recovery |
| Dead-letter handling | Retains jobs that cannot be delivered successfully |

**Delivery guarantees**

The engine provides at-least-once delivery semantics. A delivery may be attempted more than once, so downstream consumers should handle duplicate events idempotently.

</details>

---

### 2. [Durable Log Cache Engine](https://github.com/deepesh-kumar-pandey/durable-log-cache-engine) · Go

**A crash-resilient log ingestion and caching engine.**

A write-ahead log, concurrent worker pipeline, LRU cache, and token-bucket rate limiter; data is durable before acknowledgement.

`Go` · `Docker` · `Alpine Linux` · `WAL` · `LRU Cache`

**Key features**

- Binary-framed, fsync-backed WAL: durable before acknowledgement.
- Crash recovery: replays the WAL on boot, restores the LRU cache, then compacts the log.
- O(1) LRU cache index with hit-rate telemetry.
- Worker pool with automatic panic recovery and self-healing replacement.
- Token-bucket rate limiter with configurable burst depth; excess load shed with `429`.
- HTTP API: `/submit`, `/lookup/{id}`, `/metrics`, `/health`.
- Minimal multi-stage Alpine image running as `nobody`.
- Unit tests across cache and pipeline packages, including race-detector coverage.

**Benchmarks**

| Component | Operation | Throughput | Latency |
|---|---|---:|---:|
| LRU Cache | Get (hit) | ~5.4M ops/sec | 183 ns |
| WAL (disk I/O) | Write + fsync | ~348K ops/sec | 2.8 µs |
| Rate Limiter | Allow (concurrent) | ~5.2M ops/sec | 189 ns |

*Measured on AMD Ryzen 5 5600H.*

**API example**

```bash
curl -X POST http://localhost:8080/submit \
  -H "Content-Type: application/json" \
  -d '{"id":"TX-001","payload":"user_login_event"}'
```

**Use cases:** durable event ingestion, crash-safe log pipelines, low-latency lookup caches.

---

### 3. [Agent Harness](https://github.com/deepesh-kumar-pandey/Agent-harness) · Go

**A runtime for building and running tool-using AI agents.**

The model supplies the intelligence; the harness supplies the tools, state, and execution loop. Includes an orchestrator loop, a registry-based tool layer, an MCP client with a CLI, persistent sessions on file and SQLite backends, and **Jev**, a deterministic policy layer that decides whether each tool action is allowed, needs confirmation, or is denied before it runs.

`Go` · `Ollama` · `MCP` · `SQLite` · `GitHub Actions` | *Status: active development*

<details>
<summary><b>Architecture, capabilities, and usage</b></summary>

```mermaid
flowchart TD
    U[User / CLI] --> O[Orchestrator]
    O -->|Proposed tool action| J[Jev Evaluator]
    J -->|Allow| A[Agent]
    J -->|Confirm| C[Confirmation Required]
    C -->|Approved| A
    J -->|Deny| X[Action Blocked]
    A -->|Results| O
    A --> R[Tool Registry]
    R --> B[Built-in Tools]
    R --> M[MCP ToolAdapter]
    M --> S[External MCP Servers]
```

| Capability | Details |
|---|---|
| **Orchestrator** | Agent loop that executes each tool call through the Agent and returns results to the model |
| **Jev (action evaluation)** | Deterministic layer that evaluates each tool action before execution and returns Allow, Confirm, or Deny |
| **Jev policies** | `Evaluator` and `Policy` interfaces; basic validation and shell confirmation policies; default evaluator resolves decisions with `Deny > Confirm > Allow` priority |
| **Agent** | Resolves tools through the registry; maintains in-memory conversation history |
| **Tool layer** | Common `Name() / Description() / Execute()` contract and a registry for registering and discovering tools |
| **Built-in tools** | Calculator, Shell (validated `exec.LookPath` execution with captured output), Filesystem (read/write/list/search/delete) |
| **MCP client** | Built on the official MCP SDK; identifies itself to servers by implementation name and version |
| **MCP ToolAdapter** | Wraps each discovered MCP tool behind the harness tool interface |
| **MCP CLI** | `mcp list`, `mcp add <name> <command> [args...]`, `mcp remove <name>` with persisted config and duplicate-name validation |
| **Sessions** | Active-session switching; file-backed store with atomic writes; SQLite-backed store with transactions and foreign-key cascade deletes |
| **Providers** | Ollama chat provider with request validation and an injectable HTTP client |
| **Quality** | Unit and integration tests (85.3% overall coverage, 100% on Jev); example config with no credentials; GitHub Actions for formatting, tests, and `go vet` |

**MCP CLI**

```bash
agent-harness mcp list
agent-harness mcp add <name> <command> [args...]
agent-harness mcp remove <name>
```

**Tool interface**

```go
type Tool interface {
    Name() string
    Description() string
    Execute(args map[string]any) (any, error)
}
```

**Use cases:** local-LLM tool-calling agents, policy-gated tool execution, extensible agent runtimes, testable provider and tool abstractions.

</details>

---

### 4. [Automation Engine](https://github.com/deepesh-kumar-pandey/Automation-Engine) · C++ / React

**An asynchronous, JSON-driven task orchestration system** with a built-in threat-detection worker, HMAC-signed service calls, AES-256-GCM encrypted audit logs, and a live React dashboard.

`C++` · `CMake` · `vcpkg` · `OpenSSL` · `React` · `TypeScript` · `Docker` | *Status: core complete*

<details>
<summary><b>Features, benchmarks, and extension example</b></summary>

**Key features**

- **Async core:** non-blocking execution via `std::async` / `std::future`.
- **Polymorphic workers:** extend through an abstract `Task` base class.
- **Threat analyzer:** C++ TCP server that detects SQL injection patterns and blocks offending IPs in real time.
- **Security integration:** `BlockIPTask` calls a rate limiter service with HMAC-SHA256 signed requests.
- **Encrypted auditing:** logs encrypted on disk with AES-256-GCM to detect tampering.
- **JSON-driven workflows:** routines defined declaratively in `routine.json`.
- **React dashboard:** real-time monitoring with a live packet inspector.
- **Delivery:** CMake + vcpkg; Dockerized backend, frontend, and relay.

**Benchmarks**

| Mode | Throughput | Success rate | Avg latency | P99 latency |
|---|---:|---:|---:|---:|
| Steady (sustained) | 1,258 req/s | 100.0% | 50.58 ms | 128.97 ms |
| Burst (10K waves) | 1,258 req/s | 100.0% | 193.56 ms | 731.01 ms |

*300K requests, 64 concurrent workers.*

**Extension example**

```cpp
class MyTask : public AutomationEngine::Task {
public:
    std::future<TaskStatus> execute(const json& input) override {
        return std::async(std::launch::async, [this, input]() {
            // Your logic here
            return TaskStatus::Completed;
        });
    }

    std::string getName() const override {
        return "MyTask";
    }
};
```

**Use cases:** workflow orchestration, intrusion detection and auto-blocking, encrypted audit logging, CI/CD-style automation.

</details>

---

<details>
<summary><b>Engineering Design Decisions</b></summary>

I prioritize explicit reliability guarantees, bounded resource usage, and predictable execution over unnecessary complexity.

| Design decision | Reasoning and application |
|---|---|
| **Persist before acknowledging** | Use transactional SQLite operations and WAL-backed persistence so accepted work can survive process restarts. Applied in Webhook Engine and Durable Log Cache Engine. |
| **Prefer recoverable execution over exactly-once claims** | Use expiring worker leases, retry scheduling, and dead-letter handling. At-least-once delivery makes failure recovery explicit while requiring consumers to handle duplicates. |
| **Bound memory and incoming workload** | Use LRU eviction to prevent unbounded cache growth and token-bucket rate limiting to control bursts and sustained load. |
| **Make concurrency control explicit** | Use mutex-protected shared state, priority queues, condition variables, and worker pools rather than relying on uncontrolled concurrent execution. |
| **Separate authorization from execution** | Keep agent tool execution behind Jev's deterministic Allow / Confirm / Deny evaluation instead of allowing model output to directly authorize actions. |
| **Protect service and audit boundaries** | Use HMAC-signed service requests, AES-256-GCM encrypted audit logs, and HTTP target validation where the system crosses trust boundaries. |
| **Design for failure and recovery** | Include WAL replay, atomic persistence, worker panic recovery, and graceful shutdown so failures have defined recovery paths. |

</details>

---

## More Projects

| Project | Description | Stack |
|---|---|---|
| [Gatekeeper](https://github.com/deepesh-kumar-pandey/API-project) | Thread-safe fixed-window rate limiter (O(1) lookups) with persistent state and zero external dependencies | C++11, POSIX threads, Docker |
| [DeepGuard](https://github.com/deepesh-kumar-pandey/Health-Monitoring-Service) | Cross-platform CPU/RAM/disk monitoring, database health checks, log obfuscation, and native alerts | C++17, CMake, WinAPI/POSIX |
| [To-Do List](https://github.com/deepesh-kumar-pandey/To_do_list) | Task manager with persistent browser storage | JavaScript, HTML, CSS |
| [GUI Application](https://github.com/deepesh-kumar-pandey/GUI) | Desktop interface application | Python |

---

## Skills

**Languages**

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
</p>

**Infrastructure & DevOps**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

**Build, Data & Frameworks**

<p>
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
</p>

<details>
<summary><b>Core competencies and development environment</b></summary>

**Systems & storage engineering**

- **Write-ahead logging:** binary framing, fsync durability, crash recovery, compaction.
- **Atomic persistence:** temp-file-and-rename writes, transactional SQLite stores.
- **Concurrent programming:** goroutines and channels in Go; mutexes and lock guards in C++.
- **Memory management:** RAII patterns in C++; allocation profiling in Go.
- **Performance optimization:** complexity analysis, benchmarking, low-allocation hot paths.
- **Cross-platform development:** Windows, Linux, and macOS.

**Agent & tooling architecture**

- **Tool interfaces:** uniform `Name() / Description() / Execute()` contracts.
- **Orchestration:** separating what to do (orchestrator) from how to do it (agent and tools).
- **MCP integration:** client, tool discovery, adapter layer, CLI-managed server config.
- **Provider abstractions:** swappable LLM providers with injectable, testable dependencies.
- **Session management:** persistent conversation state across file and database backends.

**DevOps practices**

- **Containerization:** multi-stage Docker builds, Alpine optimization, non-root runtime.
- **CI/CD:** GitHub Actions for formatting, test, and vet checks.
- **Monitoring:** health checks, logging, metrics endpoints, alerting.
- **Documentation:** architecture docs, API references, design-decision records.

| Category | Tools |
|---|---|
| **IDEs** | Visual Studio Code, Visual Studio, CLion, GoLand |
| **Build systems** | CMake, Make, MinGW, Go Modules, vcpkg |
| **Version control** | Git, GitHub |
| **Containerization** | Docker, Docker Compose |
| **Operating systems** | Windows, Linux (Ubuntu / Alpine), macOS |

</details>

---

## Currently Working On

- **Webhook Engine:** Building and optimizing a crash-safe asynchronous job delivery system in Go, with persistent storage, concurrent workers, retry scheduling, and failure recovery.
- **Backend Engineering:** Deepening my understanding of concurrency, database internals, reliability, and production-oriented backend architecture.

---

## Contact

Open to internships and collaboration on backend engineering, systems programming, infrastructure, and reliable software systems.

<div align="center">

<a href="https://www.linkedin.com/in/deepesh-kumar-pandey-013233288/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://www.hackerrank.com/profile/deepesh040505">
  <img src="https://img.shields.io/badge/HackerRank-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white" alt="HackerRank" />
</a>
<a href="https://github.com/deepesh-kumar-pandey">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>
