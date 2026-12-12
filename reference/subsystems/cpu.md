# Linux CPU Usage and Scheduling: A Practical Guide

Use this Linux CPU guide to check processor capacity, see which processes and threads are using CPU, and understand when workloads are waiting or constrained. Examples target RHEL, Ubuntu, SUSE, and Azure Linux; tool availability and cgroup versions vary.

The CPU subsystem provides execution time to runnable threads. The scheduler decides which thread runs on which available CPU. To understand CPU behavior, distinguish **capacity** (CPUs and limits), **consumption** (where time is going), and **contention** (work waiting to run). High utilization alone does not mean the system has a problem.

**Quick distinction:** CPU utilization measures execution time; contention is runnable work waiting for CPU. Load average is not CPU utilization.

> **Applicability — RHEL, Ubuntu, SUSE, Azure Linux:** The CPU model and `/proc` interfaces are shared. `mpstat` and `pidstat` are provided by `sysstat`; package availability and installation commands vary. `systemctl show` applies to systemd-managed services. For cgroup v2, inspect `cpu.max` and `cpu.stat`; cgroup v1 uses controller files such as `cpu.cfs_quota_us` and `cpu.cfs_period_us`. `perf` availability depends on the kernel and installed tools.

## Top 10 Linux CPU commands and files

| # | Command or file | What it tells you |
|---|---|---|
| 1 | `lscpu` | Guest-visible CPU architecture and topology: sockets, cores, threads, and NUMA nodes. |
| 2 | `nproc` | Processing units available to the calling process; affinity or container limits can affect the view. |
| 3 | `uptime` | Load averages. Compare them with CPU capacity; load is not CPU utilization. |
| 4 | `top` | Live process and CPU view. Press `1` for per-CPU lines and `H` to show threads. |
| 5 | `ps -eo pid,psr,stat,ni,pcpu,comm --sort=-pcpu` | Snapshot of processes, last CPU, state, priority, and lifetime-average CPU. |
| 6 | `mpstat -P ALL 1` | Per-CPU utilization over one-second intervals; provided by `sysstat`. |
| 7 | `pidstat -u -t 1` | Sampled CPU use per process and thread; provided by `sysstat`. |
| 8 | `vmstat 1` | Runnable and blocked tasks, context switches, and CPU time; use later rows for interval CPU activity. |
| 9 | `/proc/stat` | Cumulative CPU time counters by CPU and mode; compare samples to calculate interval usage. |
| 10 | `systemctl show UNIT -p CPUQuotaPerSecUSec -p AllowedCPUs`; cgroup v2 `cpu.max` | Service configuration and effective cgroup CPU quota/placement. Identify the service's cgroup before reading its files. |

## From CPU capacity to cause

### 1. How much CPU capacity is available?

CPU counts can describe different things: hardware cores, simultaneous-multithreading threads, virtual CPUs, online CPUs, and CPUs available to one workload.

**Three useful commands/files:**
- `lscpu -e=CPU,CORE,SOCKET,NODE,ONLINE` — expand the overview in **Top 10 #1**.
- `nproc` — the calling workload's available count; see **Top 10 #2**.
- `/sys/devices/system/cpu/online` — CPUs currently online in the guest.

On virtual machines, the guest sees virtual CPUs, not necessarily the host's physical topology. A cgroup quota can also restrict CPU time without removing CPUs from the online list.

### 2. Is the CPU busy, or is work waiting?

Look at interval samples and queues together. Per-CPU idle time, runnable work, and application latency tell different parts of the story. `iowait` estimates idle time while I/O is outstanding; it is not CPU busy time or a direct measure of device latency. On virtual machines, `steal` time can indicate time not provided by the hypervisor.

**Three useful commands/files:**
- `mpstat -P ALL 1` — per-CPU time by mode; see **Top 10 #6**.
- `pidstat -u -t 1` — find busy processes and threads; see **Top 10 #7**.
- `/proc/pressure/cpu` — CPU-pressure stall information where supported.

Use `uptime` and `vmstat 1` from **Top 10 #3 and #8** to relate load and runnable tasks to the interval measurements. A brief spike is different from sustained queueing and degraded response times.

### 3. Is the workload limited by CPU quota or affinity?

A service can be constrained even when the host has idle CPUs. Check quota, allowed CPUs, and cgroup throttling before changing priorities or adding workers.

**Three useful commands/files:**
- `systemctl show UNIT -p CPUQuotaPerSecUSec -p AllowedCPUs` — configured service limits; see **Top 10 #10**.
- `/proc/PID/cgroup` and the corresponding cgroup's `cpu.max` — locate the process's cgroup and inspect its quota (cgroup v2).
- `cat /sys/fs/cgroup/GROUP/cpu.stat` — compare `nr_throttled` and `throttled_usec` over time.

Replace `GROUP` with the cgroup path identified for the workload. Parent cgroups can impose additional limits. `taskset -pc PID` shows a process's CPU affinity, which may further narrow where it runs.

### 4. How do you find a CPU hotspot?

When sampled usage identifies a CPU-bound application, profiling can show which code consumes CPU. Symbols, permissions, and kernel support affect the results.

**Three useful commands:**
- `perf stat -p PID -- sleep 10` — collect counters for a bounded interval.
- `perf record -g -p PID -- sleep 10` — sample call stacks; profiling adds overhead.
- `perf report` — inspect the recording for hot functions and call paths.

Prefer a short capture on a representative workload. A profile identifies where CPU time is spent; application-level evidence is still needed to explain whether that work is expected.

## Automation and references

- **Collect history:** configure `sysstat` collection for `sar` alongside live `mpstat`/`pidstat` checks. A command run once is not a monitoring history.
- **Attribute and alert:** use a metrics agent that exposes host and, where needed, service/cgroup CPU metrics. Alert on sustained pressure, throttling, and user-visible latency rather than a single CPU percentage.
- **Manage limits declaratively:** use systemd resource-control settings or the container/orchestrator configuration. Avoid writing ad hoc values into cgroup files as persistent configuration.

**Key references:** `man lscpu`, `man mpstat`, `man pidstat`, `man proc_stat`, `man sched`, `man systemd.resource-control`; kernel documentation for scheduler statistics and cgroup v2.

Explore the other topics in the [Linux System Map](../Linux%20System%20Map.md).
