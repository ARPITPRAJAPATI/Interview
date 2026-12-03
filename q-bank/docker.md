# Docker Interview Questions and Answers

**Level:** Beginner to Advanced  
**Topic:** Docker, Containerization, Dockerfile, Docker Compose, Networking, Volumes, Security, and Orchestration

---

# 1. Docker Fundamentals

## 1. What is Docker?

Docker is an open-source containerization platform used to package applications along with their dependencies.

It allows developers to build, ship, and run applications consistently across different environments.

A Docker image contains:
- Application code
- Runtime
- Libraries
- Dependencies
- Configuration

When we run an image, it creates a container.

**Example:**

Suppose a Node.js application works on your laptop but fails on the production server because of different Node.js versions.

Docker solves this problem by packaging the application and its required environment into an image.

**Use Case:**
- Running applications consistently across development, testing, and production.
- Deploying applications using CI/CD pipelines.
- Packaging microservices.

## 2. What is a Docker Container?

A Docker container is a lightweight, standalone, runnable instance of a Docker image.

Containers share the host operating system's kernel instead of running a complete operating system separately.

Each container gets an isolated view of resources such as:
- Filesystem
- Network interface
- Process tree
- Hostname

**Example:**

We can run multiple containers on one machine:

- Container 1: Node.js backend
- Container 2: PostgreSQL database
- Container 3: Redis cache

All three containers can run independently on the same host.

**Use Case:**

Running multiple services of an application without installing every dependency directly on the host machine.

## 3. Difference Between Docker Image and Docker Container

A Docker image is a read-only template used to create containers.

A Docker container is an instance of that image.

| Docker Image | Docker Container |
|---|---|
| Read-only template | Running or stopped instance |
| Contains application and dependencies | Executes the application |
| Built using a Dockerfile | Created from an image |
| Can create multiple containers | Represents one container instance |
| Has read-only layers | Adds a writable layer |

**Example:**

```bash
docker build -t myapp .
```

This creates an image.

```bash
docker run -d --name mycontainer myapp
```

This creates and starts a container from that image.

**Real-world example:**

Think of an image as a class and a container as an object created from that class.

## 4. What are the Features of Docker?

Important features include:

1. **Containerization:** Packages applications and dependencies into isolated containers.

2. **Resource Efficiency:** Containers share the host OS kernel, reducing overhead.

3. **Portability:** Applications can run consistently across supported environments.

4. **Isolation:** Containers have separate process and filesystem views.

5. **Image Layering:** Images are built using reusable layers.

6. **Automated Builds:** Dockerfiles define repeatable image-building instructions.

7. **Docker Hub:** Provides a registry to find, store, and share images.

**Use Case:**

A development team can build an application image once and use the same image in testing and production.

## 5. What are the Pros and Cons of Docker?

### Advantages

- **Portability:** Applications can run consistently across environments.
- **Resource Efficiency:** Containers use fewer resources than full virtual machines in many workloads.
- **Isolation:** Applications run in separate container environments.
- **Automation:** Dockerfiles make builds repeatable.
- **Scalability:** Multiple container instances can run to handle increased traffic.

### Disadvantages

- **Learning Curve:** Containerization concepts require initial learning.
- **Resource Usage:** Containers still consume CPU, memory, and storage.
- **Security Risks:** Incorrect configurations can expose the host or application.
- **Orchestration Complexity:** Managing large numbers of containers requires orchestration tools.

**Use Case:**

Docker is useful for microservices and CI/CD, but production deployments still require proper security, monitoring, and resource management.

## 6. Explain the Components of Docker.

Docker has several core components:

### 1. Docker Engine

The core client-server application responsible for building and running containers.

It includes:
- Docker Daemon
- Docker REST API
- Docker CLI

### 2. Docker Images

Read-only templates containing application code and dependencies.

### 3. Docker Containers

Running instances of Docker images.

### 4. Docker Compose

A tool used to define and run multiple containers using a YAML configuration file.

### 5. Docker Registry

A storage and distribution system for Docker images.

Example: Docker Hub.

**Example Workflow:**

```text
Dockerfile
    |
    v
Docker Image
    |
    v
Docker Container
    |
    v
Running Application
```

## 7. What is the Functionality of a Hypervisor?

A hypervisor is virtualization software that allows multiple virtual machines to run on a single physical machine.

Each virtual machine can have its own operating system.

The hypervisor manages:
- CPU allocation
- Memory allocation
- Storage
- Network resources
- Isolation between virtual machines

**Examples:**
- VMware
- VirtualBox
- Hyper-V

**Use Case:**

Running Windows and Linux virtual machines on the same physical server.

## 8. Difference Between Docker and Virtualization

Docker uses containerization, while traditional virtualization uses virtual machines.

| Docker | Virtual Machines |
|---|---|
| Uses containers | Uses virtual machines |
| Shares the host OS kernel | Each VM has its own guest OS |
| Lightweight | Comparatively heavier |
| Faster startup | Usually slower startup |
| Uses fewer resources in many cases | Requires more resources |
| Runs through a container runtime | Runs through a hypervisor |
| Useful for microservices and CI/CD | Useful for different OS environments and legacy applications |

**Example:**

Suppose a server needs to run five Node.js microservices.

With Docker, we can run five containers sharing the host kernel.

With traditional virtualization, each VM generally needs its own guest OS.

**Important Interview Point:**

Docker provides process-level isolation, while virtual machines provide hardware-level virtualization with separate guest operating systems.

---

# 2. Dockerfile and Image Building

## 9. What are the States of a Docker Container?

A Docker container can have different states:

### 1. Running

The container's main process is actively executing.

### 2. Paused

The container's processes are temporarily suspended.

### 3. Stopped / Exited

The container's main process has ended.

**Commands:**

```bash
docker ps
```

Shows running containers.

```bash
docker ps -a
```

Shows all containers, including stopped containers.

## 10. What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a Docker image.

It defines:
- Base image
- Working directory
- Dependencies
- Application files
- Startup command

**Example:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

### Explanation

| Instruction | Purpose |
|---|---|
| FROM | Defines the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files into the image |
| RUN | Executes commands during image building |
| EXPOSE | Documents the application's listening port |
| CMD | Defines the default startup command |

**Build the image:**

```bash
docker build -t my-python-app .
```

**Run the container:**

```bash
docker run -d -p 8000:8000 my-python-app
```

