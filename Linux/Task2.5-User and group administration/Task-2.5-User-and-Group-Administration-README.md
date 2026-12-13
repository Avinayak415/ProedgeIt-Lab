# Task 2.5 -- User and group administration

-   Level: Basic
-   Real-time scenario: A new employee joins, another one leaves, and a
    third one forgets the password. The admin handles all three.

------------------------------------------------------------------------

## 1. Create a user with a home folder, a shell and a group:

``` bash
sudo adduser rahul
```

**Command breakdown:**

-   `sudo` --- executes the command with administrator privileges.
-   `adduser` --- utility used to create a new Linux user.
-   `rahul` --- username of the new employee.
-   `sudo adduser rahul` --- creates a new user account named `rahul` on
    a Linux server.

**Screenshot -- Command Execution**

![Screenshot](screenshots/01-adduser-rahul.png)

``` bash
id rahul
```

**Command breakdown:**

-   `id` --- displays user and group identity information.
-   `rahul` --- specifies the username to inspect.
-   `id rahul` --- displays the UID, primary GID, and supplementary
    group memberships of the specified Linux user.

Retrieves Rahul's identity and group membership information from the
Linux account databases.

**Screenshot -- Command Execution**

![Screenshot](screenshots/02-id-rahul.png)

``` bash
grep rahul /etc/passwd
```

**Command breakdown:**

-   `grep` --- searches for matching text.
-   `rahul` --- username being searched.
-   `/etc/passwd` --- system file containing basic user account
    information.

------------------------------------------------------------------------

## 2. Add the user to an extra group and check:

``` bash
sudo usermod -aG developers rahul
```

**Command breakdown:**

-   `sudo` --- runs with administrator privileges.
-   `usermod` --- modifies an existing user account.
-   `-a` --- appends the new group without removing existing
    supplementary groups.
-   `-G` --- specifies supplementary group membership.
-   `developers` --- group to which Rahul will be added.
-   `rahul` --- user account being modified.
-   `sudo usermod -aG developers rahul` --- adds Rahul to the existing
    `developers` supplementary group without removing his current group
    memberships.

Modifies Rahul's account so he becomes a member of the `developers`
group.

**Screenshot -- Command Execution**

![Screenshot](screenshots/04-usermod-developers.png)

``` bash
groups rahul
```

**Command breakdown:**

-   `groups` --- displays group memberships.
-   `rahul` --- user whose group memberships we want to check.
-   `groups rahul` --- displays all groups Rahul belongs to.

**Screenshot -- Command Execution**

![Screenshot](screenshots/05-groups-rahul.png)

------------------------------------------------------------------------

## 3. Set a password and force a change at first login:

``` bash
sudo passwd rahul
```

**Command breakdown:**

-   `sudo` --- executes with administrator privileges.
-   `passwd` --- Linux password-management utility.
-   `rahul` --- target user account.
-   `sudo passwd rahul` --- runs the password-management utility with
    administrator privileges to set a new password for Rahul.

**Screenshot -- Command Execution**

![Screenshot](screenshots/06-passwd-rahul.png)

``` bash
sudo chage -d 0 rahul
```

**Command breakdown:**

-   `sudo` --- runs with administrator privileges.
-   `chage` --- changes password aging settings for a user.
-   `-d` --- sets the date of the last password change.
-   `0` --- sets the last password change date to day zero, triggering a
    password change at the next login.
-   `rahul` --- target user account.

**Screenshot -- Command Execution**

![Screenshot](screenshots/07-chage-force-password.png)

``` bash
sudo chage -l rahul
```

**Command breakdown:**

-   `sudo` --- executes with administrator privileges.
-   `chage` --- manages password aging information.
-   `-l` --- lists the user's password aging details.
-   `rahul` --- user account to inspect.
-   `sudo chage -l rahul` --- the `chage` utility lists the password
    policy details configured for Rahul's account.

**Screenshot -- Command Execution**

![Screenshot](screenshots/08-chage-list-rahul.png)

------------------------------------------------------------------------

## 4. The employee leaves: lock the account first, then delete it after the backup:

``` bash
sudo usermod -L rahul
```

**Command breakdown:**

-   `sudo` --- executes with administrator privileges.
-   `usermod` --- modifies a user account.
-   `-L` --- locks the user's password.
-   `rahul` --- target account.
-   `sudo usermod -L rahul` --- locks Rahul's Linux account by disabling
    password-based authentication.

**Screenshot -- Command Execution**

![Screenshot](screenshots/09-usermod-lock-rahul.png)

``` bash
sudo passwd -S rahul
```

**Command breakdown:**

-   `sudo` --- runs with administrator privileges.
-   `passwd` --- password-management utility.
-   `-S` --- displays the account password status.
-   `rahul` --- target user account.

**Screenshot -- Command Execution**

![Screenshot](screenshots/10-passwd-status-rahul.png)

**Screenshot -- Backup**

![Screenshot](screenshots/11-rahul-home-backup.png)

``` bash
sudo userdel -r rahul
```

**Command breakdown:**

-   `sudo` --- runs with administrator privileges.
-   `userdel` --- deletes a user account.
-   `-r` --- removes the user's home directory and mail spool.
-   `sudo userdel -r rahul` --- removes Rahul's account and home
    directory after backup.

**Screenshot -- Command Execution**

![Screenshot](screenshots/12-userdel-rahul.png)

------------------------------------------------------------------------

## 5. Reset a forgotten password for another user:

``` bash
sudo passwd alice
```

**Screenshot -- Command Execution**

![Screenshot](screenshots/14-passwd-reset-alice.png)

------------------------------------------------------------------------

## 6. Look at these files and explain what each stores:

-   `/etc/passwd` --- stores user account details such as username, UID,
    home directory, and shell.

**Screenshot -- Command Execution**

![Screenshot](screenshots/15-etc-passwd.png)

-   `/etc/shadow` --- stores password hashes and password aging
    information. Restricted access.

**Screenshot -- Command Execution**

![Screenshot](screenshots/16-etc-shadow.png)

-   `/etc/group` --- stores group names, GIDs, and group membership
    information.

**Screenshot -- Command Execution**

![Screenshot](screenshots/17-etc-group.png)

------------------------------------------------------------------------

## 7. See who logged in recently and who failed:

``` bash
last
```

`last` --- reads login records from `/var/log/wtmp`.

Displays recent user login sessions, including login time and source.

``` bash
lastb
```

`lastb` --- needs `sudo`.

**Screenshot -- Command Execution**

![Screenshot](screenshots/18-last-login-history.png)

``` bash
sudo tail /var/log/auth.log
```

View recent authentication and security-related events.

**Screenshot -- Command Execution**

![Screenshot](screenshots/20-auth-log.png)
