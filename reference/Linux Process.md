# Linux Processes: Red Hat, Ubuntu and Azure Linux

Find what's running, what's slowing it down, and what to do next. A running process is not always a healthy service.

**OS codes:** `1` = Azure Linux; `2` = Ubuntu; `3` = RHEL; `3a` = 1 + 2; `4` = 1 + 3; `5` = 2 + 3; `6` = all three.

Replace `PID`, `UNIT`, `USER` and other uppercase placeholders; `UNIT` could be `nginx.service`. Commands assume Bash on systemd hosts; tools and permissions vary by image. Confirm targets before changes. Tracing and dumps can interrupt work or expose secrets.

## 1. What's running?

Find the application and its workers before deciding which process needs attention.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | OS and kernel | `cat /etc/os-release; uname -r` | Azure Linux is a distribution, not every Linux VM hosted in Azure. |
| 6 | Running processes | `ps -eo pid,ppid,user,stat,etime,pcpu,pmem,args` | Owner, parent, age and usage. CPU percentage is a lifetime average. |
| 6 | Find an application | `pgrep -af PATTERN` | Matches full command lines; use `pgrep -ax NAME` for an exact process name. |
| 6 | Workers and parents | `pstree -aps PID` | Shows the current ancestry and descendants; identify the supervisor and workers. |
| 6 | Biggest memory users | `ps -eo pid,user,rss,args --sort=-rss` | Resident memory in KiB; shared memory can be counted in several processes. |
| 6 | Busy threads | `top -H -p PID` | One busy thread can limit the application even when other CPUs are idle. |
| 6 | Process state | `ps -p PID -o pid,ppid,stat,comm` | `R`: runnable; `S`: sleeping; `D`: uninterruptible wait; `T`: stopped; `Z`: exited but not reaped. Sleeping is often normal. |

## 2. Why is it running?

Find what launched it and why it may keep coming back.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | Managing service | `systemctl status PID --no-pager` | Identifies the unit where available; containers may need the host/runtime view. |
| 6 | Launch command and restart rules | `systemctl cat UNIT --no-pager` | Read `ExecStart=`, `Restart=` and drop-ins. A supervisor may replace a killed worker. |
| 6 | Scheduled launches | `systemctl list-timers --all --no-pager; crontab -l` | Match launch times with logs. The crontab shown belongs only to the current user. |
| 6 | Actual executable | `readlink /proc/PID/exe` | `(deleted)` can mean an old binary is still running after replacement. |
| 6 | Launch arguments | `tr '\0' '\n' < /proc/PID/cmdline` | Compare with the intended deployment; applications can alter displayed arguments. |
| 6 | Working paths | `readlink /proc/PID/cwd; readlink /proc/PID/root` | Wrong paths can explain "works in my shell, fails as a service." |
| 6 | Launch environment | `tr '\0' '\n' < /proc/PID/environ` | Inspect privately for missing settings; may contain credentials and not reflect later changes. |

## 3. Who owns it?

Check the account's access and find the service owner before making changes.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | Runtime account | `ps -p PID -o pid,ruser,euser,rgroup,egroup,args` | Effective identity matters for access; it may differ from the launching user. |
| 6 | Actual process groups | `grep -E '^(Uid\|Gid\|Groups):' /proc/PID/status` | Compare with `id USER`; running processes can retain older group membership. |
| 6 | Configured service account | `systemctl show UNIT -p User -p Group -p DynamicUser` | Compare configured identity with the actual process. |
| 6 | Owner/runbook clues | `systemctl show UNIT -p Description -p Documentation -p FragmentPath` | Follow the unit's documentation or deployment inventory; Linux does not automatically record the responsible team. |

## 4. Is it secure?

Look for unnecessary access and unexpected connections; these checks are not proof that a process is safe.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 4 | Executable package | `rpm -qf /resolved/executable` | Use the path from `readlink /proc/PID/exe`; package ownership alone does not prove integrity. |
| 2 | Executable package | `dpkg-query -S /resolved/executable` | Trace unpackaged binaries back to the deployment. |
| 6 | Extra privileges | `getpcaps PID; grep -E '^(NoNewPrivs\|Seccomp):' /proc/PID/status` | Non-root processes can still have powerful privileges. |
| 6 | Listening ports and peers | `ss -lntup; ss -tpn` | Compare listeners and connections with the service's purpose; permissions affect owner visibility. |
| 6 | Open files | `lsof -p PID` | Unexpected files, sockets or credential files deserve investigation. |
| 6 | Service protection | `systemd-analyze security UNIT --no-pager` | Review weak sandbox settings; this is not a vulnerability scan. |
| 2 | AppArmor | `aa-status` | Check whether the workload's profile is enforcing, where installed/enabled. |
| 4 | SELinux | `getenforce; ps -eZ; ausearch -m AVC,USER_AVC -ts recent` | Check process labels and denials. Fix labels/policy rather than disabling enforcement. |
| 6 | Container view | `lsns -p PID; nsenter -t PID -n -- ss -lnt` | A container's listeners may not appear in the host's network view. |

## 5. What's slowing it down?

