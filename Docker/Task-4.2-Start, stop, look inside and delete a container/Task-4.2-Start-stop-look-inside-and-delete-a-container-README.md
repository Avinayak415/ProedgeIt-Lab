# Task 4.2 -- Start, stop, look inside and delete a container

-   **Level:** Basic
-   **In simple words:** A container has a life: start, stop, delete.
    You can also read what it prints and go inside it.
-   **Real-time scenario:** The web container is running. Your manager
    asks you to check it, stop it and clean up.

## What to do

**1. Read what the container prints (its logs):**

``` bash
docker logs web
docker logs -f web
```

**2. (Press Ctrl+C to stop reading.) Go inside the container and look
around:**

``` bash
docker exec -it web sh
ls /usr/share/nginx/html
exit
```

**3. Stop it, start it again, then see all containers including stopped
ones:**

``` bash
docker stop web
docker ps
docker ps -a
docker start web
```

**4. Delete it when you are done:**

``` bash
docker rm -f web
```

**5. Important:** When a container is deleted, the data inside it is
deleted too. You will fix that in Task 4.6.

**Expected result:** You can read logs, go inside, stop, start and
delete a container.

**Interview follow-up:** What is the difference between `docker ps` and
`docker ps -a`? What happens to data when a container is deleted?

------------------------------------------------------------------------

## 1. Read what the container prints (its logs)

``` bash
docker logs web
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `logs` --- this will read container logs.
-   `web` --- this is the name of the container.
-   `docker logs web` --- this command will display the logs generated
    by the container `web` (Nginx).

**Screenshot -- Container Logs**

![Screenshot](screenshots/01-container-logs.png)

``` bash
docker logs -f web
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `logs` --- it will read the container logs.
-   `-f` --- follows the logs continuously.
-   `web` --- this is the name of the container.
-   `docker logs -f web` --- this command will continuously display new
    log entries from the container `web`.

Press `Ctrl+C` to stop following the logs. This does not stop the
container.

**Screenshot -- Live Container Logs**

![Screenshot](screenshots/02-live-container-logs.png)

## 2. Go inside the container and look around

``` bash
docker exec -it web sh
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `exec` --- this means executing commands inside a running container.
-   `-i` --- it means keep the input open.
-   `-t` --- allocates a terminal.
-   `web` --- this is the name of the container.
-   `sh` --- opens the shell.
-   `docker exec -it web sh` --- this command will open an interactive
    shell inside the running container `web`.

**Screenshot -- Enter Container**

![Screenshot](screenshots/03-enter-container.png)

``` bash
ls /usr/share/nginx/html
```

**Command breakdown:**

-   `ls` --- lists files and directories.
-   `/usr/share/nginx/html` --- this is the default Nginx web root
    directory inside the container.
-   `ls /usr/share/nginx/html` --- this command will list the files and
    directories available inside the Nginx web root directory.

**Screenshot -- List Container Files**

![Screenshot](screenshots/04-list-container-files.png)

``` bash
exit
```

**Command breakdown:**

-   `exit` --- closes the current shell session.
-   `exit` --- this command will exit the container shell and return to
    the host terminal. It does not stop the container.

**Screenshot -- Exit Container**

![Screenshot](screenshots/05-exit-container.png)

## 3. Stop it, start it again, then see all containers including stopped ones

``` bash
docker stop web
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `stop` --- it will stop the running container.
-   `web` --- this is the container name.
-   `docker stop web` --- this command will stop the currently running
    Docker container `web`.

``` bash
docker ps
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `ps` --- it will list all currently running containers in Docker.
-   `docker ps` --- this command will display the containers that are
    currently running.

``` bash
docker ps -a
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `ps` --- it will list containers.
-   `-a` --- this will list all containers, including stopped ones.
-   `docker ps -a` --- this command will list all containers, whether
    running or stopped.

**Screenshot -- List All Containers**

![Screenshot](screenshots/06-list-all-containers.png)

``` bash
docker start web
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `start` --- it will start a stopped container.
-   `web` --- this is the name of the container.
-   `docker start web` --- this command will start the previously
    stopped container `web`.

**Screenshot -- Start Container**

![Screenshot](screenshots/07-start-container.png)

## 4. Delete it when you are done

``` bash
docker rm -f web
```

**Command breakdown:**

-   `docker` --- this will call the Docker command-line tool.
-   `rm` --- it will remove the container.
-   `-f` --- this option forcefully removes the container. If the
    container is running, Docker will stop it first and then remove it.
-   `web` --- this is the container name.
-   `docker rm -f web` --- this command will forcefully stop and remove
    the container `web`.

**Important:** When a container is removed, its writable layer and the
data stored only inside that layer are deleted. Data stored in
persistent volumes is not automatically deleted when the container is
removed.

**Screenshot -- Remove Container**

![Screenshot](screenshots/08-remove-container.png)
