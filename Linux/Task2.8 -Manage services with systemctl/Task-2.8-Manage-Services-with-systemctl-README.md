# Task 2.8 – Manage Services with systemctl

- **Level:** Intermediate
- **Real-time scenario:** The website is down after someone edited the web server's configuration. Restore it.

---

## 1. Install and start nginx and make it start at boot

### Install nginx

```bash
sudo apt install -y nginx
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `apt` — Ubuntu's package manager.
- `install` — installs a package.
- `-y` — automatically confirms the installation.
- `nginx` — the web server package.
- `sudo apt install -y nginx` — installs the Nginx web server package on Ubuntu.

**Screenshot – Command Execution**

![Screenshot](screenshots/01-install-nginx.png)

### Enable and start nginx

```bash
sudo systemctl enable --now nginx
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `systemctl` — manages system services.
- `enable` — configures automatic startup at boot.
- `--now` — also starts the service immediately.
- `nginx` — the service being managed.
- `sudo systemctl enable --now nginx` — configures Nginx to start automatically when the system boots and starts it immediately.

**Screenshot – Command Execution**

![Screenshot](screenshots/02-enable-start-nginx.png)

### Check the nginx service status

```bash
systemctl status nginx
```

**Command breakdown:**

- `systemctl` — manages system services.
- `status` — displays the service state, process information, and recent logs.
- `nginx` — the service to inspect.
- `systemctl status nginx` — displays the current status and recent information about the Nginx service.

**Screenshot – Command Execution**

![Screenshot](screenshots/03-nginx-service-status.png)

### Check whether nginx is enabled

```bash
systemctl is-enabled nginx
```

**Command breakdown:**

- `systemctl` — manages system services.
- `is-enabled` — checks the service's boot-start configuration.
- `nginx` — the service being checked.
- `systemctl is-enabled nginx` — checks whether Nginx is configured to start automatically during system boot.

**Screenshot – Command Execution**

![Screenshot](screenshots/04-nginx-is-enabled.png)

---

## 2. Learn the daily commands: start, stop, restart, reload, enable, and disable

### Stop nginx

```bash
sudo systemctl stop nginx
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `systemctl` — manages system services.
- `stop` — stops the service.
- `nginx` — the service to stop.
- `sudo systemctl stop nginx` — stops the currently running Nginx service.

**Screenshot – Command Execution**

![Screenshot](screenshots/05-stop-nginx.png)

### Start nginx

```bash
sudo systemctl start nginx
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `systemctl` — manages system services.
- `start` — starts the service.
- `nginx` — the target service.
- `sudo systemctl start nginx` — starts the Nginx service if it is currently stopped.

**Screenshot – Command Execution**

![Screenshot](screenshots/06-start-nginx.png)

### Reload nginx

```bash
sudo systemctl reload nginx
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `systemctl` — manages system services.
- `reload` — asks the service to reload its configuration.
- `nginx` — the service being reloaded.
- `sudo systemctl reload nginx` — applies updated Nginx configuration without fully stopping and restarting the service.

**Screenshot – Command Execution**

![Screenshot](screenshots/07-reload-nginx.png)

---

## 3. Break the configuration on purpose

Add an incorrect word to `/etc/nginx/sites-available/default` and restart the service. The service will fail.

**Screenshot – Command Execution**

![Screenshot](screenshots/08-invalid-nginx-config.png)

![Screenshot](screenshots/10-nginx-restart-failure.png)

---

## 4. Find the reason with the standard four commands

### Check the nginx service status

```bash
sudo systemctl status nginx
```

**Screenshot – Command Execution**

![Screenshot](screenshots/11-nginx-failed-status.png)

### Check the nginx service logs

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `journalctl` — reads systemd journal logs.
- `-u nginx` — filters logs for the Nginx service unit.
- `-n 50` — shows the latest 50 entries.
- `--no-pager` — prints output directly in the terminal.
- `sudo journalctl -u nginx -n 50 --no-pager` — displays the 50 most recent log entries for the Nginx service without opening an interactive pager.

**Screenshot – Command Execution**

![Screenshot](screenshots/12-nginx-journal-logs.png)

### Test the nginx configuration

```bash
sudo nginx -t
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `nginx` — the Nginx executable.
- `-t` — tests the configuration syntax.
- `sudo nginx -t` — checks Nginx configuration files for syntax errors and invalid directives without starting or restarting the service.

**Screenshot – Command Execution**

![Screenshot](screenshots/13-nginx-config-test-failed.png)

### Check port 80

```bash
sudo ss -tulnp | grep :80
```

**Command breakdown:**

- `sudo` — executes the command with administrator privileges.
- `ss` — displays socket and network connection information.
- `-t` — displays TCP sockets.
- `-u` — displays UDP sockets.
- `-l` — displays listening sockets.
- `-n` — displays numeric addresses and port numbers.
- `-p` — shows process information.
- `|` — passes the output to the next command.
- `grep :80` — filters lines containing `:80`.
- `sudo ss -tulnp | grep :80` — checks whether any process is listening on port 80, the standard HTTP port.

**Screenshot – Command Execution**

![Screenshot](screenshots/14-check-port-80.png)

---

## 5. Fix the file, test the configuration, restart, and check

Fix the configuration file, test it with `nginx -t`, restart the service, and check:

```bash
sudo nginx -t
```

**Screenshot – Command Execution**

![Screenshot](screenshots/15-fix-nginx-config.png)

![Screenshot](screenshots/16-nginx-config-test-success.png)

```bash
curl -I http://localhost
```

**Screenshot – Command Execution**

![Screenshot](screenshots/18-curl-localhost-success.png)

---

## 6. List all running services and failed services

### List running services

```bash
systemctl list-units --type=service --state=running
```

**Command breakdown:**

- `systemctl` — manages system services.
- `list-units` — lists units currently loaded by systemd.
- `--type=service` — filters for service units.
- `--state=running` — shows only running services.
- `systemctl list-units --type=service --state=running` — lists all currently active (running) systemd services.

**Screenshot – Command Execution**

![Screenshot](screenshots/19-running-services.png)

### List failed services

```bash
systemctl --failed
```

**Command breakdown:**

- `systemctl` — manages system services.
- `--failed` — filters and lists failed units.

**Screenshot – Command Execution**

![Screenshot](screenshots/20-failed-services.png)

---

## Expected result

Nginx works again, and you know the order: status, journal logs, configuration test, and port check.

---

## Interview follow-up

- Restart vs. reload?
- What does enable do?
- Where do you look first if a service will not start?
