# Task 2.6 – Sudo Access and SSH Key Login

**Level:** Intermediate

## Real-time scenario

A new DevOps engineer should log in with a key, not a password, and should be able to restart only the web server with sudo.

## What to do

### 1. On your laptop create a key pair

```bash
ssh-keygen -t ed25519
```

**Screenshot:** `screenshots/01-ssh-keygen.png`

### 2. On the server create the user and install the public key

```bash
sudo adduser devuser
```

- `sudo` → Administrative privileges.
- `adduser` → Creates the account and its home directory.
- `devuser` → Username.

`sudo adduser devuser` → Creates a new Linux user named `devuser`.

**Screenshot:** `screenshots/03-adduser-devuser.png`

```bash
sudo mkdir -p /home/devuser/.ssh
```

- `mkdir` → Creates a directory.
- `-p` → Creates missing parent directories and avoids an error if the directory already exists.
- `/home/devuser/.ssh` → Destination directory.

**Screenshot:** `screenshots/04-create-ssh-directory.png`

```bash
echo '<paste-public-key>' | sudo tee /home/devuser/.ssh/authorized_keys
```

- `echo` → Prints the public key.
- `|` → Passes the output to the next command.
- `sudo tee` → Writes the key into a root-owned file.
- `authorized_keys` → Lists public keys allowed to authenticate as `devuser`.

`echo '<paste-public-key>' | sudo tee /home/devuser/.ssh/authorized_keys` → Writes your Windows public key into `devuser`'s authorized keys file.

**Screenshot:** `screenshots/02-display-public-key.png`

**Screenshot:** `screenshots/05-install-public-key.png`

```bash
sudo chown -R devuser:devuser /home/devuser/.ssh
```

- `chown` → Changes ownership.
- `-R` → Applies recursively.
- `devuser:devuser` → Sets the user owner and group owner.
- `/home/devuser/.ssh` → Target directory.

`sudo chown -R devuser:devuser /home/devuser/.ssh` → Makes `devuser` the owner of the SSH directory and everything inside it.

**Screenshot:** `screenshots/06-ssh-ownership.png`

```bash
sudo chmod 700 /home/devuser/.ssh
```

- `chmod` → Changes permissions.
- `700` → Owner gets read, write, and execute permissions; group and others get none.

`sudo chmod 700 /home/devuser/.ssh` → Allows only `devuser` to access the `.ssh` directory.

**Screenshot:** `screenshots/07-ssh-directory-permissions.png`

```bash
sudo chmod 600 /home/devuser/.ssh/authorized_keys
```

- `chmod` → Changes permissions.
- `600` → Owner gets read/write; group and others get no permissions.

**Screenshot:** `screenshots/08-authorized-keys-permissions.png`

### 3. Allow one sudo command only

Open the safe editor and add one line:

```bash
sudo visudo -f /etc/sudoers.d/devuser
```

- `visudo` → Validates sudo configuration syntax before saving.
- `-f` → Specifies the file to edit.
- `/etc/sudoers.d/devuser` → Dedicated configuration file.

`sudo visudo -f /etc/sudoers.d/devuser` → Safely creates or edits a separate sudo configuration file for `devuser`.

**Screenshot:** `screenshots/10-devuser-sudoers-rule.png`

Add this line:

```text
devuser ALL=(root) NOPASSWD: /bin/systemctl restart nginx
```

- `devuser` → Applies to this user.
- `ALL` → Applies on all hosts.
- `(root)` → Command runs as root.
- `NOPASSWD` → No password prompt required.
- `/bin/systemctl restart nginx` → Only this specific command is permitted.

**Screenshot:** `screenshots/11-validate-sudoers.png`

### 4. Test as devuser

`sudo systemctl restart nginx` works, while `sudo cat /etc/shadow` is denied.

**Screenshot:** `screenshots/12-devuser-restart-nginx.png`

**Screenshot:** `screenshots/13-denied-unauthorized-sudo-command.png`

**Screenshot:** `screenshots/14-ssh-key-login-success.png`

### 5. Harden SSH

In `/etc/ssh/sshd_config`, set:

```text
PasswordAuthentication no
PermitRootLogin no
```

Check and reload (keep a second terminal open):

```bash
sudo sshd -t
sudo systemctl reload ssh
```

**Screenshot:** `screenshots/15-ssh-hardening.png`

## Expected result

`devuser` logs in only with the key, can restart nginx only, and password and root SSH are disabled.

## Interview follow-up

- Why is the private key chmod 400/600?
- What does `Permission denied (publickey)` mean?
- Why use `visudo`?
