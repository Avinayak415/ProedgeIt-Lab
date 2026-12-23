# Task 4.4 --- Build your own image with a Dockerfile

-   **Level:** Basic
-   **In simple words:** A Dockerfile is a text file with instructions.
    Docker reads it and builds your image.
-   **Real-time scenario:** A developer gives you a small Python web
    app. Package it so anyone can run it with one command.

## What to do

**1. Make a folder and a file called `app.py`:**

``` python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home(): return 'Hello from ProEdge'

@app.route('/health')
def health(): return 'ok'

app.run(host='0.0.0.0', port=5000)
```

**2. Make `requirements.txt` with one line:**

``` text
flask==3.0.3
```

**3. Make a file named `Dockerfile` (no extension):**

``` dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**4. In simple words:**

-   `FROM` = Start with Python.
-   `WORKDIR` = Work in `/app`.
-   `COPY` = Put files in.
-   `RUN` = Run a command while building.
-   `CMD` = What to run when the container starts.

**5. Build and run it:**

``` bash
docker build -t myapp:1.0 .
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `build` --- Builds the Docker image.
-   `-t` --- Assigns a name and tag.
-   `myapp:1.0` --- Image name and version tag.
-   `.` --- Tells Docker to use the current directory as the build
    context.
-   `docker build -t myapp:1.0 .` --- This command tells Docker to build
    an image named `myapp` with the tag `1.0` from the current working
    directory. This Docker image will contain a Python Flask
    application.

``` bash
docker run -d -p 5000:5000 --name myapp myapp:1.0
```

``` bash
curl http://localhost:5000/health
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Detached mode. This runs the container in the background.
-   `-p 5000:5000` --- Maps host port 5000 to container port 5000.
-   `--name myapp` --- Assigns the name `myapp` to the created
    container.
-   `myapp:1.0` --- The image used to create and start the container.
-   `docker run -d -p 5000:5000 --name myapp myapp:1.0` --- This command
    creates and starts a container named `myapp` using the image
    `myapp:1.0`. This image contains the Python Flask application.

`curl http://localhost:5000/health` --- Sends an HTTP request to your
Flask application's health endpoint to verify that the containerized
application is responding.

**Expected result:** The browser or curl shows `ok` on `/health`, from
your own image.

**Interview follow-up:** What is a Dockerfile? What is the difference
between RUN and CMD? Why copy `requirements.txt` before the rest of the
code?

------------------------------------------------------------------------

## 1. Make a folder and a file called `app.py`

``` python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home(): return 'Hello from ProEdge'

@app.route('/health')
def health(): return 'ok'

app.run(host='0.0.0.0', port=5000)
```

**Screenshot --- Create app.py**

![Screenshot](screenshots/01-create-app-py.png)

## 2. Make `requirements.txt` with one line

``` text
flask==3.0.3
```

**Screenshot --- Create requirements.txt**

![Screenshot](screenshots/02-create-requirements-txt.png)

## 3. Make a file named `Dockerfile` (no extension)

``` dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**Screenshot --- Create Dockerfile**

![Screenshot](screenshots/03-create-dockerfile.png)

## 4. In simple words

-   `FROM` = Start with Python.
-   `WORKDIR` = Work in `/app`.
-   `COPY` = Put files in.
-   `RUN` = Run a command while building.
-   `CMD` = What to run when the container starts.

## 5. Build and run it

``` bash
docker build -t myapp:1.0 .
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `build` --- Builds the Docker image.
-   `-t` --- Assigns a name and tag.
-   `myapp:1.0` --- Image name and version tag.
-   `.` --- Tells Docker to use the current directory as the build
    context.
-   `docker build -t myapp:1.0 .` --- This command tells Docker to build
    an image named `myapp` with the tag `1.0` from the current working
    directory. This Docker image will contain a Python Flask
    application.

**Screenshot --- Build Docker image**

![Screenshot](screenshots/04-build-docker-image.png)

``` bash
docker run -d -p 5000:5000 --name myapp myapp:1.0
```

``` bash
curl http://localhost:5000/health
```

**Command breakdown:**

-   `docker` --- Calls the Docker command-line tool.
-   `run` --- Creates and starts the container.
-   `-d` --- Detached mode. This runs the container in the background.
-   `-p 5000:5000` --- Maps host port 5000 to container port 5000.
-   `--name myapp` --- Assigns the name `myapp` to the created
    container.
-   `myapp:1.0` --- The image used to create and start the container.
-   `docker run -d -p 5000:5000 --name myapp myapp:1.0` --- This command
    creates and starts a container named `myapp` using the image
    `myapp:1.0`. This image contains the Python Flask application.

**Screenshot --- Run myapp container**

![Screenshot](screenshots/05-run-myapp-container.png)

`curl http://localhost:5000/health` --- Sends an HTTP request to your
Flask application's health endpoint to verify that the containerized
application is responding.

**Screenshot --- Test health endpoint**

![Screenshot](screenshots/06-test-health-endpoint.png)

**Screenshot --- Test homepage**

![Screenshot](screenshots/07-test-homepage.png)