Busy can be healthy. Look for waiting, rising memory, or resource limits alongside slow requests and growing queues.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | CPU, memory and I/O samples | `pidstat -t -u -r -d -w -p PID 1 10` | Ten seconds of activity, including threads; compare with application progress. |
| 6 | Host contention | `vmstat 1 10` | Queued work, blocked tasks and swapping. Ignore the first report for current rates; it generally covers time since boot. |
| 6 | Memory growth | `cat /proc/PID/smaps_rollup` | Compare repeated samples under similar load. PSS shares out shared memory; one large reading does not prove a leak. |
| 6 | Waiting threads | `ps -L -p PID -o lwp,stat,wchan:32,comm` | Persistent waits are clues; `D` does not always mean disk I/O, and hidden wait names are inconclusive. |
| 6 | I/O counters | `cat /proc/PID/io` | Compare deltas; application bytes and physical storage traffic differ because of caching. |
| 6 | File and thread limits | `prlimit --pid PID; ls /proc/PID/fd/ \| wc -l; grep '^Threads:' /proc/PID/status` | Compare use with limits before raising them; fix leaks or runaway workers first. |
| 6 | Host resource stalls | `cat /proc/pressure/{cpu,memory,io}` | Shows time lost waiting for resources where supported, not just utilization. |
| 6 | Workload group and cgroup version | `cat /proc/PID/cgroup; findmnt -t cgroup,cgroup2` | Locate the resource group before inspecting its limits; include all workers. |
| 6 | Group usage and limits | `systemctl show UNIT -p ControlGroup -p CPUQuotaPerSecUSec -p MemoryCurrent -p MemoryHigh -p MemoryMax -p TasksCurrent -p TasksMax` | A service can hit its own limit while the host has spare capacity. Parent-group limits also apply. |
| 6 | Cgroup v2 failures | `cat /sys/fs/cgroup/GROUP/cpu.stat /sys/fs/cgroup/GROUP/memory.events /sys/fs/cgroup/GROUP/pids.events` | Replace `GROUP` with the located group path. Compare throttling, out-of-memory and task-limit event deltas; v2 only. |
| 6 | Cgroup v1 CPU throttling | `cat /sys/fs/cgroup/CPU_CONTROLLER/GROUP/cpu.stat` | Use the actual CPU-controller mount and group from the preceding checks; v1 layout differs from v2. |
| 6 | Slow or failing system calls | `strace -f -tt -T -p PID` | Keep captures brief; overhead can be significant. Ctrl+C detaches. Repeated errors may be normal probes. |
| 6 | Thread stacks | `gdb -p PID` | Stops the target: only when interruption is acceptable. In GDB run `thread apply all bt`, then `detach` and `quit`. A lock wait alone is not proof of deadlock. |

## 6. How can we ease the pressure?

Change one thing, then check whether response times and completed work improve.

| OS | Action | Command | When it helps / caution |
|---|---|---|---|
| 6 | Lower a competing batch job's priority | `renice -n 10 -p PID` | Only if this lowers its current priority; inspect `ps -p PID -o ni,args` first. Does not add CPU capacity or remove quotas. |
| 6 | Adjust a justified service limit | `systemctl edit UNIT` | Change only the measured constraint, such as `MemoryMax=` or `LimitNOFILE=`. Check host capacity; more workers or higher limits can worsen overload. |
| 6 | Read changed unit settings | `systemctl daemon-reload; systemctl cat UNIT --no-pager` | Rereads definitions, not the application. Some settings require a planned restart; verify runtime values afterward. |
| 6 | Find deleted files holding disk space | `lsof -a -p PID +L1` | Use documented log reopening or a controlled restart to close references; deleting the name again will not free space. |
| 6 | Find unreaped children | `ps -eo pid,ppid,stat,args \| awk 'NR == 1 \|\| $3 ~ /^Z/'` | Investigate the listed parent with `ps -fp PPID`. The parent must reap children; killing a zombie does not help. |

## 7. Can it be stopped safely?

Drain incoming work first where supported. Prefer service controls over killing individual workers.

| OS | Action | Command | What to check |
|---|---|---|---|
| 6 | Inspect shutdown rules | `systemctl show UNIT -p KillMode -p KillSignal -p TimeoutStopUSec -p TriggeredBy` | Check cleanup time and activation sources; timers, sockets or an orchestrator may bring it back. |
| 6 | Reload application configuration | `systemctl reload UNIT` | Only if the service supports reload; verify logs and health afterward. |
| 6 | Stop or restart the service | `systemctl stop UNIT` or `systemctl restart UNIT` | Affects the managed workload. Confirm workers exited or recovered, not just the main PID. |
| 6 | Stop an unmanaged process | `kill -TERM PID` | Reconfirm identity first; allow cleanup and verify exit. PIDs can be reused. |
| 6 | Force exit as a last resort | `kill -KILL PID` | No cleanup. A process in an uninterruptible wait may still not exit immediately. |
| 6 | Check recovery | `systemctl status UNIT --no-pager; journalctl -u UNIT -n 30 --no-pager` | Check application health and completed requests too; an active unit alone is insufficient. |

