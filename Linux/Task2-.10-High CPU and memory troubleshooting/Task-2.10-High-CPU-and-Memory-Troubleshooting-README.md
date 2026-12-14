# Task 2.10 – High CPU and Memory Troubleshooting

- **Level:** Intermediate
- **Real-time scenario:** The monitoring dashboard shows 100% CPU usage and almost no free memory on one server.
- **Objective:** Identify the process consuming the most CPU or memory, inspect system load and swap usage, stop an unnecessary or runaway process safely, and check whether the Linux Out-Of-Memory (OOM) killer terminated any processes.

> **Lab safety:** Run the CPU-load test only on a practice or test machine. The `yes` command intentionally consumes CPU. Start only two or three instances, monitor the system, and stop them after collecting the required output.

---

## 1. Create CPU load for testing

```bash
yes > /dev/null &
```

Run the command two or three times to create multiple background CPU-intensive processes.

**Purpose:** Starts a process that continuously generates output and redirects that output to `/dev/null`. This creates CPU load without filling the terminal with text.

**Command breakdown:**

- `yes` — continuously prints `y` to standard output.
- `>` — redirects standard output.
- `/dev/null` — a special device that discards anything written to it.
- `&` — runs the command in the background so the terminal remains available.
- `yes > /dev/null &` — runs `yes` continuously in the background while discarding its output.

**Screenshot – Command Execution**

![Screenshot](screenshots/01-cpu-load.png)

---

## 2. Find the process using the CPU

### Display processes interactively

```bash
top
```

**Purpose:** Displays a real-time view of system resource usage and running processes.

**What to check:**

- CPU usage shown for each process.
- Memory usage shown for each process.
- The process ID (PID) and process name.
- Overall CPU and memory information near the top of the display.

Press `q` to quit `top`.

**Screenshot – Command Execution**

![Screenshot](screenshots/02-top-cpu.png)

### List the five processes using the most CPU

```bash
ps aux --sort=-%cpu | head -5
```

**Purpose:** Displays the five processes with the highest CPU usage.

**Command breakdown:**

- `ps` — displays information about running processes.
- `a` — includes processes associated with terminals.
- `u` — displays user-oriented process details, such as owner and resource usage.
- `x` — includes processes without a controlling terminal.
- `--sort=-%cpu` — sorts processes by CPU usage in descending order.
- `|` — pipe; sends the output of one command to the next command.
- `head -5` — displays the first five lines of the output.
- `ps aux --sort=-%cpu | head -5` — lists the five highest-CPU processes, including the header line.

**Screenshot – Command Execution**

![Screenshot](screenshots/03-ps-cpu.png)

### Check system uptime and load average

```bash
uptime
```

**Purpose:** Displays how long the system has been running, the number of logged-in users, and the system load averages.

**What to check:**

- The 1-minute, 5-minute, and 15-minute load averages.
- Compare the load average with the number of available CPU cores reported by `nproc`.

```bash
nproc
```

**Purpose:** Displays the number of processing units available to the current process.

A load average is the average number of tasks that are running or waiting for CPU time, and on Linux it also includes tasks in uninterruptible sleep (often waiting for I/O). Compare it with the CPU count as a guide; it is not a direct CPU-percentage measurement.

**Screenshot – Command Execution**

![Screenshot](screenshots/04-uptime-nproc.png)

---

## 3. Sort processes by CPU and memory in `top`

```bash
top
```

**Purpose:** Allows interactive inspection of processes and system resource usage.

**Useful keys inside `top`:**

- `P` — sorts the process list by CPU usage.
- `M` — sorts the process list by memory usage.
- `q` — quits `top`.

Observe the load average at the top of the display and compare it with the output of `nproc`.

**Screenshot – Command Execution**

![Screenshot](screenshots/05-top-memory.png)

---

## 4. Check memory and swap usage

### Display memory and swap information

```bash
free -h
```

**Purpose:** Displays total, used, and available memory, along with swap usage.

**Command breakdown:**

- `free` — reports physical memory and swap usage.
- `-h` — displays values in human-readable units such as KiB, MiB, and GiB.
- `free -h` — displays memory and swap information in a readable format.

**What to check:**

- `total` — total memory or swap available.
- `used` — memory or swap currently in use.
- `free` — memory that is completely unused.
- `available` — an estimate of memory available for starting new applications without swapping.
- `Swap` — the total, used, and free swap space.

**Screenshot – Command Execution**

![Screenshot](screenshots/06-free-memory.png)

### Monitor memory and system activity

```bash
vmstat 1 5
```

**Purpose:** Displays virtual-memory and system activity statistics at one-second intervals for five reports.

**Command breakdown:**

- `vmstat` — displays virtual memory, process, CPU, and I/O statistics.
- `1` — sets the reporting interval to one second.
- `5` — requests five reports.
- `vmstat 1 5` — displays five reports, one second apart.

**What to check:**

- `r` — processes waiting for CPU time.
- `b` — processes blocked while waiting.
- `swpd` — amount of virtual memory used.
- `si` and `so` — memory swapped in and swapped out per second.
- `free` — idle memory.
- `wa` — percentage of CPU time spent waiting for I/O.

The first `vmstat` report generally represents averages since boot. Use the following interval reports to observe current activity.

**Screenshot – Command Execution**

![Screenshot](screenshots/07-vmstat.png)

### List the five processes using the most memory

```bash
ps aux --sort=-%mem | head -5
```

**Purpose:** Displays the five processes with the highest memory usage.

**Command breakdown:**

- `ps` — displays information about running processes.
- `aux` — includes processes across users, including those without a controlling terminal, and displays user-oriented details.
- `--sort=-%mem` — sorts processes by memory usage in descending order.
- `|` — passes the output to the next command.
- `head -5` — displays the first five lines, including the header.
- `ps aux --sort=-%mem | head -5` — lists the five highest-memory processes.

