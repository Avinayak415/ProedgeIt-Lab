# Task 4.10 — Share Your Image on Docker Hub and Scan It

**Level:** Intermediate

**In simple words:** A registry is like a store for images. Others can download your image from it. A scan checks it for known security problems.

**Real-time scenario:** The team will pull your image from a registry. Security wants a scan first.

## What to do

**1. Log in and give your image a name that starts with your Docker Hub username, then push it:**

```bash
docker login
docker tag myapp:2.0 <your-user>/myapp:1.0.0
docker push <your-user>/myapp:1.0.0
```

**2. Prove it works from the registry: delete it locally and run it again:**

```bash
docker rmi <your-user>/myapp:1.0.0
docker run -d -p 5002:5000 <your-user>/myapp:1.0.0
```

**3. Scan the image with Trivy (install Trivy first):**

```bash
trivy image --severity HIGH,CRITICAL <your-user>/myapp:1.0.0
```

**4.** Write the number of HIGH and CRITICAL findings. Update the base image in the Dockerfile to a newer version, rebuild, scan again, and compare.

**5.** Write one line explaining why a version tag like `1.0.0` is better than `latest` in production.

**Expected result:** Your image is on Docker Hub, and you have a before-and-after scan result.

**Interview follow-up:** What is a registry? Name two registries (Docker Hub and AWS ECR). Why scan images?

---

## 1. Log in and give your image a name that starts with your Docker Hub username, then push it

```bash
docker login
```

**Command breakdown:**

- `docker` — Calls the Docker command-line tool.
- `login` — Authenticates with the Docker registry.

**Complete command meaning:**

`docker login` — Authenticates you with the Docker registry.

**Screenshot — Docker Hub login success**

![Screenshot](screenshots/01-docker-hub-login-success.png)

```bash
docker tag myapp:2.0 <your-user>/myapp:1.0.0
```

**Command breakdown:**

- `docker` — Calls the Docker command-line tool.
- `tag` — Creates another name tag for the existing image.
- `myapp:2.0` — The existing local image.
- `<your-user>` — Your Docker Hub username.
- `myapp:1.0.0` — The repository name and version tag.

**Complete command meaning:**

`docker tag myapp:2.0 <your-user>/myapp:1.0.0` — Assigns your existing `myapp:2.0` image a Docker Hub repository name and version `1.0.0`. It does not rebuild the image.

**Screenshot — Tag Docker image**

![Screenshot](screenshots/02-tag-docker-image.png)

```bash
docker push <your-user>/myapp:1.0.0
```

**Command breakdown:**

- `docker` — Calls the Docker command-line tool.
- `push` — Uploads the image to the registry.
- `avinashnayak415` — Your Docker Hub username.
- `myapp:1.0.0` — The repository name and image version tag.

**Complete command meaning:**

`docker push <your-user>/myapp:1.0.0` — Uploads your locally tagged image to your Docker Hub repository so other users can pull it.

**Screenshot — Push image to Docker Hub**

![Screenshot](screenshots/03-push-image-to-docker-hub.png)

## 2. Prove it works from the registry: delete it locally and run it again

```bash
docker rmi <your-user>/myapp:1.0.0
```

**Command breakdown:**

- `docker` — Calls the Docker command-line tool.
- `rmi` — Removes an image.
- `<your-user>` — Your Docker Hub username.
- `myapp:1.0.0` — The image repository name and version tag.

**Complete command meaning:**

`docker rmi <your-user>/myapp:1.0.0` — Removes the locally tagged image so that we can verify the image can be downloaded again from Docker Hub.

**Screenshot — Remove local image tag**

![Screenshot](screenshots/04-remove-local-image-tag.png)

```bash
docker run -d -p 5002:5000 <your-user>/myapp:1.0.0
```

**Command breakdown:**

- `docker` — Calls the Docker command-line tool.
- `run` — Creates and starts the Docker container.
- `-d` — Detached mode. This runs the container in the background.
- `-p 5002:5000` — Maps host port 5002 to container port 5000.
- `<your-user>` — Your Docker Hub username.
- `myapp:1.0.0` — The image name and version tag.

**Complete command meaning:**

`docker run -d -p 5002:5000 <your-user>/myapp:1.0.0` — Downloads the image from Docker Hub if it is not available locally, creates a container, and starts your Flask application on host port 5002.

**Screenshot — Run image from Docker Hub**

![Screenshot](screenshots/05-run-image-from-docker-hub.png)

## 3. Scan the image with Trivy (install Trivy first)

**Screenshot — Install Trivy**

![Screenshot](screenshots/06-install-trivy.png)

```bash
trivy image --severity HIGH,CRITICAL <your-user>/myapp:1.0.0
```

**Command breakdown:**

- `trivy` — Launches the vulnerability scanner.
- `image` — Tells Trivy to scan a container image.
- `--severity` — Filters findings by severity.
- `HIGH,CRITICAL` — Displays only high- and critical-severity vulnerabilities.
- `<your-user>/myapp:1.0.0` — The Docker Hub image repository and version tag.

**Complete command meaning:**

`trivy image --severity HIGH,CRITICAL <your-user>/myapp:1.0.0` — Scans your published Docker image and reports known HIGH and CRITICAL vulnerabilities in its operating-system packages and application dependencies.

**Screenshot — Scan image before update**

![Screenshot](screenshots/08-scan-image-before-update.png)