**Use Case:**

When deploying a Python or Node.js backend, a Dockerfile defines exactly how the application environment should be created.

## 11. Difference Between CMD and ENTRYPOINT

Both CMD and ENTRYPOINT define what runs when a container starts.

### CMD

- Provides a default command or default arguments.
- Can be overridden through arguments passed to `docker run`.
- Useful for default container behavior.

### ENTRYPOINT

- Defines the main executable of the container.
- Makes the container behave like a specific executable.
- Can receive default arguments from CMD.

**Example:**

```dockerfile
ENTRYPOINT ["python", "app.py"]

CMD ["--port", "8000"]
```

The default execution becomes:

```bash
python app.py --port 8000
```

We can override the default arguments:

```bash
docker run myapp --port 9000
```

Now the application receives port 9000.

**Interview Tip:**

Use ENTRYPOINT when the container should always execute a particular program. Use CMD for default commands or arguments that should be easy to override.

## 12. Difference Between Shell Form and Exec Form

Docker instructions such as RUN, CMD, and ENTRYPOINT support two forms.

### Shell Form

```dockerfile
CMD python app.py
```

- Executes through a shell, generally `/bin/sh -c` on Linux.
- Supports shell features such as variable expansion.
- The application runs as a child process of the shell.
- Signal handling can become less direct.

### Exec Form

```dockerfile
CMD ["python", "app.py"]
```

- Executes the program directly.
- Does not use an intermediate shell by default.
- Helps the application receive signals correctly.
- Generally preferred for production containers.

**Use Case:**

Graceful shutdown is important for backend applications. Exec form helps the application receive termination signals directly.

## 13. Difference Between ARG and ENV

Both ARG and ENV define variables in a Dockerfile.

### ARG

- Defines build-time variables.
- Used while building the image.
- Values can be passed using `--build-arg`.
- Not automatically available as environment variables in the running container.

Example:

```dockerfile
ARG APP_VERSION=1.0

RUN echo $APP_VERSION
```

Build command:

```bash
docker build --build-arg APP_VERSION=2.0 -t myapp .
```

### ENV

- Defines environment variables.
- Available during image building and container runtime.
- Values are stored in image configuration unless overridden.
- Can be accessed by applications running inside the container.

Example:

```dockerfile
ENV NODE_ENV=production
```

**Comparison:**

| ARG | ENV |
|---|---|
| Build-time variable | Environment variable |
| Mainly used during build | Available at runtime |
| Passed using `--build-arg` | Can be overridden using `docker run -e` |
| Not automatically persisted as a runtime environment variable | Stored in image configuration |

**Important:**

Do not use ARG or ENV to securely store passwords, API keys, or other secrets.

## 14. Difference Between ADD and COPY

Both instructions copy files into a Docker image.

### COPY

- Copies files and directories from the build context.
- Performs straightforward file-copy operations.
- Recommended for most file-copying tasks.

Example:

```dockerfile
COPY app.js /app/
```

### ADD

- Copies files and directories.
- Can automatically extract local tar archives.
- Supports additional functionality such as URL sources.

Example:

```dockerfile
ADD files.tar /app/
```

This can automatically extract a supported local tar archive.

**Interview Tip:**

Prefer COPY unless you specifically need ADD's additional functionality.

## 15. What is Docker Build Context and .dockerignore?

### Docker Build Context

The build context is the collection of files and directories sent to the Docker daemon when an image is built.

Example:

```bash
docker build -t myapp .
```

Here, `.` represents the current directory as the build context.

### .dockerignore

A `.dockerignore` file specifies which files and directories should be excluded from the build context.

Example:

```text
node_modules
.git
.env
logs
coverage
```

**Why is it important?**

- Reduces build context size.
- Improves build performance.
- Prevents unnecessary files from entering the image.
- Helps avoid accidentally including sensitive files.

**Use Case:**

For a Node.js project, excluding `node_modules` prevents the local dependency directory from unnecessarily being sent during the build.

## 16. What is a Multi-Stage Build in Docker?

A multi-stage build uses multiple FROM instructions in a single Dockerfile.

It allows us to use one stage for building an application and another stage for running it.

Only the required output is copied into the final image.

**Example:**

```dockerfile
FROM golang:1.22 AS builder

WORKDIR /src

COPY . .

RUN go build -o app

FROM alpine

COPY --from=builder /src/app /app

CMD ["/app"]
```

### Explanation

**Stage 1: Builder**

- Uses the Go image.
- Copies the source code.
- Compiles the application.

**Stage 2: Final Image**

- Uses a smaller Alpine image.
- Copies only the compiled application.
- Does not include the complete build environment.

**Advantages:**

- Smaller final image.
- Fewer unnecessary dependencies.
- Reduced attack surface.
- Cleaner production deployment.

**Use Case:**

Building a Go, Java, or frontend application where compilers and build tools are not needed at runtime.

## 17. Best Practices to Reduce Docker Image Size

Important techniques:

1. **Use Multi-Stage Builds**

   Keep compilers and build tools out of the final image.

2. **Use Minimal Base Images**

   Prefer suitable slim, Alpine, or distroless images.

3. **Optimize Layer Caching**

   Copy dependency files before frequently changing source code.

4. **Use .dockerignore**

   Exclude unnecessary files from the build context.

5. **Combine Related RUN Commands**

   Combine package installation and cleanup operations in the same layer.

**Example:**

Instead of copying the entire Node.js project first, use:

```dockerfile
COPY package*.json ./

RUN npm install

COPY . .
```

This allows Docker to reuse the dependency installation layer when only application source code changes.

---

# 3. Docker Hub, Registry, and Image Management

## 18. What is Docker Hub?

Docker Hub is a hosted container registry used to store, share, and distribute Docker images.

It provides:
- Public repositories
- Private repositories
- Official images
- Community images
- Image versioning

**Example:**

```bash
docker pull nginx
```

Downloads the Nginx image from Docker Hub if it is not already available locally.

**Use Case:**

A developer can download an official PostgreSQL image instead of manually installing PostgreSQL inside a container.

## 19. Difference Between Docker Registry and Docker Hub

A Docker Registry is a service that stores and distributes container images.

Docker Hub is Docker's hosted registry service.

| Docker Registry | Docker Hub |
|---|---|
| General image storage service | Docker's hosted registry |
| Can be public or private | Provides public and private repositories |
| Can be self-hosted | Managed hosted service |
| Organizations can run their own registry | Users can share and download images |

