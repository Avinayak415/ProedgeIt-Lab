# Task 2.2  Files and directories
- Level: Basic
- Real-time scenario  A new joiner must be able to move around the server and handle files without any mistake.

---

## 1. Know where you are and move around:

```bash
pwd
```

**Purpose:** Stands for Print Working Directory. It displays the exact directory where you are currently working in Linux.

**Command breakdown:**

- `pwd` — prints the path of the current working directory.
- `/home` — the directory where regular users' home directories are generally located.
- `/home/avinash` — the home directory in this lab environment.

Knowing your current location helps prevent mistakes when creating, modifying, moving, or deleting files.

**Screenshot – Command Execution**

![Screenshot](screenshots/01-pwd.png)

---

```bash
ls -la
```

**Purpose:** Displays a detailed listing of all files and directories in the current location, including hidden files.

**Command breakdown:**

- `ls` — lists files and directories.
- `-l` — displays the long listing format, including permissions, owner, group, size, and modification time.
- `-a` — displays all entries, including hidden files. Hidden file names begin with a dot (`.`).
- `ls -la` — displays all files and directories in long format, including hidden entries.

System administrators use this command to inspect directory contents, file permissions, ownership, sizes, and hidden configuration files.

**Screenshot – Command Execution**

![Screenshot](screenshots/02-ls-la.png)

---

```bash
cd /var/log
```

**Purpose:** Changes the current working directory to `/var/log`, the Linux system log directory.

**Command breakdown:**

- `cd` — stands for Change Directory; changes the current working directory.
- `/var/log` — an absolute path to the directory where many system and application log files are stored.
- `cd /var/log` — moves the current working directory to `/var/log`.

Administrators commonly move to `/var/log` when investigating service errors, login activity, and other system events.

**Screenshot – Command Execution**

![Screenshot](screenshots/03-cd-var-log.png)

---

```bash
cd ~
```

**Purpose:** Changes the current working directory to the current user's home directory.

**Command breakdown:**

- `cd` — changes the current working directory.
- `~` — a shell shortcut representing the current user's home directory.
- `cd ~` — moves to the current user's home directory.

This is useful for quickly returning to a known personal working location, regardless of the directory currently open.

**Screenshot – Command Execution**

![Screenshot](screenshots/screenshots/04-cd ~.png)

---

```bash
cd -
```

**Purpose:** Switches to the previous working directory.

**Command breakdown:**

- `cd` — changes the current working directory.
- `-` — represents the previous working directory.
- `cd -` — switches back to the directory visited immediately before the current one. It also displays the directory path.

Administrators use this shortcut when moving between two directories during troubleshooting or maintenance.

**Screenshot – Command Execution**
![Screenshot](screenshots/screenshots/05-cd -.png)

---

## 2. Create a practice structure:

```bash
mkdir -p ~/lab/{docs,logs,backup}
```

**Purpose:** Creates a main practice directory named `lab` in the user's home directory, along with three subdirectories: `docs`, `logs`, and `backup`.

**Command breakdown:**

- `mkdir` — means make directory; creates directories.
- `-p` — creates parent directories if they do not already exist. It does not report an error if the requested directories already exist.
- `~` — represents the current user's home directory.
- `~/lab` — the main practice directory.
- `{docs,logs,backup}` — Bash brace expansion; creates the three subdirectories in one command.
- `mkdir -p ~/lab/{docs,logs,backup}` — creates `~/lab` and the `docs`, `logs`, and `backup` directories inside it.

A structured directory layout helps administrators keep documents, logs, and backup files organized and separate.

**Screenshot – Command Execution**

![Screenshot](screenshots/screenshots/06-mkdir -p.png)


---

```bash
touch ~/lab/docs/a.txt ~/lab/docs/b.txt
```

**Purpose:** Creates two empty files named `a.txt` and `b.txt` inside `~/lab/docs`.

**Command breakdown:**

- `touch` — creates empty files if they do not exist. If a file already exists, it updates its access and modification timestamps.
- `~/lab/docs/` — specifies the directory where the files will be created.
- `a.txt` and `b.txt` — the names of the two files.
- `~/lab/docs/a.txt ~/lab/docs/b.txt` — supplies both file paths to the same command.

Administrators use `touch` to create files quickly, including placeholder files used during application and permission testing.

**Screenshot – Command Execution**

![Screenshot](screenshots/screenshots/07-touch.png)

---

```bash
ls -R ~/lab
```

