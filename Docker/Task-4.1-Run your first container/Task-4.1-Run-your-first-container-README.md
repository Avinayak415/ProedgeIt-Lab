# Task 4.1 -- Run your first container

- **Level:** Basic
- **In simple words:** A container is a small, ready-to-run program. You start it with one command.
- **Real-time scenario:** Your friend says "it works on my machine". With Docker you can run the same web server on any machine in seconds.

## What to do

**1. Check that Docker works:**

```bash
docker --version
docker run hello-world
```

**2. Run a web server called nginx in the background and open it in the browser on port 8080:**

```bash
docker run -d --name web -p 8080:80 nginx
curl http://localhost:8080
```

**3. See your running containers:**

```bash
docker ps
```

**4. Read the words:** `-d` means run in the background, `--name` gives a name, `-p 8080:80` means "my computer port 8080 goes to the container port 80".

**Expected result:** The nginx 'Welcome' page opens at `http://localhost:8080`.

**Interview follow-up:** What is a container? What does `-p 8080:80` mean?

---

## 1. Check that Docker works

```bash
docker --version
docker run hello-world
```

**Command breakdown:**

- `docker` --- this will call the Docker command-line tool.
- `--version` --- this will display the installed version of Docker.
- `docker --version` --- this command will display the installed version of Docker.

- `docker` --- this will call the Docker command-line tool.
- `run` --- this creates and starts a container.
- `hello-world` --- this is the name of the Docker image to run.
- `docker run hello-world` --- this command tells Docker to find the `hello-world` image locally. If the image is not available locally, Docker downloads it from Docker Hub, creates a container, and runs it.

**Screenshot -- Docker Version and Hello World Container**

![Screenshot](screenshots/01-hello-world-container.png)

## 2. Run a web server called nginx in the background

```bash
docker run -d --name web -p 8080:80 nginx
```

**Command breakdown:**

- `docker` --- this will call the Docker command-line tool.
- `run` --- this creates and starts a container.
- `-d` --- it means detached mode. It runs the container in the background.
- `--name web` --- this will assign the name `web` to the container.
- `-p 8080:80` --- it will map computer port 8080 to container port 80.
- `nginx` --- this is the Docker image that is used to create the container.
- `docker run -d --name web -p 8080:80 nginx` --- this command tells Docker to create and start an Nginx container and assign the name `web` to it. This container will run in the background and make the Nginx web server available through port 8080 on the computer, which forwards requests to port 80 inside the container.

**Screenshot -- Nginx Container Started**

![Screenshot](screenshots/02-nginx-container-started.png)

## 3. Access the Nginx web server using curl

```bash
curl http://localhost:8080
```

**Command breakdown:**

- `curl` --- this command-line tool is used to transfer data to or from a server.
- `http://localhost:8080` --- this is the URL used to access the web server. `localhost` refers to the local computer and `8080` is the host port mapped to the container's port 80.
- `curl http://localhost:8080` --- this command sends an HTTP request to the Nginx web server running inside the Docker container through port 8080 and displays the server response in the terminal.

**Screenshot -- Nginx Welcome Page Using curl**

![Screenshot](screenshots/03-nginx-welcome-curl.png)

## 4. Open the Nginx web server in the browser

Open the following URL in the browser:

```text
http://localhost:8080
```

The browser sends a request to the local computer on port 8080. Docker forwards the request to port 80 inside the Nginx container, and the Nginx welcome page is displayed.

**Screenshot -- Nginx Welcome Page in Browser**

![Screenshot](screenshots/04-nginx-welcome-browser.png)

## 5. See your running containers

```bash
docker ps
```

**Command breakdown:**

- `docker` --- this will call the Docker command-line tool.
- `ps` --- it will list the running containers.
- `docker ps` --- this command tells Docker to display the list of containers that are currently running. It provides information about each container, such as container ID, image name, command, creation time, status, port mapping, and container name.

**Screenshot -- Running Container Verification**

![Screenshot](screenshots/05-docker-ps-running-container.png)

## 6. Understand the Docker command options

The following options were used while creating the Nginx container:

- `-d` --- runs the container in detached mode, which means it runs in the background.
- `--name web` --- assigns the name `web` to the container.
- `-p 8080:80` --- maps port 8080 on the computer (host) to port 80 inside the container.

**Port mapping explanation:**

`-p 8080:80` means:

- `8080` --- the port on the host computer.
- `80` --- the port inside the Docker container.

When a user opens `http://localhost:8080` in the browser, Docker forwards the request from host port 8080 to container port 80, where the Nginx web server is listening.