**Example:**

An organization can run its own private registry to store internal application images.

Alternatively, it can use Docker Hub.

## 20. Command to Export a Docker Image as an Archive

Use `docker save`.

```bash
docker save -o myimage.tar myimage
```

This creates a TAR archive containing the Docker image.

**Use Case:**

Transferring an image to another server without pushing it to a remote registry.

## 21. Command to Import a Previously Exported Docker Image

Use `docker load`.

```bash
docker load -i myimage.tar
```

This loads the saved Docker image into the local Docker environment.

**Workflow:**

```bash
# On the source machine
docker save -o myimage.tar myimage

# Transfer myimage.tar to another machine

# On the destination machine
docker load -i myimage.tar
```

## 22. Difference Between docker save/load and docker export/import

These commands are used for different purposes.

### docker save / docker load

- Works with Docker images.
- Preserves image layers.
- Preserves image tags and metadata.
- Useful for transferring complete images.

Example:

```bash
docker save -o image.tar myapp

docker load -i image.tar
```

### docker export / docker import

- Works with containers and their filesystems.
- Exports the container filesystem.
- Does not preserve the original image history and layers.
- Useful for creating a simplified image from a container filesystem.

Example:

```bash
docker export mycontainer -o container.tar

docker import container.tar newimage
```

**Comparison:**

| docker save/load | docker export/import |
|---|---|
| Transfers images | Transfers container filesystem |
| Preserves image layers | Does not preserve original image layers |
| Preserves image metadata and tags | Does not preserve original image history |
| Used for image backup and transfer | Used to create an image from an exported filesystem |

**Interview Tip:**

Use `save/load` when you want to transfer an image. Use `export/import` when you want to export a container's filesystem.

---

# 4. Container Management and Lifecycle

## 23. Can a Paused Container Be Removed?

Yes.

A paused container can be removed using:

```bash
docker rm -f <container_id>
```

The `-f` option forces removal and can unpause the container before removing it.

Alternatively, unpause it first:

```bash
docker unpause <container_id>

docker rm <container_id>
```

## 24. How Do You Count Running, Paused, and Stopped Containers?

### Running Containers

```bash
docker ps -q | wc -l
```

### Paused Containers

```bash
docker ps -aq -f "status=paused" | wc -l
```

### Stopped Containers

```bash
docker ps -aq -f "status=exited" | wc -l
```

**Explanation:**

- `docker ps` lists running containers.
- `-a` includes all containers.
- `-q` displays only container IDs.
- `-f` filters containers.
- `wc -l` counts the output lines.

## 25. Difference Between docker start, docker stop, and docker kill

### docker start

Starts an existing stopped container.

```bash
docker start mycontainer
```

### docker stop

Gracefully stops a running container.

```bash
docker stop mycontainer
```

Docker sends SIGTERM first and sends SIGKILL after the configured timeout if the process does not stop.

### docker kill

Immediately sends SIGKILL by default.

```bash
docker kill mycontainer
```

**Comparison:**

| Command | Purpose |
|---|---|
| docker start | Starts a stopped container |
| docker stop | Gracefully stops a container |
| docker kill | Immediately terminates the container process |

**Use Case:**

Use `docker stop` during normal deployment or shutdown. Use `docker kill` when immediate termination is required.

## 26. Preferred Method: docker stop Followed by docker rm or Just docker rm?

The recommended approach is:

```bash
docker stop mycontainer

docker rm mycontainer
```

This allows the application to shut down gracefully before removing the container.

If the container is already stopped, we can directly remove it:

```bash
docker rm mycontainer
```

**Use Case:**

During application updates, gracefully stop the old container before removing it.

## 27. Difference Between docker rm and docker rmi

| docker rm | docker rmi |
|---|---|
| Removes containers | Removes images |
| Works with container IDs or names | Works with image IDs or names |
| Does not directly delete images | Does not directly delete containers |

**Examples:**

```bash
docker rm mycontainer
```

Removes a container.

```bash
docker rmi myimage
```

Removes an image.

**Important:**

An image generally cannot be removed while a container still references it, even if that container is stopped.

## 28. Explain the Lifecycle of a Docker Container

A typical container lifecycle:

```text
Created
   |
   v
Running
   |
   v
Paused / Unpaused
   |
   v
Stopped
   |
   v
Removed
```

### 1. Created

The container is created but not started.

```bash
docker create nginx
```

### 2. Running

The container starts executing.

```bash
docker start <container_id>
```

### 3. Paused

The container's processes are temporarily suspended.

```bash
docker pause <container_id>
```

### 4. Unpaused

The suspended processes resume.

```bash
docker unpause <container_id>
```

### 5. Stopped

The container's main process is stopped.

```bash
docker stop <container_id>
```

### 6. Removed

The container is deleted.

```bash
docker rm <container_id>
```

## 29. Can a Container Restart by Itself?

Yes.

Docker supports restart policies that automatically restart containers under defined conditions.

Example:

```bash
docker run -d --restart always nginx
```

This configures the container to restart automatically according to the `always` policy.

**Use Case:**

A long-running backend service should restart if it unexpectedly stops.

## 30. Difference Between Docker Restart Policies: no, on-failure, and always

Restart policies control how Docker handles containers that stop.

### 1. no

- Default restart policy.
- Container is not automatically restarted.
- Requires manual restart.

```bash
docker run --restart no nginx
```

**Use Case:** One-time jobs or temporary containers.

### 2. on-failure

- Restarts only when the container exits with a non-zero status.
- Supports a maximum retry count.

```bash
docker run --restart on-failure:5 nginx
```

**Use Case:** Applications that should be restarted when they fail unexpectedly.

### 3. always

- Restarts whenever the container stops.
- Also restarts when the Docker daemon restarts, subject to Docker's restart-policy behavior.

```bash
docker run --restart always nginx
```

**Use Case:** Long-running application services.

---

# 5. Docker Engine and Important Commands

## 31. How Do Docker Daemon and Docker Client Communicate?

Docker follows a client-server architecture.

### Docker Client

The Docker CLI is used to send commands.

Example:

```bash
docker run nginx
```

### Docker Daemon

The Docker daemon (`dockerd`) performs the actual work, such as:
- Building images
- Creating containers
- Managing networks
- Managing volumes

