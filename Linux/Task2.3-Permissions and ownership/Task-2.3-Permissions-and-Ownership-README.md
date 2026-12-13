# Task 2.3 -- Permissions and ownership

-   Level: Basic
-   Real-time scenario: A shared folder must be editable by the
    developers group, but other users should only read it.

------------------------------------------------------------------------

## 1. Look at permissions first and read the letters:

``` bash
ls -l ~/lab/docs
```

**Purpose:** Lists the files and directories in `~/lab/docs` and
displays detailed information.

**Command breakdown:**

-   `ls` --- lists all the files and directories.
-   `-l` --- displays detailed information, including permissions,
    ownership, group, size, and modification time.
-   `~/lab/docs` --- the directory we want to inspect.

**Understanding the permission letters:**

-   Owner, Group, Other
-   `r` = Read
-   `w` = Write
-   `x` = Execute
-   `-` = Permission not granted.
-   `-` at the beginning means the file is regular.
-   `rw-` = Owner has read and write access.
-   `r--` = Group has read access.
-   `r--` = Other has read access.

**Screenshot -- Command Execution**

![Screenshot](screenshots/01-ls-permissions.png)

------------------------------------------------------------------------

## 2. Create a group and three users:

``` bash
sudo groupadd developers
getent group developers
sudo useradd -m -G developers alice
sudo useradd -m -G developers bob
sudo useradd -m carol
```

**Command breakdown:**

-   `sudo` --- executes the command with admin privileges.
-   `groupadd` --- creates a new Linux group.
-   `developers` --- the group name.
-   `getent` --- retrieves entries from the Linux database.
-   `group` --- specifies that the `getent` command will search the
    group database.
-   `useradd` --- creates a Linux user.
-   `-m` --- creates a home directory, for example, `/home/alice`.
-   `-G developers` --- adds Alice and Bob to the supplementary group
    `developers`.

**Screenshot -- Command Execution**

![Screenshot](screenshots/02-create-group-users.png)

------------------------------------------------------------------------

## 3. Give ownership to Alice and the developers group and set the permissions:

``` bash
sudo mkdir /srv/project
sudo chown alice:developers /srv/project
sudo chmod 775 /srv/project
ls -ld /srv/project
```

**Command breakdown:**

-   `sudo mkdir /srv/project` --- creates a directory.
-   `chown` --- stands for change ownership.
-   `alice` --- the owner.
-   `:` --- separates the owner and group.
-   `developers` --- the group name.
-   `/srv/project` --- the target directory.
-   `sudo chmod 775 /srv/project` --- changes the file or directory
    permissions.

**Screenshot -- Command Execution**

![Screenshot](screenshots/03-ownership-permissions.png)

------------------------------------------------------------------------

## 4. Test as each user and note which one fails:

``` bash
sudo -u bob touch /srv/project/bob.txt
sudo -u carol touch /srv/project/carol.txt
```

**Command breakdown:**

-   `sudo -u bob` --- executes the command as Bob, not as the current
    user.
-   `touch` --- creates an empty file.
-   `/srv/project/bob.txt` --- the destination where the `bob.txt` file
    will be created.

**Screenshot -- Command Execution**

![Screenshot](screenshots/04-user-permission-test.png)

------------------------------------------------------------------------

## 5. Practise numbers: 7 = read+write+execute, 6 = read+write, 5 = read+execute, 4 = read only. Set a private file with chmod 600 and a normal file with chmod 644.

### Private file -- chmod 600

``` bash
sudo -u alice touch /srv/project/private.txt
sudo chmod 600 /srv/project/private.txt
ls -l /srv/project/private.txt
```

**Command explanation:**

-   `sudo -u alice touch /srv/project/private.txt` --- creates a
    `private.txt` file with Alice as the user, not the current login
    user.
-   `sudo chmod 600 /srv/project/private.txt`

**600 means:**

-   Owner → Alice

-   Number → 6

-   Permission → `rw-`

-   Group → developers

-   Number → 0

-   Permission → No access (`---`)

-   Other → Carol

-   Number → 0

-   Permission → No access (`---`)

**Screenshot -- Command Execution**

![Screenshot](screenshots/05-chmod-600-private-file.png)

### Normal file -- chmod 644

``` bash
sudo -u alice touch /srv/project/normal.txt
sudo chmod 644 /srv/project/normal.txt
ls -l /srv/project/normal.txt
```

**644 means:**

-   Owner → Alice

-   Number → 6

-   Permission → Read + Write (`rw-`)

-   Group → developers

-   Number → 4

-   Permission → Read only (`r--`)

-   Other → Carol

-   Number → 4

-   Permission → Read only (`r--`)

**Screenshot -- Command Execution**

![Screenshot](screenshots/06-chmod-644-normal-file.png)

------------------------------------------------------------------------

## 6. Use chmod with letters too: chmod u+x file, chmod g-w file, chmod o-r file.

``` bash
sudo chmod u+x /srv/project/normal.txt
ls -l /srv/project/normal.txt

sudo chmod g-w /srv/project/normal.txt
ls -l /srv/project/normal.txt

sudo chmod o-r /srv/project/normal.txt
ls -l /srv/project/normal.txt
```

**Screenshot -- Command Execution**

![Screenshot](screenshots/07-chmod-symbolic-permissions.png)
