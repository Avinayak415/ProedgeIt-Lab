# Task 2.9 – Process Management

- **Level:** Basic
- **Real-time scenario:** A program is hanging, and a long-running job must continue running even after you close the terminal.

---

## 1. Look at the running processes

### Display the running processes

```bash
ps -ef | head
```

**Command breakdown:**

- `ps` — reports currently running processes.
- `-e` — selects all processes.
- `-f` — displays full-format details, including UID, PID, PPID, and command.
- `|` — sends the output of `ps` to the next command.
- `head` — displays the first 10 lines by default.
- `ps -ef | head` — displays the first 10 lines of the system's process list, including the header.

**Screenshot – Command Execution**

![Screenshot](screenshots/01-ps-ef.png)

### Search for nginx processes

```bash
ps aux | grep nginx
```

**Command breakdown:**

- `ps` — displays process information.
- `a` — includes processes associated with terminals.
- `u` — displays user-oriented details.
- `x` — includes processes without a controlling terminal.
- `|` — passes the output to the next command.
- `grep nginx` — filters lines containing `nginx`.
- `ps aux | grep nginx` — lists processes in detailed format and filters the output to show entries containing `nginx`.

**Screenshot – Command Execution**

![Screenshot](screenshots/02-ps-aux-nginx.png)

### Find processes by name

```bash
pgrep -a nginx
```

**Command breakdown:**

- `pgrep` — searches for running processes by name or pattern.
- `-a` — displays the process ID and full command line.
- `nginx` — the process name to search for.
- `pgrep -a nginx` — finds processes whose names match `nginx` and displays their PIDs along with their full command lines.

**Screenshot – Command Execution**

![Screenshot](screenshots/03-pgrep-nginx.png)

### Display the process tree

```bash
pstree | head
```

**Command breakdown:**

- `pstree` — displays processes in a parent-child tree format.
- `|` — passes the output to the next command.
- `head` — displays the first 10 lines.
- `pstree | head` — displays the process hierarchy as a tree and shows only its first 10 lines.

**Screenshot – Command Execution**

![Screenshot](screenshots/04-pstree.png)

---

## 2. Run a job in the background and bring it back

### Start a background job

```bash
sleep 300 &
```

**Command breakdown:**

- `sleep` — pauses execution.
- `300` — the duration in seconds.
- `&` — runs the command in the background, keeping the terminal available.

**Screenshot – Command Execution**

![Screenshot](screenshots/05-sleep-background.png)

### List the jobs

```bash
jobs
```

**Command breakdown:**

- `jobs` — lists background and suspended jobs started from the current shell.

**Screenshot – Command Execution**

![Screenshot](screenshots/06-jobs.png)

### Bring the job to the foreground

```bash
fg %1
```

**Command breakdown:**

- `fg` — brings a background or suspended job into the foreground.
- `%1` — refers to job number 1, which was started with `sleep 300 &`.

The `sleep` process will occupy the terminal while it runs.

**Screenshot – Command Execution**

![Screenshot](screenshots/07-fg-ctrl-z.png)

Press `Ctrl+Z` to pause the job, then run:

### Resume the job in the background

```bash
bg %1
```

**Command breakdown:**

- `bg` — resumes a stopped job in the background.
- `%1` — specifies job number 1.

**Screenshot – Command Execution**

![Screenshot](screenshots/08-bg.png)

---

## 3. Run a job that survives logout

```bash
nohup sleep 600 &
```

**Command breakdown:**

- `nohup` — runs a command so that it ignores the hangup signal (`SIGHUP`), helping it continue after terminal logout.
- `sleep` — waits without performing another action.
- `600` — waits for 600 seconds (10 minutes).
- `&` — runs the command in the background.

**Screenshot – Command Execution**

![Screenshot](screenshots/09-nohup-sleep.png)

---

## 4. Stop a process

Find its PID and ask it to terminate gracefully first. Force termination only if needed.

### Find the sleep process and its PID

```bash
ps aux | grep sleep
```

**Command breakdown:**

- `ps` — Process Status; displays information about processes currently running on the system.
- `a` — shows processes associated with terminals for users, not just the current user.
- `u` — displays processes in a user-oriented detailed format, including the user, CPU usage, memory usage, and PID.
- `x` — includes processes that are not attached to a terminal.
- `aux` — combined options that show a broad list of processes with detailed information.
- `|` — pipe operator; sends the output of the `ps aux` command as input to the next command.
- `grep` — searches input text for lines matching a specified pattern.
- `sleep` — the search pattern. It filters the process listing to show lines containing `sleep`.

This command is used to search for currently running processes whose commands contain the word `sleep` and identify their Process IDs (PIDs).

**Screenshot – Command Execution**

![Screenshot](screenshots/10-find-sleep-pid.png)

### Terminate the process gracefully

```bash
kill -15 <PID>
```

**Command breakdown:**

- `kill` — a Linux command used to send a signal to a process. Despite its name, it can send signals other than termination.
- `-15` — specifies signal number 15, which is `SIGTERM` (termination request).
- `<PID>` — replace this placeholder with the PID of the process identified in the previous command.
- `kill -15 <PID>` — sends a **SIGTERM signal** to the specified process, requesting that it terminate gracefully.

**Screenshot – Command Execution**

![Screenshot](screenshots/11-kill-15.png)

### Force termination if necessary

```bash
kill -9 <PID>
```

`kill -9 <PID>` — sends **SIGKILL (signal 9)** to the specified process, forcing Linux to terminate it immediately.

**Screenshot – Command Execution**

![Screenshot](screenshots/12-kill-9.png)

### Terminate processes by name

```bash
pkill sleep
```

**Command breakdown:**

- `pkill` — sends a signal to processes selected by name or other matching criteria.
- `sleep` — the process name pattern to match.
- `pkill sleep` — terminates processes by matching their process name rather than requiring you to specify each PID.

**Screenshot – Command Execution**

![Screenshot](screenshots/13-pkill-sleep.png)

---

## 5. Change process priority

Start a job with `nice -n 10 sleep 500 &` and change its priority with `renice 15 -p <PID>`.

```bash
nice -n 10 sleep 500 &
```

**Screenshot – Command Execution**

![Screenshot](screenshots/14-nice-sleep.png)

```bash
renice 15 -p <PID>
```

**Screenshot – Command Execution**

![Screenshot](screenshots/15-renice.png)

---

## 6. Difference between SIGTERM and SIGKILL

Write the difference between `kill -15` (`SIGTERM`) and `kill -9` (`SIGKILL`) in your notebook.

---

## Expected result

You can list, pause, background, stop, and reprioritise a process.

---

## Interview follow-up

- What is a zombie process?
- What is a PID?
- When is `kill -9` acceptable?