### Communication

The client communicates with the daemon through the Docker REST API.

By default, communication commonly uses a Unix socket on Linux. A network interface can also be configured.

**Workflow:**

```text
User
 |
 v
Docker CLI
 |
 v
Docker REST API
 |
 v
Docker Daemon
 |
 v
Container / Image / Network / Volume
```

## 32. What Does docker info Do?

The command:

```bash
docker info
```

Displays information about the Docker installation and environment.

It includes:
- Number of containers
- Number of images
- Storage driver
- Operating system information
- Kernel version
- Docker configuration

**Use Case:**

Checking the Docker environment before troubleshooting deployment problems.

## 33. How Do You Check Docker Client and Server Versions?

Use:

```bash
docker version
```

It displays information about:
- Docker Client
- Docker Server / Engine

**Why is it useful?**

It helps identify version differences between the Docker CLI and Docker Engine.

## 34. How Do You Inspect Docker Image or Container Metadata?

Use:

```bash
docker inspect <image_name_or_container_id>
```

It returns detailed JSON information.

It can include:
- Container configuration
- Environment variables
- Network settings
- Mounts
- Image metadata
- Runtime details

**Use Case:**

If a container is not connecting to the correct network, `docker inspect` can help check its network configuration.

## 35. What Are the Essential Docker Commands?

| Command | Purpose |
|---|---|
| `docker run` | Creates and starts a container |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker exec` | Runs a command inside a running container |
| `docker stop` | Gracefully stops a container |
| `docker start` | Starts a stopped container |
| `docker build` | Builds an image |
| `docker images` | Lists local images |
| `docker pull` | Downloads an image |
| `docker push` | Uploads an image to a registry |
| `docker logs` | Displays container logs |
| `docker inspect` | Displays detailed metadata |
| `docker rm` | Removes containers |
| `docker rmi` | Removes images |
| `docker volume ls` | Lists Docker volumes |
| `docker network ls` | Lists Docker networks |

## 36. What Are Docker Object Labels?

Docker labels are key-value metadata attached to Docker objects.

Labels can be applied to:
- Images
- Containers
- Volumes
- Networks

Example:

```bash
docker run -d \
  --label environment=production \
  nginx
```

Here, the container gets the label:

```text
environment=production
```

**Use Case:**

An organization can label containers based on:
- Environment
- Team
- Application
- Project

This makes resource organization and filtering easier.

## 37. Why Is docker system prune Used?

`docker system prune` removes unused Docker resources to free disk space.

Command:

```bash
docker system prune
```

It can remove:
- Stopped containers
- Unused networks
- Dangling images
- Build cache

To include unused volumes:

```bash
docker system prune --volumes
```

**Important:**

Be careful when using prune commands, especially with volumes, because unused resources may still contain data you want to keep.

**Use Case:**

Cleaning unused Docker resources on a development machine or build server.

## 38. How Do You Access a Running Container?

Use `docker exec`.

```bash
docker exec -it <container_id_or_name> /bin/bash
```

### Meaning of Flags

- `-i`: Keeps standard input open.
- `-t`: Allocates a terminal.

If Bash is not installed, try:

```bash
docker exec -it <container_name> sh
```

**Use Case:**

Entering a running PostgreSQL or Node.js container to inspect files or execute commands.

## 39. Difference Between docker exec and docker attach

### docker exec

- Starts a new process inside an existing running container.
- Can open a new shell.
- Exiting the shell normally does not stop the container.

Example:

```bash
docker exec -it mycontainer bash
```

### docker attach

- Connects to the container's existing main process.
- Shows its live standard output and error streams.
- Can send input to the main process.

Example:

```bash
docker attach mycontainer
```

To detach without stopping the container, normally use:

```text
Ctrl + P
Ctrl + Q
```

**Comparison:**

| docker exec | docker attach |
|---|---|
| Starts a new process | Connects to the existing main process |
| Useful for opening a shell | Useful for viewing or interacting with the main process |
| Exiting the new shell normally leaves the container running | Sending signals to the main process may stop the container |

**Interview Tip:**

Use `docker exec` for debugging and executing commands inside a running container.

## 40. How Do You Debug Docker Container Issues?

Useful commands:

### 1. Check Logs

```bash
docker logs <container_id>
```

Displays application output.

### 2. Open an Interactive Shell

```bash
docker exec -it <container_id> bash
```

Allows you to inspect the container.

### 3. Inspect Configuration

```bash
docker inspect <container_id>
```

Displays container metadata and configuration.

### 4. Check Running Processes

```bash
docker exec <container_id> ps aux
```

Shows processes running inside the container.

### 5. Test Network Connectivity

```bash
docker exec <container_id> ping <hostname>
```

Checks connectivity if the required utility is installed.

### 6. Check Resource Usage

```bash
docker stats <container_id>
```

Displays live CPU and memory usage.

**Practical Debugging Workflow:**

```text
Container Not Working
        |
        v
Check docker ps
        |
        v
Check docker logs
        |
        v
Check docker inspect
        |
        v
Check docker exec
        |
        v
Check Network and Resources
```

---

# 6. Docker Storage and Volumes

## 41. Difference Between Daemon-Level and Container-Level Logging

### Daemon-Level Logging

Controls Docker daemon logging behavior.

It includes global daemon configuration, such as the default logging driver.

### Container-Level Logging

Controls logging for an individual container.

Container logs can be viewed using:

```bash
docker logs <container_name>
```

**Comparison:**

| Daemon-Level Logging | Container-Level Logging |
|---|---|
| Applies to Docker daemon | Applies to individual containers |
| Configures daemon behavior | Configures application container logging |
| Can define default logging behavior | Can define container-specific logging settings |

**Use Case:**

An organization may configure a default logging driver for all containers while using specific logging settings for a particular application.

## 42. Where Are Docker Volumes Stored?

On a typical Linux Docker installation, Docker-managed volumes are stored under:

```text
/var/lib/docker/volumes/
```

Docker manages this location.

Volumes allow data to persist even after the container using them is removed.

**Use Case:**

A PostgreSQL container stores database files in a Docker volume so that recreating the container does not delete the database data.

## 43. When Can You Lose Data Stored in a Container?

Data can be lost when:
- A container is deleted.
- Important files exist only in the container's writable layer.
- The container is recreated without attaching the original persistent storage.
- A volume or bind-mounted directory is deliberately deleted or overwritten.

**Solution:**

Use Docker volumes or bind mounts for important data.

**Example:**

Without persistent storage:

```bash
docker run -d postgres
```

The database files are stored in the container's writable layer by default.

With a volume:

```bash
docker run -d \
  -v postgres_data:/var/lib/postgresql/data \
  postgres
