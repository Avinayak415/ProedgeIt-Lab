# Task 4.3 --- Work with images

-   **Level:** Basic
-   **In simple words:** An image is a read-only template. You download
    images and then start containers from them.
-   **Real-time scenario:** You need to pick the right version of a
    software and keep your disk clean.

## What to do

**1. Download an image and list the images you have:**

``` bash
docker pull nginx:1.27
docker pull nginx:1.27-alpine
docker images
```

**2. Compare the sizes. The 'alpine' version is much smaller. Write the
two sizes in your notebook.**

**3. Give an image a second name (a tag) and look at its details:**

``` bash
docker tag nginx:1.27 mynginx:v1
docker inspect mynginx:v1 | head -30
```

**4. Remove an image you do not need:**

``` bash
docker rmi mynginx:v1
```

**5. Clean unused stuff (be careful, read the question before pressing
y):**

``` bash
docker system df
docker image prune
```

**Expected result:** You can download, list, tag and remove images, and
you know small images are better.

**Interview follow-up:** What is the difference between an image and a
container? What is a tag? Why not always use 'latest'?

------------------------------------------------------------------------

## 1. Download an image and list the images you have

``` bash
docker pull nginx:1.27
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `pull` --- downloads an image from the registry.
-   `nginx` --- image name.
-   `1.27` --- this is the specific version of the image.
-   `docker pull nginx:1.27` --- this command will download the Nginx
    1.27 version from Docker Hub to the local machine.

**Screenshot --- Download Docker Images**

![Screenshot](screenshots/01-download-docker-images.png)

``` bash
docker pull nginx:1.27-alpine
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `pull` --- it will download an image from the registry.
-   `nginx` --- image name.
-   `1.27-alpine` --- Nginx 1.27 version based on Alpine Linux.
-   `docker pull nginx:1.27-alpine` --- this command will download the
    Nginx 1.27 Alpine-based image from Docker Hub to the local machine.

``` bash
docker images
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `images` --- it will list all the images that are available locally.
-   `docker images` --- this command will display all the images that
    are downloaded on the local machine, including information such as
    image name, ID, disk usage, and content size.

**Screenshot --- List Docker Images**

![Screenshot](screenshots/02-list-docker-images.png)

## 2. Compare the sizes

The 'alpine' version is much smaller. Write the two sizes in your
notebook.

  Image                   Disk usage
  --------------------- ------------
  `nginx:1.27`                282 MB
  `nginx:1.27-alpine`        74.5 MB

**Observation:** The Alpine image is approximately 74% smaller in disk
usage.

## 3. Give an image a second name (a tag) and look at its details

``` bash
docker tag nginx:1.27 mynginx:v1
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `tag` --- it will create a tag name for the available existing
    image.
-   `nginx:1.27` --- this is the source image to which we want to give a
    tag name.
-   `mynginx:v1` --- new image name and tag.

``` bash
docker inspect mynginx:v1 | head -30
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `inspect` --- it will display detailed information about a Docker
    image or container.
-   `mynginx:v1` --- this is the assigned name and tag.
-   `|` --- this is a pipe; it will send the output of the first command
    to the next command.
-   `head -30` --- it will display the beginning of the input and show
    the first 30 lines.

**Screenshot --- Inspect Image Tag**

![Screenshot](screenshots/03-inspect-image-tag.png)

## 4. Remove an image you do not need

``` bash
docker rmi mynginx:v1
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `rmi` --- removes an image.
-   `mynginx:v1` --- image name and tag to remove.

**Screenshot --- Remove Image Tag**

![Screenshot](screenshots/04-remove-image-tag.png)

## 5. Clean unused stuff (be careful, read the question before pressing y)

``` bash
docker system df
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `system` --- it will manage and report Docker system resources.
-   `df` --- it will display disk usage.

**Screenshot --- Docker System Disk Usage**

![Screenshot](screenshots/05-docker-system-disk-usage.png)

``` bash
docker image prune
```

**Command breakdown:**

-   `docker` --- it will call the Docker command-line tool.
-   `image` --- it will refer to Docker images.
-   `prune` --- it will remove unused images.
-   `docker image prune` --- this command will clean up dangling images
    that are not referenced by a container or another image tag.

**Screenshot --- Prune Unused Images**

![Screenshot](screenshots/06-prune-unused-images.png)
