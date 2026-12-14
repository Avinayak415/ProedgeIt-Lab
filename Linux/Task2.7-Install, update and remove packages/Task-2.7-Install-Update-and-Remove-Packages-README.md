# Task 2.7 – Install, Update and Remove Packages

**Level:** Basic

## Real-time scenario

The team needs Nginx, curl and htop installed, the server updated, and one old package removed.

## What to do

### 1. Update the package list and upgrade the server

```bash
sudo apt update
sudo apt upgrade -y
```

**Command breakdown**

- `sudo` → Execute with administrator privileges.
- `apt` → Ubuntu/Debian package management tool.
- `update` → Refresh available package information.

`sudo apt update` → Refreshes the local package index using the repositories configured on your Ubuntu server. This command does not upgrade installed software; it only refreshes the package index.

- `upgrade` → Upgrade installed packages to available newer versions.
- `-y` → Automatically answer yes to confirmation prompts.

### 2. Search, look at details and install

```bash
apt search htop
```

- `apt` → Ubuntu package manager.
- `search` → Searches package names and descriptions.
- `htop` → Interactive process-monitoring utility.

`apt search htop` → Searches the configured package repositories for packages matching `htop`.

**Screenshot:** `screenshots/03-apt-search-htop.png`

```bash
apt show htop
```

- `apt` → Ubuntu package manager.
- `htop` → Interactive process-monitoring utility.

`apt show htop` → Displays detailed information about the `htop` package.

**Screenshot:** `screenshots/04-apt-show-htop.png`

```bash
sudo apt install -y htop curl nginx
```

- `sudo` → Execute with administrator privileges.
- `apt install` → Install packages.
- `-y` → Automatically confirm installation.
- `htop curl nginx` → Packages to install.

**Screenshot:** `screenshots/05-install-htop-curl-nginx.png`

### 3. See what is installed and what a file belongs to

```bash
apt list --installed | grep nginx
```

- `apt list --installed` → Lists packages currently installed.
- `|` → Sends the first command's output to the next command.
- `grep nginx` → Filters the output to lines containing `nginx`.

**Screenshot:** `screenshots/06-verify-nginx-installed.png`

```bash
dpkg -L nginx | head
```

- `dpkg` → Debian package management tool.
- `-L` → List files belonging to a package.
- `nginx` → Package name.
- `|` → Passes output to another command.
- `head` → Displays the first 10 lines.

`dpkg -L nginx | head` → Displays the first 10 entries from the list of files installed by the Nginx package on your Ubuntu server.

**Screenshot:** `screenshots/07-dpkg-nginx-files.png`

```bash
which nginx
```

- `which` → Finds an executable's path.
- `nginx` → Executable we want to locate.

`which nginx` → Finds the location of the `nginx` executable by searching directories listed in your current shell's `PATH` environment variable.

**Screenshot:** `screenshots/08-which-nginx.png`

### 4. Remove a package and clean unused ones

```bash
sudo apt remove -y htop
```

- `sudo` → Executes with administrator privileges.
- `apt` → Ubuntu's package manager.
- `remove` → Uninstalls the specified package.
- `-y` → Automatically confirms the removal.
- `htop` → The package being removed.

`sudo apt remove -y htop` → Uninstalls the `htop` application from Ubuntu while generally retaining its package configuration files.

**Screenshot:** `screenshots/09-remove-htop.png`

```bash
sudo apt purge -y nginx
```

- `sudo` → Executes with administrator privileges.
- `apt` → Ubuntu's package manager.
- `purge` → Removes the package and its managed configuration files.
- `-y` → Automatically confirms the removal.
- `nginx` → The package to purge.

`sudo apt purge -y nginx` → Uninstalls the Nginx package and removes its package-managed configuration files.

**Screenshot:** `screenshots/10-purge-nginx.png`

```bash
sudo apt autoremove -y
```

- `sudo` → Executes with administrator privileges.
- `apt` → Ubuntu's package manager.
- `autoremove` → Identifies and removes unused automatically installed dependencies.
- `-y` → Automatically confirms the removal.

`sudo apt autoremove -y` → Removes packages that were automatically installed to support other packages but are no longer needed.

**Screenshot:** `screenshots/11-apt-autoremove.png`

### 5. On Amazon Linux / RHEL / CentOS, the same work is done with dnf

```bash
sudo dnf update -y
sudo dnf install -y nginx
sudo dnf remove -y nginx
rpm -qa | grep nginx
```

### 6. Write two lines: what is a repository, and what is the difference between remove and purge?

1. **What is a repository?** A repository is a software storage location containing packages and metadata that a package manager uses to install and update software.

2. **Difference between remove and purge:** `apt remove` uninstalls the package but generally retains its configuration files; `apt purge` also removes package-managed configuration files.

## Expected result

You install, upgrade and remove packages with apt and dnf.

## Interview follow-up

- What is a package repository?
- apt vs apt-get?
- What is a dependency?
- How do you install a specific version?