```

The database data is stored in the Docker-managed volume.

## 44. Difference Between Docker Volumes, Bind Mounts, and tmpfs Mounts

Docker provides three common ways to mount storage.

### 1. Docker Volumes

- Managed by Docker.
- Stored in Docker's storage area on the host.
- Recommended for persistent application data.
- Can be shared between containers.

Example:

```bash
docker volume create mydata

docker run -d \
  -v mydata:/app/data \
  nginx
```

**Use Case:**

Storing PostgreSQL database files.

### 2. Bind Mounts

- Connect a specific host file or directory to a container.
- Managed directly through the host filesystem.
- Useful for development and sharing source code.

Example:

```bash
docker run -d \
  -v $(pwd):/app \
  node
```

**Use Case:**

Sharing local source code with a Node.js development container.

### 3. tmpfs Mounts

- Stores data in host memory.
- Does not persist data on disk.
- Data disappears when the container stops.
- Useful for temporary data.

Example:

```bash
docker run -d \
  --tmpfs /app/temp \
  nginx
```

**Use Case:**

Temporary files that do not need to be stored permanently.

### Comparison

| Feature | Volume | Bind Mount | tmpfs |
|---|---|---|---|
| Managed by | Docker | Host | Host memory |
| Persistent | Yes | Yes | No |
| Stored on disk | Yes | Yes | No |
| Common use | Database data | Development files | Temporary data |

**Interview Tip:**

Use volumes for persistent database storage, bind mounts for local development, and tmpfs for temporary memory-based storage.

## 45. How Do You Share Data Between Containers?

Data can be shared between containers using:
- Docker volumes
- `--volumes-from`

### Using a Shared Volume

Create a volume:

```bash
docker volume create shared_data
```

Run the first container:

```bash
docker run -d \
  --name container1 \
  -v shared_data:/app/data \
  nginx
```

Run the second container:

```bash
docker run -d \
  --name container2 \
  -v shared_data:/app/data \
  nginx
```

Both containers mount the same volume.

### Using --volumes-from

A new container can reuse the volumes mounted by another container.

Example:

```bash
docker run -d \
  --volumes-from container1 \
  nginx
```

**Use Case:**

Sharing files between multiple application containers.

---

# 7. Docker Images and Build Cache

## 46. Difference Between Docker Image and Docker Layer

A Docker image is made up of multiple read-only layers.

Each layer represents filesystem changes introduced during the image build.

Example:

```dockerfile
FROM node:24

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

CMD ["node", "server.js"]
```

The instructions contribute to the image's layered structure.

### Docker Image

The complete image containing the application and its dependencies.

### Docker Layer

An individual read-only filesystem layer that forms part of the image.

**Advantages of Layers:**

- Reusability
- Better storage efficiency
- Build caching
- Faster image distribution

**Real-world example:**

If two images use the same base image, Docker can reuse common layers instead of storing duplicate copies.

## 47. How Does Docker Build Cache Work?

Docker caches the results of Dockerfile instructions during image building.

When the same instruction and its relevant inputs have not changed, Docker can reuse the cached result.

**Example:**

```dockerfile
FROM node:24

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm install

COPY . .

CMD ["node", "server.js"]
```

Suppose we change only `server.js`.

Docker can reuse the dependency installation layer because the package files have not changed.

However, when a layer is invalidated, subsequent layers may also need to be rebuilt.

**Best Practice:**

Copy dependency files before copying frequently changing application code.

**Use Case:**

Faster CI/CD builds when application code changes frequently but dependencies remain the same.

## 48. What Is a Dangling Image?

A dangling image is an untagged image that is not referenced by a container.

It can remain after rebuilding images using the same tag.

To list dangling images:

```bash
docker images -f "dangling=true"
```

To remove dangling images:

```bash
docker image prune
```

**Use Case:**

Cleaning up unused image layers to free disk space on a development or CI/CD server.

## 49. How Do You Limit CPU and Memory Usage of a Container?

Docker provides resource limit options.

### CPU Limit

Use `--cpus`.

### Memory Limit

Use `-m` or `--memory`.

Example:

```bash
docker run -d \
  --cpus=2 \
  --memory=1024m \
  nginx
```

This limits the container to:
- Up to 2 CPUs worth of CPU time.
- 1024 MB of memory.

**Why is it important?**

Without proper resource limits, one container may consume excessive resources and affect other applications running on the same host.

**Use Case:**

A backend service should not consume all available memory on a shared server.

---

# 8. Docker Networking

## 50. How Do You Manage Network Connectivity Between Containers and the Host?

Docker provides different network drivers.

### 1. Bridge Network

- Common default network type for standalone containers.
- Containers connected to the same bridge can communicate.
- Uses network isolation and typically NAT for external connectivity.

Example:

```bash
docker run -d --name app1 nginx
```

### 2. Host Network

- Container shares the host's network namespace.
- Uses the host's network interfaces.
- Removes normal network namespace isolation.

Example:

```bash
docker run -d \
  --network host \
  nginx
```

### 3. Custom Bridge Network

- Allows selected containers to communicate.
- Provides automatic DNS-based service discovery by container name.
- Helps isolate application groups.

Example:

```bash
docker network create mynetwork

docker run -d \
  --name backend \
  --network mynetwork \
  nginx

docker run -d \
  --name frontend \
  --network mynetwork \
  nginx
```

Now containers on the same custom bridge network can communicate using container names.

### 4. Overlay Network

- Supports communication between services across multiple Docker Swarm nodes.
- Used in multi-host container networking.

Example:

```bash
docker network create \
  --driver overlay \
  my_overlay_network
