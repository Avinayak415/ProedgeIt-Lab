**Task 2.1  Know your server
- Level: Basic
- Real-time scenario  You get SSH access to a new server. Before changing anything, an admin first finds out what the server is.**

**1. Find the operating system and kernel:**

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


