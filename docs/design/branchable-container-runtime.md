# Filesystem-Branchable Container Runtime

Future design for a custom Docker runtime supporting container snapshots, to be implemented if the curated-subset approach proves insufficient.

## Motivation

The multi-instance runner with replay-based restore works for TerminalBench Q-value estimation, but has limitations:

- O(k) replay cost per restore (k = trajectory depth)
- Cannot restore running process state (only filesystem)
- Shell-session-local state lost across restores

A custom Docker runtime with **filesystem** snapshot support could provide faster state restoration for tasks where container state is primarily in the filesystem. This is NOT a general solution for arbitrary container state — it specifically targets single-container, filesystem-dominant tasks.

## Architecture

```
+-------------------------------------+
|     BranchableContainerRuntime      |
|                                     |
|  create(task) -> ContainerHandle    |
|  exec(handle, cmd) -> ExecResult    |
|  snapshot(handle) -> SnapshotID     |
|  restore(snapshot_id) -> Handle     |  <- new container from committed image
|  destroy(handle)                    |
|  destroy_snapshot(snapshot_id)      |
+-------------------------------------+
```

## Snapshot Mechanism: `docker commit`

- `snapshot()`: `docker commit <container_id> snapshot:<uuid>` — captures writable filesystem layer
- `restore()`: `docker run snapshot:<uuid>` — starts new container from committed image
- `destroy_snapshot()`: `docker rmi snapshot:<uuid>`

## What `docker commit` Captures

- All filesystem changes (created/modified/deleted files)
- Installed packages, compiled binaries, generated artifacts
- Configuration file edits
- Container metadata (env vars set in Dockerfile, exposed ports)

## What `docker commit` Does NOT Capture

- Running processes (background daemons, servers, shell sessions)
- In-memory state (shell variables, open file descriptors)
- Mounted volume contents (bind mounts, named volumes)
- Network connections, Unix sockets
- Kernel namespace state (iptables, cgroups beyond defaults)
- tmux/PTY session state

## Service Restart Strategy

For tasks where services need to run after restore:

1. **Entrypoint-based**: If the Dockerfile's `CMD`/`ENTRYPOINT` starts services, they restart automatically on `docker run` from the committed image.
2. **Explicit restart script**: Store a `restart.sh` alongside the snapshot that re-starts known services. The runtime executes it after `docker run`.
3. **Detection**: After restore, probe for expected services (e.g., `curl localhost:80`) and restart if needed.

## Task Admissibility Criteria

A task is "snapshot-safe" if:

- Single container (no docker-compose multi-service orchestration)
- No mounted volumes containing runtime state
- No internet-dependent commands in the trajectory (or commands are cached)
- Services started by agent can be restarted from filesystem state (config files present)
- No background processes with in-memory state critical to subsequent steps
- No time-sensitive operations (cron jobs scheduled for specific times)

## Integration with llenvs

```python
class SnapshotRestoreFn:
    """Restore function using docker commit snapshots."""

    def __init__(self, runtime: BranchableContainerRuntime):
        self._runtime = runtime
        self._snapshot_cache: dict[tuple, str] = {}  # (task_index, trajectory) -> snapshot_id

    def __call__(self, env: HarborEnvironment, state: State[HarborHidden]) -> State:
        key = (state.hidden.task_index, state.hidden.trajectory)

        if key not in self._snapshot_cache:
            # First restore for this state: replay + snapshot
            current, _ = env.reset(options={"task_index": state.hidden.task_index})
            for cmd in state.hidden.trajectory:
                result = env.step(current, Action(text=cmd))
                current = result.next_state

            container_id = self._runtime.get_container_id(env)
            self._snapshot_cache[key] = self._runtime.snapshot(container_id)
            return current

        # Subsequent restores: start from snapshot
        snapshot_id = self._snapshot_cache[key]
        return self._runtime.restore_to_env(env, snapshot_id, state)
```

This amortizes replay cost: first rollout replays + snapshots, subsequent M-1 rollouts start from snapshot.

## Implementation Scope

1. `BranchableContainerRuntime` class in `src/llenvs/container/` — wraps Docker CLI for commit/run/rm
2. `SnapshotRestoreFn` in `src/llenvs/adapters/harbor.py` — drop-in replacement for `harbor_restore`
3. Snapshot cleanup: context manager or explicit `close()` that removes all snapshot images
4. Storage management: configurable limit on concurrent snapshots, LRU eviction

## Estimated Effort

- Runtime class: ~200 lines (Docker CLI wrapper)
- Restore function: ~80 lines (caching + integration)
- Tests: ~150 lines (mock Docker CLI)

## When to Build This

Build this if:

- Replay validation shows high consistency (tasks are filesystem-deterministic)
- The O(k) replay cost is a bottleneck (profiling shows restore time > rollout time)
- The curated task subset is large enough that snapshot optimization matters
- There is need for additional container-based benchmarks beyond TerminalBench

Do NOT build this if:

- Only a small subset of tasks pass replay validation (limited benefit)
- LLM inference time dominates (replay is noise in the total budget)
- The paper focuses primarily on pure-step environments