```

### 5. Macvlan Network

- Assigns a container its own MAC address.
- Makes the container appear as a separate device on the physical network.

### Comparison

| Network Type | Main Purpose |
|---|---|
| Bridge | Communication between containers on one Docker host |
| Host | Share host network namespace |
| Custom Bridge | Isolated communication with container-name DNS |
| Overlay | Communication across multiple Swarm nodes |
| Macvlan | Give containers their own MAC addresses |

**Interview Tip:**

For a typical multi-container application on one host, a custom bridge network is a common choice.

---

# 9. Docker Internals

## 51. What Are Linux Namespaces and Cgroups?

Docker containers use Linux kernel features to provide isolation and resource management.

Two important concepts are Namespaces and Cgroups.

### 1. Namespaces

Namespaces provide isolation by giving a container its own view of system resources.

Important namespace types:

| Namespace | Purpose |
|---|---|
| PID | Isolates process IDs |
| NET | Isolates network interfaces |
| MNT | Isolates filesystem mount points |
| IPC | Isolates inter-process communication |
| UTS | Isolates hostname and domain name |
| USER | Isolates user and group IDs |

**Example:**

A process inside one container sees its own isolated process environment instead of seeing every process on the host.

### 2. Cgroups (Control Groups)

Cgroups control and account for the resources used by processes.

They can manage:
- CPU
- Memory
- Disk I/O
- Other resource usage

**Example:**

```bash
docker run --cpus=2 --memory=1g nginx
```

Docker uses resource-control mechanisms to enforce these limits.

### Difference

| Namespaces | Cgroups |
|---|---|
| Provide isolation | Control resource usage |
| Separate views of system resources | Limit and account for resources |
| Help isolate processes and networks | Help manage CPU and memory |

**Interview Tip:**

Namespaces answer: "What can a container see?"

Cgroups answer: "How much resources can a container use?"

---

# 10. Docker Compose and Multi-Container Applications

## 52. What Is Docker Compose?

Docker Compose is a tool used to define and run multi-container applications using a YAML configuration file.

Instead of running multiple `docker run` commands manually, we define services in a single file.

Example:

```yaml
services:
  backend:
    image: node:24
    ports:
      - "5000:5000"

  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example
```

Start the application:

```bash
docker compose up -d
```

Stop and remove the Compose application:

```bash
docker compose down
```

**Advantages:**

- Easy multi-container management.
- Centralized configuration.
- Automatic network creation.
- Easier local development.
- Simplified startup and shutdown.

**Use Case:**

Running a backend, PostgreSQL database, and Redis cache together.

## 53. Difference Between Dockerfile and docker-compose.yml

### Dockerfile

Defines how to build a Docker image.

It contains:
- Base image
- Dependencies
- Application files
- Build instructions
- Startup command

### docker-compose.yml

Defines how multiple services should run together.

It can specify:
- Services
- Images or build configurations
- Ports
- Volumes
- Networks
- Environment variables
- Dependencies

### Comparison

| Dockerfile | docker-compose.yml |
|---|---|
| Builds an image | Defines and runs services |
| Focuses on one image | Can manage multiple services |
| Contains build instructions | Contains runtime configuration |
| Used with `docker build` | Used with `docker compose up` |

**Example:**

A Node.js Dockerfile builds the backend image.

A Compose file starts the backend along with PostgreSQL and Redis.

## 54. Can You Use JSON Instead of YAML in Docker Compose?

Docker Compose supports JSON syntax as well as YAML syntax for its configuration.

YAML is more commonly used because it is easier to read and maintain.

**Interview Tip:**

YAML is the standard choice in most Docker Compose projects.

## 55. How Do You Ensure One Service Starts Before Another in Docker Compose?

Use the `depends_on` property.

Example:

```yaml
services:
  backend:
    image: node:24
    depends_on:
      - database

  database:
    image: postgres
```

Here, Compose starts the database service before the backend service.

**Important:**

`depends_on` controls startup ordering, but it does not automatically guarantee that the database is ready to accept connections.

For readiness, configure a health check and use the appropriate dependency condition.

**Use Case:**

A backend service depends on PostgreSQL, so we want the database service to start first.

## 56. How Do You Scale Docker Containers Horizontally?

Horizontal scaling means increasing the number of application instances instead of increasing the resources of a single instance.

For example, instead of running one backend container, we can run three instances.

With Docker Compose:

```bash
docker compose up -d --scale web=3
```

This creates three instances of the `web` service.

**Use Case:**

When application traffic increases, multiple backend instances can help handle more requests.

**Important:**

The application must support multiple instances, and traffic distribution must be configured appropriately.

---

# 11. Docker Swarm and Kubernetes

## 57. What Is Docker Swarm?

Docker Swarm is Docker's native container orchestration and clustering solution.

It allows multiple Docker hosts to work together as a cluster.

Important features:
- Service management
- Horizontal scaling
- Load balancing
- Service discovery
- High availability

**Example:**

An organization can run a backend service across multiple Docker nodes using Docker Swarm.

**Use Case:**

Managing containerized applications across multiple servers without manually controlling each container.

## 58. Difference Between Docker Swarm and Kubernetes

Both are container orchestration platforms.

They help manage containerized applications across multiple machines.

### Docker Swarm

- Native Docker orchestration solution.
- Easier to configure and manage.
- Integrates with Docker CLI.
- Suitable for simpler clustering requirements.

### Kubernetes

- Open-source container orchestration platform.
- Provides advanced deployment and scaling capabilities.
- Supports self-healing.
- Supports rolling updates.
- Provides service discovery and load balancing.
- Suitable for complex and large-scale deployments.

### Comparison

| Docker Swarm | Kubernetes |
|---|---|
| Simpler setup | More complex setup |
| Easier learning curve | Steeper learning curve |
| Native Docker clustering | Independent orchestration platform |
| Basic orchestration features | Advanced orchestration features |
| Suitable for simpler deployments | Suitable for complex deployments |

**Interview Tip:**

Docker is used to build and run containers. Kubernetes is used to orchestrate and manage containerized applications across a cluster.

Docker Swarm is another orchestration option.

## 59. How Does Service Discovery Work in Docker Swarm?

Docker Swarm provides an internal DNS service for service discovery.

Each service gets a DNS name.

Other services in the same network can communicate using that service name.

**Example:**

Suppose a Swarm application contains:

- backend
- database
- redis

The backend can connect to the database using its service name:

```text
database:5432
```

**Advantage:**

We do not need to manually maintain the IP addresses of individual service containers.

---

# 12. Docker Health Checks and Security

## 60. What Is the Purpose of HEALTHCHECK?

The HEALTHCHECK instruction checks whether an application inside a container is working correctly.

A container can be running even when its application is not functioning properly.

A health check helps detect this difference.

Example:

```dockerfile
HEALTHCHECK \
  --interval=30s \
  --timeout=10s \
  --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