**Purpose:** Lists the contents of the `lab` directory and its subdirectories recursively.

**Command breakdown:**

- `ls` — lists files and directories.
- `-R` — means recursive; displays the contents of the specified directory and its subdirectories.
- `~/lab` — the directory whose contents should be listed.
- `ls -R ~/lab` — displays the directory structure and files under `~/lab`.

Administrators use recursive listings to inspect directory structures and confirm that files have been created in the expected locations.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/08-ls-R.png)

---

## 3. Copy, move, rename and delete:

```bash
cp ~/lab/docs/a.txt ~/lab/backup/
```

**Purpose:** Copies `a.txt` from the `docs` directory into the `backup` directory. The original file remains in `docs`.

**Command breakdown:**

- `cp` — means copy; copies files or directories.
- `~/lab/docs/a.txt` — the source file that will be copied.
- `~/lab/backup/` — the destination directory where the copy will be placed.
- `cp ~/lab/docs/a.txt ~/lab/backup/` — copies `a.txt` into the backup directory.

Administrators use file copying to create backup copies before making changes to important files.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/09-cp.png)
---

```bash
mv ~/lab/docs/b.txt ~/lab/docs/c.txt
```

**Purpose:** Renames `b.txt` to `c.txt` in the same directory.

**Command breakdown:**

- `mv` — means move; moves files or directories and can also rename them.
- `~/lab/docs/b.txt` — the source file.
- `~/lab/docs/c.txt` — the destination path and new file name.
- `mv ~/lab/docs/b.txt ~/lab/docs/c.txt` — renames `b.txt` to `c.txt` because the source and destination are in the same directory.

Administrators use `mv` to rename files and move files between directories when organizing configuration files, logs, and application data.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/10-mv.png)

---

```bash
cp -r ~/lab/docs ~/lab/docs-copy
```

**Purpose:** Copies the complete `docs` directory and its contents into a new directory named `docs-copy`.

**Command breakdown:**

- `cp` — copies files and directories.
- `-r` — means recursive; copies a directory and its contents, including subdirectories.
- `~/lab/docs` — the source directory.
- `~/lab/docs-copy` — the destination directory created for the copy.
- `cp -r ~/lab/docs ~/lab/docs-copy` — recursively copies the `docs` directory and its contents to `docs-copy`.

Administrators use recursive copying when duplicating directory structures or creating copies of application configuration and data directories.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/11-cp -r.png)

---

```bash
rm ~/lab/docs/c.txt
```

**Purpose:** Removes the file `c.txt` from the `docs` directory.

**Command breakdown:**

- `rm` — means remove; deletes files.
- `~/lab/docs/c.txt` — the path of the file to be deleted.
- `rm ~/lab/docs/c.txt` — deletes `c.txt`.

Administrators use `rm` to remove files that are no longer required. The target path should always be checked carefully before deletion.

**Screenshot – Command Execution**


![Screenshot](![Screenshot](screenshots/12-rm ~.png)

---

```bash
rm -r ~/lab/docs-copy
```

**Purpose:** Removes the `docs-copy` directory and its contents recursively.

**Command breakdown:**

- `rm` — removes files and directories.
- `-r` — means recursive; removes a directory and the contents inside it.
- `~/lab/docs-copy` — the directory to be removed.
- `rm -r ~/lab/docs-copy` — deletes the directory and its contents recursively.

Administrators use recursive removal when deleting directories that are no longer needed. Because this can delete many files, verify the directory path before running the command.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/13-rm -r ~.png)

---

## 4. Put some text in a file and read it in different ways:

```bash
echo "line one" > ~/lab/docs/a.txt
```

**Purpose:** Writes the text `line one` into `a.txt`. The `>` redirection operator creates the file if it does not exist and replaces its existing contents if it does.

**Command breakdown:**

- `echo` — prints the supplied text to standard output.
- `"line one"` — the text to be written.
- `>` — redirects standard output into a file, replacing the file's existing contents.
- `~/lab/docs/a.txt` — the destination file.
- `echo "line one" > ~/lab/docs/a.txt` — writes `line one` into the file, replacing any previous content.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/14-echo.png)

---

```bash
echo "line two" >> ~/lab/docs/a.txt
```

**Purpose:** Adds `line two` to the end of `a.txt` without removing the existing content.

**Command breakdown:**

