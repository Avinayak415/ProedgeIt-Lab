# Task 4.7 --- Let containers talk to each other

**Level:** Intermediate

**In simple words:** Containers on the same Docker network can call each
other by name, like friends in the same room.

**Real-time scenario:** Your app container must reach the database
container, but the database must not be open to the internet.

## What to do

**1. Create a network:**

``` bash
docker network create appnet
```

**2. Start the database and the app on that network. Only the app gets a
published port:**

``` bash
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=lab123 postgres:16
docker run -d --name api --network appnet -p 5000:5000 myapp:1.0
```

**3. Prove the app can reach the database by name:**

``` bash
docker exec api getent hosts db
```

**4. Notice that the database has no `-p`, so nobody from outside can
reach it.**

**5. Look at your networks:**

``` bash
docker network ls
```

Then delete the test containers and the network:

``` bash
docker rm -f api db
docker network rm appnet
```

**Expected result:** The `api` container finds the `db` container by the
name `db`.

**Interview follow-up:** Which network type does Docker use by default
(bridge)? Why publish a port only for the front-end?

------------------------------------------------------------------------

## 1. Create a network

``` bash
docker network create appnet
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `network` --- Manages Docker networks.
-   `create` --- Creates a new Docker network.
-   `appnet` --- The name assigned to the network.

**Complete command meaning:**

`docker network create appnet` --- Creates a Docker network called
`appnet`.

**Screenshot --- Create Docker network**

![Screenshot](screenshots/01-create-docker-network.png)

## 2. Start the database and the app on that network. Only the app gets a published port

``` bash
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=lab123 postgres:16
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Detached mode; runs the Docker container in the background.
-   `--name` --- Assigns a name to the newly created Docker container.
-   `db` --- The name assigned to the newly created container.
-   `--network` --- Connects the container to the specified Docker
    network.
-   `appnet` --- The name of the network.
-   `-e` --- Sets an environment variable.
-   `POSTGRES_PASSWORD=lab123` --- Sets the PostgreSQL password.
-   `postgres:16` --- The image used to create the container.

**Complete command meaning:**

`docker run -d --name db --network appnet -e POSTGRES_PASSWORD=lab123 postgres:16`
--- Starts a PostgreSQL 16 container named `db`, connects it to
`appnet`, and sets its database password.

**Screenshot --- Start PostgreSQL container**

![Screenshot](screenshots/02-start-database-container.png)

``` bash
docker run -d --name api --network appnet -p 5000:5000 myapp:1.0
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the new container.
-   `-d` --- Detached mode; runs the container in the background.
-   `--name` --- Assigns a name to the newly created container.
-   `api` --- The name assigned to the newly created container.
-   `--network` --- Connects the container to the specified Docker
    network.
-   `appnet` --- The name of the network to which the container will
    connect.
-   `-p 5000:5000` --- Maps host port 5000 to container port 5000.
-   `myapp:1.0` --- The application image used to create the container.

**Complete command meaning:**

`docker run -d --name api --network appnet -p 5000:5000 myapp:1.0` ---
Starts the application container named `api`, connects it to `appnet`,
and publishes its application port 5000 to the host.

**Screenshot --- Start application container**

![Screenshot](screenshots/03-start-application-container.png)

## 3. Prove the app can reach the database by name

``` bash
docker exec api getent hosts db
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `exec` --- Executes a command inside the container.
-   `api` --- The name of the container inside which the command will
    execute.
-   `getent` --- The command that will be executed inside the container.
-   `hosts` --- Looks up host name information.
-   `db` --- The database container name to be resolved.

**Complete command meaning:**

`docker exec api getent hosts db` --- Runs a host name lookup from
inside the `api` container to check whether Docker's internal DNS can
resolve `db` to its IP address.

**Screenshot --- Verify container name resolution**

![Screenshot](screenshots/04-verify-container-name-resolution.png)

## 4. Notice that the database has no `-p`, so nobody from outside can reach it

Notice the difference:

-   `api` was started with `-p 5000:5000`.
-   `db` was started without `-p`.

Therefore, the database port is not published to the host.

## 5. Look at your networks and delete the test containers and the network

``` bash
docker network ls
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `network` --- Manages Docker networks.
-   `ls` --- Lists the available networks.

**Complete command meaning:**

`docker network ls` --- Lists all the available Docker networks.

**Screenshot --- List Docker networks**

![Screenshot](screenshots/05-list-docker-networks.png)

``` bash
docker rm -f api db
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `rm` --- Removes containers.
-   `-f` --- Forcefully removes containers.
-   `api db` --- The names of the two containers.

**Complete command meaning:**

`docker rm -f api db` --- Forcefully removes the containers named `api`
and `db`.

**Screenshot --- Remove test containers**

![Screenshot](screenshots/06-remove-test-containers.png)

``` bash
docker network rm appnet
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `network` --- Manages Docker networks.
-   `rm` --- Removes a network.
-   `appnet` --- The name of the network to remove.

**Complete command meaning:**

`docker network rm appnet` --- Deletes the custom Docker network
`appnet` after its connected containers have been removed.

**Screenshot --- Remove Docker network**

![Screenshot](screenshots/07-remove-docker-network.png)
