# Task 4.6 --- Keep your data with a volume

**Level:** Intermediate

**In simple words:** Data inside a container is lost when the container
is deleted. A volume is a safe storage place outside the container.

**Real-time scenario:** A developer deleted the database container and
all the records disappeared. Fix it.

## What to do

**1. First see the problem. Start a database, add data, and delete the
container:**

``` bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 postgres:16
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
docker rm -f db
```

**2. Now do it again using a volume called `pgdata`:**

``` bash
docker volume create pgdata
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
docker rm -f db
```

**3. Start a new container with the same volume and see that the data is
still there:**

``` bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
docker exec -it db psql -U postgres -c "select * from t;"
```

**4. List volumes:**

``` bash
docker volume ls
```

**Expected result:** The table and row are still there after the
container is deleted and recreated.

**Interview follow-up:** What is a volume? What is the difference
between a volume and a bind mount (a host folder)?

------------------------------------------------------------------------

## 1. First see the problem. Start a database, add data, and delete the container

``` bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 postgres:16
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the Docker container.
-   `-d` --- Detached mode; runs the container in the background.
-   `--name` --- Assigns a name to the container.
-   `db` --- The name assigned to the container.
-   `-e` --- Sets an environment variable inside the container.
-   `POSTGRES_PASSWORD=lab123` --- Sets the PostgreSQL password for the
    `postgres` user.
-   `postgres:16` --- Uses the PostgreSQL image with version tag `16`.

**Complete command meaning:**

`docker run -d --name db -e POSTGRES_PASSWORD=lab123 postgres:16` ---
Creates and starts the PostgreSQL 16 container named `db` in the
background and sets the password for the PostgreSQL user.

**Screenshot --- Start PostgreSQL container**

![Screenshot](screenshots/01-start-postgres-container.png)

``` bash
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `exec` --- Executes a command inside the container.
-   `-it` --- Stands for interactive terminal.
-   `db` --- The name of the targeted container.
-   `psql` --- PostgreSQL command-line client.
-   `-U postgres` --- Connects as the PostgreSQL user.
-   `-c` --- Executes the SQL statement provided.

**Complete command meaning:**

`docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"`
--- Connects to PostgreSQL inside the `db` container, creates table `t`
with an integer column `id`, and inserts one record with value `1`.

**Screenshot --- Create table and insert record**

![Screenshot](screenshots/02-create-table-and-insert-record.png)

``` bash
docker rm -f db
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `rm` --- Stands for removal. It removes the container.
-   `-f` --- Forces removal, including stopping a running container.
-   `db` --- The container name.

**Complete command meaning:**

`docker rm -f db` --- Forcefully stops and deletes the PostgreSQL
container named `db`.

**Screenshot --- Delete database container**

![Screenshot](screenshots/03-delete-database-container.png)

## 2. Now do it again using a volume called `pgdata`

``` bash
docker volume create pgdata
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `volume` --- Manages Docker volumes.
-   `create` --- Creates a new volume.
-   `pgdata` --- The name of the new volume.

**Complete command meaning:**

`docker volume create pgdata` --- Creates a Docker-managed volume named
`pgdata` to store database data independently of the container.

**Screenshot --- Create Docker volume**

![Screenshot](screenshots/04-create-docker-volume.png)

``` bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Detached mode; runs the container in the background.
-   `--name` --- Assigns a name to the container.
-   `db` --- The assigned name of the newly created container.
-   `-e POSTGRES_PASSWORD=lab123` --- Sets the PostgreSQL password.
-   `-v pgdata:/var/lib/postgresql/data` --- Attaches the `pgdata`
    volume to the PostgreSQL data directory.
-   `postgres:16` --- Uses PostgreSQL image version `16`.

**Screenshot --- Start PostgreSQL with volume**

![Screenshot](screenshots/05-start-postgres-with-volume.png)

``` bash
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
```

**Screenshot --- Create table with volume**

![Screenshot](screenshots/06-create-table-with-volume.png)

``` bash
docker rm -f db
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `rm` --- Stands for removal. It removes the container.
-   `-f` --- Forces removal, including stopping a running container.
-   `db` --- The container name.

**Complete command meaning:**

`docker rm -f db` --- Forcefully stops and deletes the PostgreSQL
container named `db`. The `pgdata` volume remains separate from the
container.

**Screenshot --- Delete container; volume preserved**

![Screenshot](screenshots/07-delete-container-volume-preserved.png)

## 3. Start a new container with the same volume and see that the data is still there

``` bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts a new container.
-   `-d` --- Detached mode; runs the container in the background.
-   `--name` --- Assigns a name to the container.
-   `db` --- The assigned name of the newly created container.
-   `-e` --- Sets an environment variable.
-   `POSTGRES_PASSWORD=lab123` --- Sets the PostgreSQL password.
-   `-v` --- Mounts the volume.
-   `pgdata:/var/lib/postgresql/data` --- Attaches the `pgdata` volume
    to the existing PostgreSQL data directory.
-   `postgres:16` --- The image name and version tag used to create the
    container.

**Screenshot --- Recreate container with same volume**

![Screenshot](screenshots/08-recreate-container-with-same-volume.png)

``` bash
docker exec -it db psql -U postgres -c "select * from t;"
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `exec` --- Executes a command inside the container.
-   `-it` --- Stands for interactive terminal.
-   `db` --- The name of the targeted container.
-   `psql` --- PostgreSQL command-line client.
-   `-U postgres` --- Connects using the PostgreSQL user `postgres`.
-   `-c` --- Executes the SQL command provided.

**Complete command meaning:**

`docker exec -it db psql -U postgres -c "select * from t;"` --- Connects
to PostgreSQL inside the newly created `db` container and retrieves all
records from table `t`.

**Screenshot --- Verify data persistence**

![Screenshot](screenshots/09-verify-data-persistence.png)

## 4. List volumes

``` bash
docker volume ls
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `volume` --- Manages Docker volumes.
-   `ls` --- Lists the available volumes.

**Complete command meaning:**

`docker volume ls` --- Lists the Docker volumes.

**Screenshot --- List Docker volumes**

![Screenshot](screenshots/10-list-docker-volumes.png)