- `echo` — prints the supplied text to standard output.
- `"line two"` — the text to be added.
- `>>` — appends standard output to the end of a file without replacing its existing contents.
- `~/lab/docs/a.txt` — the destination file.
- `echo "line two" >> ~/lab/docs/a.txt` — adds `line two` as another line in the file.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/14-echo.png)

---

```bash
cat ~/lab/docs/a.txt
```

**Purpose:** Displays the complete contents of `a.txt` in the terminal.

**Command breakdown:**

- `cat` — reads and displays file contents.
- `~/lab/docs/a.txt` — the file to be read.
- `cat ~/lab/docs/a.txt` — displays the contents of the specified file.

Administrators use `cat` to quickly inspect small configuration files, text files, and command output saved to files.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/15-cat-head-tail.png)

---

```bash
head -1 ~/lab/docs/a.txt
```

**Purpose:** Displays the first line of `a.txt`.

**Command breakdown:**

- `head` — displays the beginning of a file.
- `-1` — displays only one line.
- `~/lab/docs/a.txt` — the file to be read.
- `head -1 ~/lab/docs/a.txt` — displays only the first line of the file.

Administrators use `head` to inspect the beginning of large files, such as logs and data files, without displaying the entire file.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/15-cat-head-tail.png)

---

```bash
tail -1 ~/lab/docs/a.txt
```

**Purpose:** Displays the last line of `a.txt`.

**Command breakdown:**

- `tail` — displays the end of a file.
- `-1` — displays only one line.
- `~/lab/docs/a.txt` — the file to be read.
- `tail -1 ~/lab/docs/a.txt` — displays only the last line of the file.

Administrators use `tail` to inspect the latest entries in log files. The `-f` option can also be used to follow new log entries as they are written.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/15-cat-head-tail.png)

---

```bash
wc -l ~/lab/docs/a.txt
```

**Purpose:** Counts the number of lines in `a.txt`.

**Command breakdown:**

- `wc` — stands for word count; counts lines, words, and bytes or characters, depending on the options used.
- `-l` — counts the number of lines.
- `~/lab/docs/a.txt` — the file to be counted.
- `wc -l ~/lab/docs/a.txt` — displays the line count and the file path.

Administrators use line counts to estimate the size of text files and logs or to verify the number of records in a file.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/16-wc -l.png)

---

## 5. Open the file in an editor (nano or vi), change one line and save:

The file can be opened using either `nano` or `vi`.

```bash
nano ~/lab/docs/a.txt
```

**Purpose:** Opens `a.txt` in the Nano text editor so that its contents can be edited.

**Command breakdown:**

- `nano` — opens the Nano terminal text editor.
- `~/lab/docs/a.txt` — the file to be opened.
- `nano ~/lab/docs/a.txt` — opens the specified file in Nano. Edit the required line, then use the on-screen shortcut instructions to save and exit.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/17-nano.png)

---

```bash
vi ~/lab/docs/a.txt
```

**Purpose:** Opens `a.txt` in the vi editor so that its contents can be edited.

**Command breakdown:**

- `vi` — opens the vi text editor.
- `~/lab/docs/a.txt` — the file to be opened.
- `vi ~/lab/docs/a.txt` — opens the specified file in vi.

**Basic vi editor commands:**

- `i` — enters Insert mode so you can type or edit text.
- `Esc` — exits Insert mode and returns to Normal mode.
- `:wq` — writes (saves) the changes and quits the editor. Press `Esc` first, type `:wq`, and press `Enter`.
- `:q!` — quits without saving changes. Press `Esc` first, type `:q!`, and press `Enter`.

System administrators use terminal editors to modify configuration files directly on Linux servers, including servers accessed remotely through SSH.


---

## 6. Read a long file page by page:

```bash
less /var/log/syslog
```

**Purpose:** Opens the system log file `/var/log/syslog` in the `less` pager, allowing you to read a long file one screen at a time without printing the entire file to the terminal.

**Command breakdown:**

- `less` — opens a file in a pager that allows page-by-page navigation and searching.
- `/var/log/syslog` — the path to the system log file.
- `less /var/log/syslog` — opens the system log for interactive reading.

**Useful keys inside less:**

- `Space` — moves forward one screen.
- `b` — moves backward one screen.
- `/` — starts a forward search. Type the search text and press `Enter`.
- `n` — moves to the next search match.
- `q` — quits `less` and returns to the terminal.

Administrators use `less` to inspect large system and application log files efficiently while troubleshooting errors and investigating system activity.

**Screenshot – Command Execution**

![Screenshot](![Screenshot](screenshots/18-less.png)
---
