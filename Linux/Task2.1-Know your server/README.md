# Task 2.1  Know your server
- Level: Basic
- Real-time scenario  You get SSH access to a new server. Before changing anything, an admin first finds out what the server is.
---
## 1. Find the operating system and kernel:

```bash
cat /etc/os-release
```

**Purpose:** Displays Linux distribution details, including its name, version, and release information.

**Command breakdown:**

- | `cat` | Display the content of the file. |
- | `/etc` | Linux system directory containing configuration files. |
- | `/etc/os-release` | File that contains OS identification information. |
- | `cat /etc/os-release` | It reads and displays the OS identification file, allowing us to identify which Linux distribution and version are installed. |


Knowing the distribution and version helps you determine the correct commands, package manager, security updates and software compatibility.

Screenshot – Command Execution
![Screenshot](screenshots/01-os-release.png)

---

```bash
uname -a
```
**Purpose:**  Displays detailed information about the running Linux kernel, including its kernel name, hostname, kernel release, kernel version, machine architecture and operating-system identifier.


**Command breakdown:**

- | `uname ` | Displays system information about the currently running kernel |
- | `-a` | Means all; displays all available information from this command's standard set of fields. |
- | `uname -a` | displays detailed information about the running Linux kernel, including its kernel name, hostname, kernel release, kernel version, machine architecture and operating-system identifier. |

An administrator runs this command to identify the kernel version and CPU architecture when troubleshooting compatibility, kernel-related issues, or security updates. 

**Screenshot – Command Execution**
![Screenshot](screenshots/02-uname-a.png)


---

```bash
hostnamectl
```
**Purpose:** Command used to view or manage the system hostname , os , kernel, architecture and virtualisation information.


**Command breakdown:**

- | `hostnamectl ` | Command used to view or manage the system hostname , os , kernel, architecture and virtualisation information. |

System administrators use this to quickly identify the server, OS, kernel, and architecture before troubleshooting or making configuration changes.

**Screenshot – Command Execution**
![Screenshot](screenshots/03-hostnamectl.png)

---
## 2. Find how long it has been running and who is logged in:

```bash
uptime
```

**Command breakdown:**

- | `uptime ` | Shows how long the system has been running, the number of logged-in users, and system load averages. |

A Linux administrator uses this to check server availability and whether the system may be experiencing high load.

Load average indicates the average number of tasks waiting for or using CPU resources. 
System  load  averages  is  the  average  number  of processes that are either in a runnable or uninterruptable state.  A process in a runnable state is either using the CPU or waiting to use the CPU.  A process in uninterruptable state is waiting for some I/O access, eg waiting for disk.  The averages are taken over the three time intervals.  Load averages are not normalized for the number of CPUs in  a system, so a load average of 1 means a single CPU system is loaded all the time while on a 4 CPU system it means it was idle 75% of the time.

On a production Linux server, administrators use uptime to check:
- How long the server has been running
- Whether the server recently restarted
- How busy the system is

**Screenshot – Command Execution**
![Screenshot](screenshots/04-uptime.png)

---

```bash
who
```

**Command breakdown:**

- | `who ` | Displays information about currently logged-in users. |

Identifies who is currently logged in, which terminal they are using, and when they logged in. Administrators use this to check active user sessions, investigate unexpected logins, and monitor server access.
pts means pseudo-terminal slave. It represents a terminal session provided through a terminal emulator.

**Screenshot – Command Execution**
![Screenshot](screenshots/05-who.png)

---

```bash
last | head
```

**Command breakdown:**

- | `last ` | This command display the historical login information. It reads login history from /var/log/wtmp.|
- | `|` | Pipe symbol; sends the output of last to the next command.|
- | `head` | This command used to the beginning of the file or command output. By default it display the first 10 lines.|
- | `last | head` | Displays the 10 most recent records from Linux login and reboot history.|


**Screenshot – Command Execution**
![Screenshot](screenshots/06-last-head.png)

---
## 3. Find the hardware: CPU, memory and disk:

```bash
lscpu | head -15
```

**Command breakdown:**

- | `lscpu` | Displays CPU architecture and processor information, limited to the first 15 lines|

Retrieves CPU information and displays only the first 15 lines to keep the output manageable.
We use this information to understand  the compute resources available to a server. For example : number of cpu, cpu architecture, number of cores, number of threads, cpu model and cpu vendor.


**Screenshot – Command Execution**
![Screenshot](screenshots/07-lscpu-head.png)

---

```bash
nproc
```

**Command breakdown:**

- | `nproc` | Reports the number of available processing units. Displays the number of processing units available to the current Linux environment.|

**Screenshot – Command Execution**
![Screenshot](screenshots/08-nproc.png)

---
```bash
df -h
```

**Command breakdown:**

- | `df ` | Reports filesystem disk-space usage.|
- | `-h ` | Displays sizes in human-readable units (KB, MB, GB) .|


Shows filesystem size, used space, available space, usage percentage, and mount location. 
Administrators use this command to monitor disk capacity and prevent applications from failing because a filesystem is full.


**Screenshot – Command Execution**
![Screenshot](screenshots/10-df-h.png)

---

## 4. Check and change the time zone:

```bash
timedatectl 
```

**Command breakdown:**

- | `timedatectl` |Command used to view and manage system time settings.|

Shows the system's current local time, UTC time, configured timezone, and whether network time synchronization is active. Correct timezone configuration is important for application logs, monitoring, scheduled jobs (cron), and troubleshooting incidents across different regions.

---

```bash
sudo timedatectl set-timezone Asia/Kolkata
```
- | `sudo  ` | Runs the command with administrator privileges .|
- | `timedatectl ` | manage system time setting.|
- | `set-timezone ` | Changes the configured timezone. |
- | `Asia/Kolkata ` | IANA timezone identifier for India.|
- |`sudo timedatectl set-timezone Asia/Kolkata`| Changes the system timezone from UTC to India Standard Time. |

**Screenshot – Command Execution**
![Screenshot](screenshots/11-timedatectl-asia-kolkata.png)

---

```bash
date
```
- | `date  ` | Displays current date and time.|


**Screenshot – Command Execution**
![Screenshot](screenshots/12-date.png)

---

## 5. Change the hostname to lab-server-01 and check again with hostnamectl:


```bash
sudo hostnamectl set-hostname lab-server-01
```
- | `sudo  ` | Runs the command with administrator privileges .|
- | `hostnamectl` | Manage system hostname. |
- | `set-hostname` | Set a new hostname. |
- | `lab-server-01` | New hostname. |

Hostnames help administrators identify servers by their role, environment, or application. 

**Screenshot – Command Execution**
![Screenshot](screenshots/13-hostname-changed.png)

---