## 8. What happened earlier?

Match application failures with service and kernel events before calling a restart the fix.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | Recent service events | `journalctl -u UNIT -b --since "30 minutes ago" --no-pager` | Startup, errors, shutdown and restarts in the same time window. |
| 6 | Last exit and restart count | `systemctl show UNIT -p Result -p ExecMainStatus -p NRestarts` | Current manager state, not a complete historical record. |
| 6 | One process's logs | `journalctl -b _PID=PID --since "30 minutes ago" --no-pager` | Confirm time and executable: a PID can be reused within one boot. |
| 6 | Previous boot | `journalctl --list-boots --no-pager; journalctl -u UNIT -b -1 --no-pager` | Available only if older journals were retained. |
| 6 | Kernel failures | `journalctl -k -b --since "30 minutes ago" --no-pager` | Look for out-of-memory kills and faults. Start here on Azure Linux too; do not assume text logs exist. |
| 3 | RHEL text logs | `tail -n 100 /var/log/messages` | Only where syslog routes messages to this file. |
| 2 | Ubuntu text logs | `tail -n 100 /var/log/syslog /var/log/kern.log` | Only where configured; also check application logs. |
| 6 | Recorded audit events | `ausearch -p PID -ts recent` | Requires audit tools and collection rules. Missing records do not prove an action never happened. |
| 6 | Crash-dump routing | `cat /proc/sys/kernel/core_pattern; prlimit --pid PID --core` | Check the collector and the live process's dump limit before expecting a dump. |
| 6 | Retained dumps | `coredumpctl list --no-pager; coredumpctl info PID --no-pager` | Requires systemd collection; verify timestamp and identity. Azure Linux images may not include a collector. |
| 6 | Debug a saved dump | `gdb /path/to/executable /path/to/core` | Match the captured executable, libraries and symbols; protect dump contents. |
| 2 | Ubuntu crash reports | `ls -lt /var/crash/` | Apport reports only where enabled/configured. |
| 3 | RHEL crash reports | `abrt-cli list` | Requires installed/configured ABRT; do not assume it exists on Azure Linux. |

## 9. How do we keep watch?

Watch the service across PID changes. Keep history before the next incident.

| OS | Check | Command | What to notice |
|---|---|---|---|
| 6 | One-minute resource sample | `pidstat -u -r -d -w -p PID 5 12` | Useful for investigation; ongoing history needs an existing metrics agent with process/group collection enabled. |
| 6 | Follow service logs | `journalctl -fu UNIT` | Follows the service across restarts; Ctrl+C stops following. |
| 6 | Watch worker-group usage | `systemd-cgtop` | Includes child workers; accounting and available metrics depend on configuration. Press `q` to exit. |
| 6 | Check log retention | `journalctl --disk-usage; journalctl --list-boots --no-pager` | Confirm older boots exist; arrange persistent/central logs if the required history is missing. |

Use the existing application dashboard for response time, errors and queue age; CPU alone is not a service-health alert.

## 10. Can it run faster or across more machines?

Measure the bottleneck first. More workers help only when the application can safely share the work.

| OS | Check / experiment | Command | What to notice |
|---|---|---|---|
| 6 | CPU hotspots | `perf record -g -p PID -- sleep 10` then `perf report` | Find expensive code before changing it; symbols and profiling permissions matter. CPU samples miss blocked time. |
| 6 | CPU counters | `perf stat -p PID -- sleep 10` | Compare the same workload before/after a change; available events vary. |
| 6 | CPU restrictions | `taskset -pc PID; systemctl show UNIT -p CPUQuotaPerSecUSec -p AllowedCPUs` | Check whether affinity or quota restricts available CPUs; other threads can have different affinity. |
| 6 | Check a worker template | `systemctl cat WORKER@.service --no-pager` | Requires an existing application-specific template whose instances safely share a queue or use separate partitions. |
| 6 | Add local workers | `systemctl start WORKER@1.service WORKER@2.service` | Only with that validated template and spare capacity. Compare throughput, response time, memory and database load. |
| 6 | Start a worker on another host | `ssh HOST 'systemctl start WORKER@1.service'` | Requires authorized service-control access and an already-deployed worker/configuration. Validate shared state, duplicate-job handling and graceful draining first. |

Keep a change only if completed work or response time improves without increasing errors or overloading dependencies. There is no generic Linux command that makes an arbitrary process distributed.

**Tool notes:** `sysstat` provides `pidstat`; `psmisc` provides `pstree`. Use `apt` on Ubuntu, `dnf` on RHEL, `tdnf` on Azure Linux 3.0, and `dnf` on Azure Linux 4. Profiling/debugging tools may need extra packages and approved permissions; minimal containers may need host/runtime inspection.

Azure Linux references: [3.0 package tooling](https://github.com/microsoft/azurelinux/blob/3.0/SPECS/tdnf/tdnf.spec), [current package management](https://learn.microsoft.com/en-us/azure/azure-linux/package-management-overview), [SELinux](https://learn.microsoft.com/en-us/azure/azure-linux/security-enhanced-linux-security).