**Screenshot – Command Execution**

![Screenshot](screenshots/08-ps-memory.png)

---

## 5. Stop the high-resource process safely

First identify the correct PID from `top` or the `ps` output. Stop only the process that you have identified as the test or unwanted process.

```bash
kill -15 <PID>
```

**Purpose:** Sends the `SIGTERM` signal to request that the process terminate gracefully.

**Command breakdown:**

- `kill` — sends a signal to a process.
- `-15` — sends signal 15 (`SIGTERM`), which asks the process to terminate.
- `<PID>` — replace this placeholder with the actual process ID.
- `kill -15 <PID>` — requests a graceful shutdown of the specified process.

Check whether the process has stopped:

```bash
ps -p <PID>
```

If the process does not stop after a reasonable wait, use `SIGKILL` as a last resort:

```bash
kill -9 <PID>
```

- `-9` — sends `SIGKILL`, which forces the process to stop. The process cannot handle or ignore this signal and does not get an opportunity to clean up.

**Important:** Use `kill -9` only when graceful termination with `kill -15` has failed. Verify the PID before sending either signal.

**Screenshot – Command Execution**

![Screenshot](screenshots/09-stop-process.png)

---

## 6. Check whether the OOM killer terminated a process

### Search kernel messages

```bash
sudo dmesg -T | grep -i 'killed process'
```

**Purpose:** Searches kernel messages for records indicating that Linux killed a process, which can happen when the system runs out of memory.

**Command breakdown:**

- `sudo` — runs the command with elevated privileges.
- `dmesg` — displays kernel ring-buffer messages.
- `-T` — converts kernel timestamps into human-readable date and time where possible.
- `|` — passes the kernel messages to the next command.
- `grep` — searches text for a matching pattern.
- `-i` — makes the search case-insensitive.
- `'killed process'` — the text pattern being searched for.
- `sudo dmesg -T | grep -i 'killed process'` — searches kernel messages for process-kill records.

**Screenshot – Command Execution**

![Screenshot](screenshots/10-dmesg-oom.png)

### Search kernel journal messages for OOM events

```bash
sudo journalctl -k | grep -i oom
```

**Purpose:** Searches the kernel journal for messages containing `oom`, which may indicate an Out-Of-Memory event.

**Command breakdown:**

- `sudo` — runs the command with elevated privileges.
- `journalctl` — queries logs collected by the systemd journal.
- `-k` — displays kernel messages only.
- `|` — passes the output to the next command.
- `grep` — searches text for a matching pattern.
- `-i` — makes the search case-insensitive.
- `oom` — searches for messages containing the OOM keyword.
- `sudo journalctl -k | grep -i oom` — searches kernel journal messages for OOM-related events.

If the commands return no matching lines, that does not by itself prove that an OOM event never occurred. Logs may have rotated, the relevant messages may not be retained, or the event may be recorded with different wording.

**Screenshot – Command Execution**

![Screenshot](screenshots/11-journalctl-oom.png)

---

## 7. Record the troubleshooting findings

After completing the checks, document the evidence rather than assuming that high CPU usage also means the system ran out of memory.

Record the following:

| Item | Finding |
|---|---|
| Host/server | `<server name>` |
| Load average (1, 5, 15 minutes) | `<values from uptime>` |
| Available CPU cores | `<value from nproc>` |
| Highest-CPU process | `<process name and PID>` |
| CPU usage | `<value from top or ps>` |
| Highest-memory process | `<process name and PID>` |
| Memory usage | `<value from top or ps>` |
| Total and available memory | `<values from free -h>` |
| Swap usage | `<values from free -h>` |
| `vmstat` observations | `<r, b, si, so and wa observations>` |
| OOM evidence | `<matching kernel/journal message, or no matching message found>` |
| Action taken | `<SIGTERM sent / SIGKILL required / no process stopped>` |
| Result | `<process stopped and resource usage checked again>` |

**Finding:** State which process was responsible for the high resource usage, how much CPU and memory it consumed, what action you took, and whether kernel logs showed evidence of an OOM event.

**Screenshot – Troubleshooting Findings**

![Screenshot](screenshots/12-troubleshooting-findings.png)

---

## Expected result

- Identify the process consuming the most CPU.
- Identify the process consuming the most memory.
- Inspect CPU load average and compare it with the number of available CPU cores.
- Check physical memory and swap usage.
- Use `vmstat` to observe memory, swap, CPU, and I/O activity.
- Stop the identified test or unwanted process gracefully, using `kill -9` only if necessary.
- Search kernel logs for evidence of OOM-killer activity.
- Document the process, resource usage, action taken, and findings.

---

## Interview follow-up

### 1. What is load average?

Load average represents the average number of tasks that are running or waiting for CPU time over 1, 5, and 15 minutes. On Linux, it also includes tasks in uninterruptible sleep, commonly waiting for I/O. Compare the values with the number of available CPU cores to understand whether the system may be overloaded.

### 2. What does high iowait mean?

High I/O wait (`wa`) means the CPU is spending a significant amount of time idle while I/O operations are outstanding. It can point to storage or other I/O bottlenecks, but it should be investigated alongside disk, application, and system metrics.

### 3. What is swap?

Swap is disk space that Linux can use as an extension of physical RAM. It can hold less-active memory pages when RAM is under pressure. Swap is much slower than RAM, so heavy swap activity can reduce system performance.

### 4. What is the OOM killer?

The Out-Of-Memory (OOM) killer is a Linux kernel mechanism that may terminate one or more processes when the system is critically short of memory and cannot satisfy memory demands. Kernel logs can help confirm whether an OOM event occurred and which process was killed.
