Task 2.1  Know your server
Level: Basic
Real-time scenario  You get SSH access to a new server. Before changing anything, an admin first finds out what the server is.
What to do

1. Find the operating system and kernel:

```bash
cat /etc/os-release
```

**Purpose:** Displays Linux distribution details, including its name, version, and release information.

**Command breakdown:**

| Command | Meaning |

| `cat` | Display the content of the file. |
| `/etc` | Linux system directory containing configuration files. |
| `/etc/os-release` | File that contains OS identification information. |
| `cat /etc/os-release` | It reads and displays the OS identification file, allowing us to identify which Linux distribution and version are installed. |


Knowing the distribution and version helps you determine the correct commands, package manager, security updates and software compatibility.

Screenshot – Command Execution
![Screenshot](screenshots/01-os-release.png)

