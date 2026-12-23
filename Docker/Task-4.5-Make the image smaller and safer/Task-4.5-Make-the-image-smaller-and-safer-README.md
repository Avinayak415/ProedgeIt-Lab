# Task 4.5 --- Make the image smaller and safer

-   **Level:** Intermediate
-   **In simple words:** Smaller images download faster. Containers
    should not run as the all-powerful `root` user.
-   **Real-time scenario:** The security team says your image is too big
    and runs as root. Improve it.

## What to do

**1. Check the size now:**

``` bash
docker images myapp
```

**2. Make a file named `.dockerignore` so useless files are not copied
into the image:**

``` text
.git
__pycache__
*.md
.env
```

**3. Change the Dockerfile to use a normal user instead of root:**

``` dockerfile
FROM python:3.12-slim
RUN useradd -m appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=appuser . .
USER appuser
CMD ["python", "app.py"]
```

**4. Rebuild with a new tag and check who runs the app:**

``` bash
docker build -t myapp:2.0 .
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `build` --- Builds the Docker image.
-   `-t` --- Assigns a name and tag to the image.
-   `myapp:2.0` --- Image name is `myapp` and version tag is `2.0`.
-   `.` --- Uses the current directory as the build context.
-   `docker build -t myapp:2.0 .` --- This command builds an image
    called `myapp` with the version tag `2.0` from the current working
    directory.

``` bash
docker run -d --name myapp2 -p 5001:5000 myapp:2.0
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Runs the container in detached mode.
-   `--name myapp2` --- Assigns the name `myapp2` to the container.
-   `-p 5001:5000` --- Maps host port 5001 to container port 5000.
-   `myapp:2.0` --- The image used to create the container.

``` bash
docker exec myapp2 whoami
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `exec` --- Executes a command inside a running container.
-   `myapp2` --- The name of the container in which the command needs to
    be executed.
-   `whoami` --- Displays the current username.

**5. Fill a small table: size before and after, user before (`root`) and
after (`appuser`).**

``` bash
docker images myapp
```

  Measurement      Before (`myapp:1.0`)   After (`myapp:2.0`)
  -------------- ---------------------- ---------------------
  Disk usage                     200 MB                198 MB
  Content size                  49.2 MB               48.3 MB
  User                             root               appuser

**Expected result:** `whoami` shows `appuser`, and you have a
before-and-after table.

**Interview follow-up:** Why not run as root? Why use a slim base image?
What does `.dockerignore` do?

------------------------------------------------------------------------

## 1. Check the size now

``` bash
docker images myapp
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `images` --- Lists the Docker images.
-   `myapp` --- The image name whose details need to be displayed.
-   `docker images myapp` --- This command displays the details of the
    image `myapp`.

**Screenshot --- Check image size before**

![Screenshot](screenshots/01-check-image-size-before.png)

## 2. Make a file named `.dockerignore` so useless files are not copied into the image

``` text
.git
__pycache__
*.md
.env
```

**Screenshot --- Create .dockerignore**

![Screenshot](screenshots/02-create-dockerignore.png)

## 3. Change the Dockerfile to use a normal user instead of root

``` dockerfile
FROM python:3.12-slim
RUN useradd -m appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=appuser . .
USER appuser
CMD ["python", "app.py"]
```

**Screenshot --- Update Dockerfile**

![Screenshot](screenshots/03-update-dockerfile.png)

## 4. Rebuild with a new tag and check who runs the app

``` bash
docker build -t myapp:2.0 .
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `build` --- Builds the Docker image.
-   `-t` --- Assigns a name and tag to the image.
-   `myapp:2.0` --- Image name is `myapp` and version tag is `2.0`.
-   `.` --- Uses the current directory as the build context.
-   `docker build -t myapp:2.0 .` --- This command builds the image
    called `myapp` with the version tag `2.0` from the current working
    directory.

**Screenshot --- Rebuild Docker image**

![Screenshot](screenshots/04-rebuild-docker-image.png)

``` bash
docker run -d --name myapp2 -p 5001:5000 myapp:2.0
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Runs the container in detached mode.
-   `--name myapp2` --- Assigns the name `myapp2` to the container.
-   `-p 5001:5000` --- Maps host port 5001 to container port 5000.
-   `myapp:2.0` --- The image used to create the container.

**Screenshot --- Run myapp2 container**

![Screenshot](screenshots/05-run-myapp2-container.png)

``` bash
docker exec myapp2 whoami
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `exec` --- Executes a command inside a running container.
-   `myapp2` --- The name of the container in which the command needs to
    be executed.
-   `whoami` --- Displays the current username.

**Screenshot --- Verify non-root user**

![Screenshot](screenshots/06-verify-non-root-user.png)

## 5. Fill a small table: size before and after, user before (root) and after (appuser)

``` bash
docker images myapp
```

  Measurement      Before (`myapp:1.0`)   After (`myapp:2.0`)
  -------------- ---------------------- ---------------------
  Disk usage                     200 MB                198 MB
  Content size                  49.2 MB               48.3 MB
  User                             root               appuser

**Screenshot --- Compare image sizes**

![Screenshot](screenshots/07-compare-image-sizes.png)
