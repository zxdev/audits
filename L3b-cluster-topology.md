# L3b — Cluster topology (inward)

Run **`<REPO>` itself as a real deployment**: several instances, separate machines or containers, real disks,
a real network, real process boundaries. Peer of [L3](L3-live-integration.md) (which runs against *other*
people's systems). Applies to anything that is more than one process sharing state: a replicated store, a
sharded service, a leader and followers, a writer with readers in other processes. Skip it for a library or a
single-binary tool.

A deterministic in-process simulator stubs three layers at once, and this tier does not:

| Layer | Simulator | This tier |
|---|---|---|
| filesystem | in-memory | real disk: fsync, page cache, real rename |
| network | in-process transport | real TCP: MTU, refusals, timeouts |
| process | a function call | a real `SIGKILL` and recovery from disk |

Keep the simulator; this reaches what it cannot express, and **every find is distilled into an
[L1](L1-test-harden.md) regression** so the slow tier never has to catch it twice. Budget: the "any other
pass" row of [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules); at a lite run (A0's choice),
phases 0–2, 4 and 5 only.

**Rules.** Excluded from `go test ./...` (a skip unless `<PROJECT>_LIVE_NODES` is set). The harness owns its
containers or VMs and removes them, including on failure. Remote hosts are used only as the A0 plan approved.

## The seven rules this tier is about

Each was learned by getting it wrong first.

1. **Test above the replication factor.** At `N == RF` every node holds every slot: no partial ownership, no
   redirects, the placement function never answers a non-trivial question. Run at `N == RF` (fast) and at
   `RF + 2` (the one that finds things). In a real run the larger count showed at once that the redirect path
   had never executed.
2. **Assert what only the new state can satisfy.** "Does it work?" cannot tell the new thing working from the
   old thing still running. Assert absence: the shell is gone from the hardened image; the data is missing
   during the outage before asserting it arrives after.
3. **Establish the fault before claiming anything about it.** Hold the fault open under the test's control and
   assert it is in effect, by an independent signal where one exists (a peer-health gauge, not a read).
   Supervisors restart faster than the next assertion.
4. **Use the client an application would use.** The routing or cluster client for anything about data; the raw
   protocol client only for what one node does. Label each use.
5. **Kill the process, not the machine.** `SIGKILL` and restart in place under a supervisor; restarting a
   container often changes its address and invalidates the membership. Check your platform; it is a
   two-minute experiment that changes the harness design.
6. **A crash and a partition are different failures.** A crash refuses at once (RST); a partition drops
   packets and costs the full dial timeout. Inject real partitions (firewall drops, both halves alive) and
   assert exactly what the design claims (no corruption, acknowledged writes survive the heal; availability
   only if claimed). A real run found one blackholed replica cost the full timeout on every write though the
   quorum had answered in milliseconds.
7. **Make every run's data unique.** Suffix keys and values with a run id, and put the id in range-scan
   bounds, or a re-run reads the last run's data and mislabels a real outage.

## Phases

| Phase | Do |
|---|---|
| 0 | Platform check: does a restarted instance keep its address; is `NET_ADMIN` available for partitions; can latency be injected. Record what is not available: it bounds the tier. |
| 1 | Bring-up script: N instances, config, discovery, wait-for-serving; N is a parameter. |
| 2 | Baseline: every instance serves; a write through each is readable from the others. |
| 3 | State on disk: mount each instance's data directory and count the holders of a value (assert the count equals RF, not "every node", which silently encodes `N == RF`). |
| 4 | Crash: `SIGKILL`, held-open outage, recovery, convergence of what was missed. |
| 5 | Partition: both halves alive; assert the design's claim. |
| 6 | Scale: everything again at `RF + 2`. |
| 7 | Distil: each find → an L1 regression. |

For a single-writer, multi-reader design (a log with readers in other processes), "RF" reads as "readers":
run with readers in separate processes, kill the writer mid-flush, and check every reader's view on a real
filesystem matrix (at least the deployment filesystem plus one other).

## One machine

An app with a helper or daemon beside it shares state between processes too, but has no network to partition and
nothing to scale. Do phases 0–2 and 4 only, as a subprocess harness inside [L1](L1-test-harden.md): start both, kill
each in turn, leave stale sockets and lock files behind, run two copies against one data folder, and run an old
helper against a new app if helpers outlive an upgrade. Isolate the home folder first
([conventions §5](conventions.md#5-skeptic-economy)).

## Output

The harness (bring-up and teardown, committed); `<RUN>/topology-integration.md`: conventions header, what the
tier proves, the platform constraints from phase 0, and explicitly **what it does not reach** (a tier read as
broader than it is is worse than a narrow one); the distilled regressions.

*Why this tier exists:* the first live cluster of a real system found, within a day, that killing one node of
three made every later write fail permanently, with a quorum still alive. Five audit passes, fuzzing, `-race`
and a simulator had missed it, because the trigger needs bursty real traffic and a real process death in the
same run.