### Important Options

| Option | Meaning |
|---|---|
| interval | Time between health checks |
| timeout | Maximum time allowed for a check |
| retries | Number of consecutive failures before unhealthy status |
| CMD | Command executed for the health check |

**Use Case:**

A backend process may still be running even though its database connection is broken.

A health endpoint can help identify this condition.

**Important:**

Docker marks the container as unhealthy when health checks repeatedly fail. Health status alone does not automatically restart a standalone container.

## 61. What Are Docker Secrets?

Docker secrets are used to securely manage sensitive information in Docker Swarm services.

Examples:
- Database passwords
- API tokens
- Private keys

Secrets are encrypted during storage and transmission within the Swarm environment and are made available only to authorized services.

Example:

```bash
docker secret create db_password password.txt
```

**Why are secrets important?**

Passwords and API keys should not be hardcoded into Dockerfiles or application images.

**Use Case:**

A backend service needs a database password to connect to PostgreSQL. Instead of storing the password directly in the image, it can use a secret.

## 62. Best Practices for Securing Docker Containers in Production

Important security practices:

### 1. Run Containers as Non-Root Users

Avoid running applications as root unless required.

Dockerfile example:

```dockerfile
USER appuser
```

### 2. Use a Read-Only Root Filesystem

```bash
docker run --read-only nginx
```

This prevents normal writes to the container's root filesystem.

### 3. Drop Unnecessary Linux Capabilities

Example:

```bash
docker run \
  --cap-drop ALL \
  nginx
```

Only grant the capabilities the application actually needs.

### 4. Never Hardcode Secrets

Avoid storing passwords and API keys directly in Dockerfiles or images.

Use Docker Secrets or a dedicated secrets manager.

### 5. Scan Images for Vulnerabilities

Use tools such as:
- Trivy
- Docker Scout

Run vulnerability scans as part of CI/CD.

### 6. Use Minimal Base Images

Smaller images generally contain fewer unnecessary packages.

### 7. Avoid the Latest Tag in Production

Instead of:

```dockerfile
FROM node:latest
```

Prefer a specific version:

```dockerfile
FROM node:24
```

For stricter reproducibility, pin the exact image digest.

**Use Case:**

Before deploying a backend image to production, scan it for vulnerabilities and ensure it runs with the minimum required privileges.

---

# 13. Advanced Docker Concepts

## 63. What Is the Purpose of docker checkpoint?

Docker checkpointing creates a snapshot of a container's state so it can potentially be restored later.

It can capture information such as:
- Process state
- Memory state
- Filesystem-related state

Example:

```bash
docker checkpoint create my_container checkpoint_name
```

**Use Case:**

Experimental scenarios involving debugging or container state restoration.

**Important:**

Checkpointing has runtime and platform requirements. It is not a general-purpose live migration solution for every Docker container.

## 64. Can Docker Be Used for CI/CD?

Yes.

Docker is widely used in Continuous Integration and Continuous Deployment pipelines.

### Continuous Integration (CI)

When developers push code:
1. CI tool checks out the source code.
2. Docker builds an image.
3. Automated tests run.
4. The image is scanned for vulnerabilities.

### Continuous Deployment (CD)

After successful testing:
1. The image is pushed to a registry.
2. The deployment environment pulls the image.
3. The application is deployed.
4. Monitoring checks application health.

**Common CI/CD Tools:**
- Jenkins
- GitHub Actions
- GitLab CI/CD

**Example Workflow:**

```text
Developer Pushes Code
        |
        v
CI Pipeline Starts
        |
        v
Docker Image Build
        |
        v
Automated Testing
        |
        v
Image Security Scan
        |
        v
Push Image to Registry
        |
        v
Deploy Application
```

**Use Case:**

A backend application is automatically built, tested, and deployed whenever approved code changes are merged.

## 65. Is It a Good Practice to Run Stateful Applications on Docker?

Yes, stateful applications can run in Docker, but persistent storage must be handled carefully.

### Stateless Application

A stateless application does not depend on locally stored container data between requests.

Example:
- Backend API server
- Web application server

### Stateful Application

A stateful application stores data that must survive restarts.

Example:
- PostgreSQL
- MySQL
- MongoDB

**Important:**

Database files should be stored in Docker volumes or other persistent storage, not only in the container's writable layer.

**Use Case:**

Running PostgreSQL inside Docker with a persistent volume.

## 66. How Do You Update a Docker Container Without Losing Data?

Important data should be stored outside the container's writable layer.

Use:
- Docker volumes
- Bind mounts

### Example

Run PostgreSQL with a persistent volume:

```bash
docker run -d \
  --name postgres \
  -v postgres_data:/var/lib/postgresql/data \
  postgres
```

When updating the application:

1. Build a new image.
2. Stop and remove the old container.
3. Create a new container from the updated image.
4. Attach the same persistent volume.

**Important:**

The volume must be preserved and mounted at the correct data directory.

**Use Case:**

Updating a database container while keeping the existing database files.

## 67. Difference Between Docker Community Edition (CE) and Enterprise Edition (EE)

The original material distinguishes these editions as follows.

### Docker Community Edition (CE)

- Free and open-source.
- Designed for developers and small teams.
- Community-based support.
- Useful for development and testing.

### Docker Enterprise Edition (EE)

- Commercial enterprise offering.
- Provides enterprise-oriented management and support.
- Designed for organizational requirements.
- Historically associated with enterprise container management.

**Interview Tip:**

This is a historical product distinction. Docker's commercial product offerings have evolved, so check current product naming if discussing it in a present-day interview.

## 68. How Many Containers Can Run on a Server With 16 GB RAM and a Quad-Core CPU?

The number of containers depends on several factors:

- Available RAM
- CPU capacity
- Memory usage per container
- CPU usage per container
- Application workload
- Network and disk I/O
- Operating system overhead

**Example:**

Suppose a server has 16 GB RAM and each container uses approximately 512 MB.

A simple theoretical calculation:

```text
16 GB = 16,384 MB

16,384 / 512 = 32 containers
```

However, the server also needs memory for:
- Operating system
- Docker Engine
- Monitoring tools
- Other processes

Therefore, the actual safe number may be lower.

**Important Interview Point:**

There is no fixed number of containers supported by a machine. It depends on the workload and resource requirements.

