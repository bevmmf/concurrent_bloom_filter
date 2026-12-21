# Concurrent Bloom Filter Benchmarks

What changes when eight workers share one Bloom filter? This Linux C project compares two ways to organize the same lookup-heavy workload. The process version collects operation counts through pipes. The pthread version shares a filter and serializes each lookup or insertion with a single mutex.

[Process benchmark](bench_IPC.c) · [Thread benchmark](bench_mutex.c) · [Filter implementation](bloom.c) · [Project report (Traditional Chinese)](https://hackmd.io/@sysprog/SkOZ6mN4eg)

## What the workers share

```mermaid
flowchart TB
    subgraph Processes
        P["Parent allocates filter"] --> F["fork × 8"]
        F --> C["Child workers update private copies"]
        C -->|"One count per pipe"| R["Parent sums counts"]
    end
    subgraph Threads
        T["8 pthread workers"] --> L["One mutex"]
        L --> B["One shared filter"]
        T --> A["Atomic operation counter"]
    end
```

| | `bench_IPC` | `bench_mutex` |
| --- | --- | --- |
| Workers | 8 child processes | 8 POSIX threads |
| Filter storage | Heap allocated before fork, copy-on-write | One heap allocation shared by all threads |
| Target mix | 85% lookups, 15% inserts | 85% lookups, 15% inserts |
| Stop mechanism | Parent sends SIGHUP after 10 seconds | Main thread sets an atomic flag after 5 seconds |
| Accounting | Each child writes its local count to a pipe | Each worker increments a shared atomic counter |

**A key inserted by one child stays private to that child.** The pipes carry counts only. In the threaded benchmark, every worker can query the same updated filter after the writer releases the mutex.

## Implementation

- [bloom.c](bloom.c) uses the bundled [xxHash](xxhash.h) implementation. Both `bloom_add` and `bloom_test` derive two positions from one XXH3 64-bit hash. A lookup reports possible membership when both positions are set.
- [bench_mutex.c](bench_mutex.c) holds the mutex across the entire two-position operation. This also serializes readers. The stop flag uses release/acquire ordering. The operation counter uses relaxed increments because it only records totals, which the main thread reads after joining the workers.
- [bench_IPC.c](bench_IPC.c) creates a pipe for each child. The parent signals the workers, reads their totals and divides the sum by the configured duration.

## Build and run

Use Linux with GCC, GNU Make, pthreads and the GCC ThreadSanitizer runtime. The [makefile](makefile) enables ThreadSanitizer by default. Build before running either executable.

```sh
make clean
make
./bench_mutex
./bench_IPC
```

For a separate build without sanitizer instrumentation, clear the object files first. Make does not track changes to compiler flags.

```sh
make clean
make SAN=
./bench_mutex
./bench_IPC
```

Both programs print aggregate operations per second. Keep sanitizer runs separate from timing runs. If a worker fails to start, check the process and memory limits before retrying. The process benchmark can consume substantial memory as workers modify private pages.

## Reading the results

The workloads differ in data sharing, memory traffic, counter contention and duration. Their throughput gap cannot isolate mutex cost. A controlled comparison would use the same shared filter, input stream, duration and per-worker counters while varying only the synchronization strategy.

### Implementation limits

Two details in the current source affect interpretation of the results.

- **Bitmap layout.** The filter reserves 128 MiB. Since `sizeof(char)` is 1, the bit offset is always zero. The unparenthesized `1 << 27` macro also makes the reduction parse as `(value % 1) << 27`, so both positions collapse to index zero. This prevents meaningful membership and false positive measurements.
- **Key generation.** Both workers write through an `int *` cast from a const byte array. That write has undefined behavior. Use a writable key buffer and copy an unsigned counter into it with `memcpy` before collecting performance results.

Before publishing throughput figures, fix both issues, verify that distinct keys reach different positions, and test known members and absent keys. Check concurrent access separately with ThreadSanitizer.

## Related work

The companion [Linux eBPF Bloom filter experiment](https://github.com/bevmmf/LKBF_test_user) measures false positives in kernel maps through libbpf. This repository explores process and thread coordination in user space.