## 69. How Do You Monitor Docker in Production?

Docker monitoring generally involves multiple tools.

### 1. Docker Stats

```bash
docker stats
```

Displays live resource usage, such as:
- CPU
- Memory
- Network I/O
- Block I/O

### 2. cAdvisor

Collects container resource usage and performance information.

### 3. Prometheus

Collects and stores metrics for monitoring.

### 4. Grafana

Creates dashboards and visualizes monitoring data.

### 5. Centralized Logging

Tools such as:
- ELK Stack
- Splunk

Help collect and search logs from multiple containers.

### 6. Orchestration-Level Monitoring

Kubernetes and Docker Swarm provide additional workload and service-level visibility.

**Example Monitoring Architecture:**

```text
Docker Containers
       |
       v
   cAdvisor
       |
       v
  Prometheus
       |
       v
    Grafana
```

**Use Case:**

If a backend container suddenly starts consuming excessive memory, monitoring tools help identify the issue before it affects the complete application.

## 70. How Does Load Balancing Work Across Containers and Hosts?

Load balancing distributes incoming traffic across multiple application instances.

For example, instead of sending every request to one backend container, traffic can be distributed across three backend instances.

### Benefits

- Better scalability
- Improved availability
- Reduced load on individual instances
- Better fault tolerance

### Example

```text
           Incoming Requests
                   |
                   v
             Load Balancer
                   |
          ---------------------
          |         |         |
          v         v         v
       Backend1 Backend2 Backend3
```

Docker Swarm and Kubernetes provide service-level networking and load-balancing capabilities.

**Use Case:**

When application traffic increases, multiple backend instances can handle requests instead of depending on a single container.

## 71. How Do You Perform Live Migration of Docker Containers Between Hosts?

Moving a container between hosts is generally handled through orchestration and workload rescheduling.

Orchestration tools can:
- Schedule workloads on available nodes.
- Replace failed instances.
- Drain nodes before maintenance.
- Start workloads on other nodes.

### Kubernetes Example

```bash
kubectl drain <node-name>
```

This marks a node unschedulable and evicts eligible workloads according to Kubernetes rules.

After maintenance:

```bash
kubectl uncordon <node-name>
```

This makes the node schedulable again.

### Docker Swarm

Docker Swarm can reschedule service tasks when nodes become unavailable or when service updates are performed.

**Important Interview Point:**

Rescheduling a container is not the same as true live migration.

A normal container redeployment may involve starting a replacement container rather than transferring the running process and its memory state without interruption.

**Use Case:**

When a server needs maintenance, workloads can be moved or recreated on other available nodes through an orchestration platform.

---

# 14. Important Docker Commands – Quick Revision

## Image Commands

```bash
docker images
docker pull nginx
docker build -t myapp .
docker push username/myapp
docker save -o image.tar myapp
docker load -i image.tar
docker rmi myapp
```

## Container Commands

```bash
docker run -d nginx
docker ps
docker ps -a
docker start container_name
docker stop container_name
docker restart container_name
docker kill container_name
docker rm container_name
docker exec -it container_name bash
docker logs container_name
docker inspect container_name
docker stats
```

## Volume Commands

```bash
docker volume ls
docker volume create myvolume
docker volume inspect myvolume
docker volume rm myvolume
```

## Network Commands

```bash
docker network ls
docker network create mynetwork
docker network inspect mynetwork
docker network connect mynetwork container_name
docker network disconnect mynetwork container_name
docker network rm mynetwork
```

## Docker Compose Commands

```bash
docker compose up -d
docker compose down
docker compose ps
docker compose logs
docker compose restart
docker compose build
```

## Cleanup Commands

```bash
docker container prune
docker image prune
docker volume prune
docker network prune
docker system prune
```

---

# 15. Important Docker Interview Comparisons

| Topic | Main Difference |
|---|---|
| Image vs Container | Template vs instance |
| Docker vs VM | Shared host kernel vs separate guest OS |
| CMD vs ENTRYPOINT | Default command/arguments vs main executable |
| ARG vs ENV | Build-time variable vs runtime environment variable |
| ADD vs COPY | Additional extraction/URL functionality vs simple copying |
| Dockerfile vs Compose | Build an image vs define and run services |
| docker rm vs docker rmi | Remove container vs remove image |
| docker stop vs docker kill | Graceful termination vs immediate termination |
| docker exec vs docker attach | Start a new process vs connect to the main process |
| Volume vs Bind Mount | Docker-managed storage vs host directory mapping |
| Namespaces vs Cgroups | Isolation vs resource control |
| Docker Swarm vs Kubernetes | Simpler native orchestration vs more extensive orchestration |
| docker save vs docker export | Save an image vs export a container filesystem |

---

# 16. Practical Docker Workflow for a Backend Developer

Suppose we have a backend application using:

- Node.js
- PostgreSQL
- Redis

We can use Docker Compose to run all three services.

### Step 1: Build the Backend Image

```bash
docker build -t backend-app .
```

### Step 2: Start the Application Stack

```bash
docker compose up -d
```

### Step 3: Check Running Containers

```bash
docker ps
```

### Step 4: Check Backend Logs

```bash
docker logs backend
```

### Step 5: Enter the Backend Container

```bash
docker exec -it backend sh
```

### Step 6: Monitor Resources

```bash
docker stats
```

### Step 7: Stop the Application

```bash
docker compose down
```

This workflow is useful in local development, testing, and preparing applications for deployment.

---

# 17. How to Answer Docker Questions in an Interview

For most technical questions, follow this structure:

1. **Definition:** Explain what the concept means.
2. **Working:** Explain how it works.
3. **Example:** Give a simple command or example.
4. **Use Case:** Explain where you would use it.

### Example: What is a Docker Volume?

**Definition:** A Docker volume is Docker-managed persistent storage used by containers.

**Working:** It stores data outside the container's writable layer.

**Example:**

```bash
docker run -d \
  -v postgres_data:/var/lib/postgresql/data \
  postgres
```

**Use Case:** I would use a Docker volume to persist PostgreSQL data even if the database container is removed and recreated.

---

**Preparation Strategy:** Understand Docker images, containers, Dockerfiles, volumes, networking, Compose, and container lifecycle first. Then focus on image optimization, security, monitoring, and orchestration. Be ready to explain how you have actually used Docker in your own backend projects.
