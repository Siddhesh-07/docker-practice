Docker Interview Preparation -- Complete Guide for 2 YOE DevOps Engineer
A practical Docker preparation guide for DevOps interviews targeting approximately 1--2 years of experience. The goal is not just to memorize definitions, but to understand Docker internals, write Dockerfiles, build and run containers, troubleshoot production-like issues, and explain Docker's role in CI/CD and AWS deployments.
Table of Contents
Complete Docker syllabus
Docker fundamentals
Virtual machines vs containers
Docker architecture
Docker Engine vs Docker Desktop
Container isolation
Images and containers
Important Docker commands
Dockerfile
Docker image layers and caching
Multi-stage builds and optimization
Docker networking
Volumes and storage
Docker Compose
Docker security
Troubleshooting scenarios
Registries and AWS ECR
Resource management
Logging and monitoring
Docker Swarm and Kubernetes
Docker in CI/CD
Hands-on assignments
Interview question bank
Seven-day preparation plan
Mock interview practice


1. Complete Docker syllabus
#   Topic                                     Priority
1    Docker fundamentals and architecture      Critical 2    Docker images and containers              Critical 3    Dockerfile and its instructions           Critical 4    Build context, image layers and caching   Critical 5    Docker networking                         Critical 6    Docker volumes and storage                Critical 7    Docker Compose                            Critical 8    Multi-stage builds and optimization       Critical 9    Docker security and best practices        High 10   Troubleshooting and debugging             Critical 11   Docker registries and ECR                 High 12   Resource management                       High 13   Logging and monitoring                    High 14   Docker Swarm and orchestration basics     Medium 15   Docker with Jenkins and GitHub Actions    Critical 16   Docker with AWS ECS and Kubernetes        Critical
2. Docker fundamentals
What is Docker?
Docker is a containerization platform that allows developers to package an application along with its dependencies, libraries and configuration into a standardized unit called a container.
A container provides a consistent environment to run applications across different systems.
Why do we need Docker?
Imagine an application developed on a laptop with:
Python 3.11
Flask 3.0
Redis dependency
A particular Linux environment
It works on the developer's laptop but fails on a server because the server has a different Python version or different dependencies.
This is commonly described as the "it works on my machine" problem.
Docker helps solve this by packaging the application and its required dependencies into an image.
Interview-ready answer
Docker is a containerization platform that helps us package applications along with their dependencies into lightweight, portable containers. It provides consistency across development, testing and production environments and simplifies application deployment and scaling.
3. Virtual machines vs containers
Virtual Machines                Containers
Hardware virtualization         OS-level virtualization Each VM runs its own guest OS   Containers share the host kernel Generally heavier               Generally lightweight Usually slower startup          Usually faster startup More resource overhead          Less resource overhead Managed by a hypervisor         Run using a container runtime
Important: Containers are isolated processes, not miniature virtual machines. On Linux, they use kernel features such as namespaces and cgroups.
4. Docker architecture
Docker follows a client-server architecture.
Main components
1. Docker Client
Interface through which users interact with Docker.
Accepts commands such as docker build, docker run and docker pull.
Communicates with the Docker daemon through an API.
2. Docker Daemon (dockerd)
Runs in the background.
Manages Docker objects such as images, containers, networks and volumes.
Listens for API requests.
3. Docker Images
Read-only templates used to create containers.
Contain application code, dependencies and filesystem layers.
4. Docker Registry
Stores and distributes Docker images.
Docker Hub is a public registry.
AWS ECR is an example of a private registry.
What happens when you execute docker run nginx?
The Docker client receives the command.
The client sends an API request to the Docker daemon.
The daemon checks whether the Nginx image exists locally.
If it is unavailable, Docker pulls it from a registry.
Docker creates a writable container layer.
Docker configures the container filesystem, networking and runtime settings.
The container's main process starts.
Remember: An image is a template; a container is a running or stopped instance created from that image.
5. Docker Engine vs Docker Desktop
Docker Engine                       Docker Desktop
Core containerization technology    Desktop application
Commonly used on Linux servers      Used on developer machines
Includes daemon and APIs            Bundles Engine and additional tools
Suitable for server deployments     Provides GUI and development features
Docker Desktop on Windows and macOS typically runs Linux containers inside a lightweight Linux VM because those operating systems do not natively provide the Linux kernel required by Linux containers.
6. How does Docker achieve isolation?
Three important Linux kernel concepts:
Namespaces -- isolation
Namespaces isolate what a container can see.
PID namespace: Process isolation.
NET namespace: Network isolation.
MNT namespace: Mount isolation.
UTS namespace: Hostname isolation.
IPC namespace: Inter-process communication isolation.
USER namespace: User and group ID isolation.
Cgroups -- resource management
Control and limit resources used by containers, including:
CPU usage
Memory usage
Process limits
Union filesystem -- layered storage
Allows Docker images to use multiple filesystem layers. Common implementations include OverlayFS.
Interview question: Are containers completely isolated from the host?
No. Containers share the host kernel. Namespaces provide isolation and cgroups control resource consumption, but containers are not equivalent to virtual machines. Security also depends on capabilities, permissions, seccomp, mandatory access controls and runtime configuration.
7. Docker images and containers
What is a Docker image?
A Docker image is an immutable, read-only template used to create containers.
It can contain:
Base operating system filesystem
Application code
Runtime environment
Dependencies and libraries
Configuration and metadata
docker pull nginx
docker images
What are image layers?
Docker images are built in layers. Instructions that change the image filesystem can create layers.
Example:
FROM python:3.11

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
Conceptually, the image contains:
Python base image.
Working directory and filesystem changes.
Dependency installation.
Application source code.
Container startup configuration.
Why are Docker layers important?
Image caching: Docker can reuse previously built layers when instructions and inputs have not changed.
Faster builds: Unchanged dependency layers can be reused.
Storage optimization: Images can share common layers.
What is the difference between an image and a container?
Image                            Container
Read-only template               Running or stopped instance Immutable filesystem layers      Adds a writable layer Created using a Dockerfile       Created from an image Can create multiple containers   Can be started, stopped and removed
One image can create multiple containers:
docker run -d --name web1 nginx
docker run -d --name web2 nginx
docker run -d --name web3 nginx
All three containers use the same Nginx image.
8. Important Docker commands
Container management
Command                   Purpose
docker ps               List running containers docker ps -a            List all containers docker run nginx        Create and start a container docker run -d nginx     Run in background docker start ID         Start a stopped container docker stop ID          Gracefully stop a container docker restart ID       Restart a container docker kill ID          Forcefully terminate a container docker rm ID            Remove a container docker exec -it ID sh   Access a container shell docker logs ID          View logs docker inspect ID       View detailed information docker stats            View resource usage
Image management
Command                        Purpose
docker images                List images docker pull nginx            Download an image docker build -t myapp .      Build an image docker rmi IMAGE             Remove an image docker tag                   Add another image tag docker push                  Push an image to a registry docker history IMAGE         Show image build history docker image inspect IMAGE   Inspect an image
Cleanup commands
docker container prune
docker image prune
docker volume prune
docker network prune
docker system prune
Warning: Prune commands remove unused Docker resources. Do not run them blindly on production systems.
Important command differences
docker exec vs docker attach
exec: Starts a new process inside an existing container.
attach: Attaches your terminal to the container's main process streams.
docker stop vs docker kill
stop: Sends SIGTERM first, then SIGKILL after the grace period if necessary.
kill: Sends SIGKILL by default.
docker run vs docker start
run: Creates a new container and starts it.
start: Starts an existing stopped container.
docker pause vs docker stop
pause: Freezes container processes.
stop: Terminates the main container process.
9. Dockerfile
What is a Dockerfile?
A Dockerfile is a text file containing instructions that Docker uses to build an image.
Example:
FROM python:3.11

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
Important Dockerfile instructions
Instruction     Purpose
FROM          Specifies the base image RUN           Executes commands during image build CMD           Specifies the default command at container startup ENTRYPOINT    Defines the main executable COPY          Copies files into the image ADD           Copies files and supports additional features WORKDIR       Sets the working directory ENV           Sets environment variables ARG           Defines build-time variables EXPOSE        Documents the application port USER          Sets the runtime user VOLUME        Declares a mount point LABEL         Adds image metadata HEALTHCHECK   Defines a container health check SHELL         Changes the shell used by shell-form instructions ONBUILD       Defines instructions triggered by downstream builds STOPSIGNAL    Configures the signal used to stop the container
RUN vs CMD vs ENTRYPOINT
RUN
Executes during image building.
Filesystem changes become part of the image.
RUN pip install flask
CMD
Specifies the default command when a container starts.
Can be overridden by arguments passed to docker run.
Only the last CMD in a Dockerfile takes effect.
CMD ["python", "app.py"]
ENTRYPOINT
Defines the executable that should run when the container starts.
Runtime arguments are normally passed to it.
ENTRYPOINT ["python"]
If you run:
docker run myimage app.py
The effective command is:
python app.py
CMD and ENTRYPOINT together
FROM ubuntu

ENTRYPOINT ["echo"]

CMD ["Hello World"]
Running:
docker run myimage
Output:
Hello World
Running:
docker run myimage Docker
Output:
Docker
The runtime argument replaces CMD while ENTRYPOINT remains.
Another common pattern:
FROM python:3.11

ENTRYPOINT ["python"]

CMD ["app.py"]
The default command becomes:
python app.py
Shell form vs exec form
Shell form:
CMD python app.py
Exec form:
CMD ["python", "app.py"]
Exec form is generally preferred because it runs the executable directly rather than through a shell. This is important for signal handling and graceful shutdown.
COPY vs ADD
COPY                                ADD
Copies local files and directories  Copies local files and supports additional features
Simple and predictable              Supports remote URLs and automatic local tar extraction
Preferred for ordinary file copying Use when additional functionality is needed
Prefer COPY for ordinary file copying because its behavior is predictable and explicit.
ARG vs ENV
ARG                                 ENV
Build-time variable                 Environment variable
Available during build              Available to subsequent build instructions and containers
Not automatically available at      Available at runtime unless runtime                             overridden
Passed using --build-arg          Can be overridden using -e
Example:
ARG APP_VERSION=1.0
ENV APP_ENV=production
Build:
docker build --build-arg APP_VERSION=2.0 -t myapp .
Run:
docker run -e APP_ENV=development myapp
Security note: Do not use ARG or ENV to protect secrets. Values may be exposed through image metadata, history or container configuration. Use BuildKit secret mounts for build-time secrets and a secret manager or runtime secret injection for application secrets.
EXPOSE vs -p
EXPOSE 5000
This documents that the application listens on port 5000. It does not publish the port.
To publish:
docker run -d -p 8080:5000 myapp
8080 = host port
5000 = container port
Access the application at:
http://localhost:8080
What is .dockerignore?
Similar to .gitignore, it excludes unnecessary files from the Docker build context.
Example:
.git
.env
__pycache__
*.pyc
node_modules
venv
logs
*.log
Why it matters:
Reduces build context size.
Improves build performance.
Prevents unnecessary files from entering the image.
Reduces the chance of accidentally including sensitive files.
What is Docker build context?
The build context is the set of files made available to the builder for a build. In:
docker build -t myapp .
The . specifies the current directory as the build context. .dockerignore excludes matching files from that context.
Interview scenario: Image is unexpectedly large
Check:
Base image size.
Unnecessary packages.
Build tools included in the final image.
node_modules or virtual environments copied from the host.
Logs and temporary files.
.dockerignore configuration.
Whether multi-stage builds can reduce the final image.
10. Docker image layers and caching
Docker can reuse unchanged build layers during subsequent builds.
Consider this Dockerfile:
FROM python:3.11

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt
If any source file changes, the COPY . . layer is invalidated, so dependency installation may need to run again.
A better approach:
FROM python:3.11

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
Now changes to application source code do not necessarily invalidate the dependency installation layer.
Interview-ready answer: Docker layer caching allows Docker to reuse unchanged image layers during subsequent builds, reducing build time and resource consumption.
11. Multi-stage builds and image optimization
What is a multi-stage Docker build?
Multi-stage builds allow multiple FROM instructions in one Dockerfile. They separate the build environment from the final runtime environment.
For example, building a Java application may require Maven, a JDK, source code and build dependencies. The runtime may only need a Java runtime and the generated JAR.
Python multi-stage build example
# Stage 1: Builder
FROM python:3.11 AS builder

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir \
    --prefix=/install \
    -r requirements.txt


# Stage 2: Runtime
FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /install /usr/local

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
How it works
The builder stage starts with a Python base image.
It installs application dependencies.
The runtime stage starts with a clean Python runtime image.
It copies installed dependencies from the builder.
It copies application source code.
It starts the application.
Do multi-stage builds execute in parallel or sequentially?
Stages are defined separately, and dependencies between them determine the build order. BuildKit can execute independent stages in parallel, but a stage that depends on another stage must wait for that dependency.
How do you reduce Docker image size?
Use lightweight base images such as Alpine or slim variants when compatible.
Use multi-stage builds.
Use .dockerignore.
Avoid installing unnecessary packages.
Combine related package installation and cleanup operations.
Use specific image tags rather than blindly using latest.
Remove temporary files and caches.
Copy only necessary application files.
Use BuildKit caching where appropriate.
Example:
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*
Alpine is not always the best choice. Some applications have compatibility issues with musl libc, and a slim Debian-based image may be more appropriate.
12. Docker networking
What is Docker networking?
Docker networking allows containers to communicate with:
Other containers
The host machine
External networks
The internet
Main network drivers
1. Bridge network
Default networking for containers on a typical standalone Linux Docker Engine.
Containers on the same user-defined bridge can communicate.
User-defined bridges support automatic DNS resolution between containers.
Create a network:
docker network create mynetwork
Run containers:
docker run -d \
  --name web \
  --network mynetwork \
  nginx

docker run -it \
  --name app \
  --network mynetwork \
  ubuntu sh
The second container can reach the first using:
curl http://web
2. Host network
The container shares the host's network namespace.
docker run --network host nginx
There is no normal port-mapping isolation in this mode.
3. None network
The container has no external network connectivity through Docker networking.
docker run --network none nginx
Useful when network access is not required.
4. Overlay network
Used for communication across multiple Docker hosts, typically with Docker Swarm.
docker network create \
  --driver overlay \
  myoverlay
5. Macvlan network
Allows containers to appear as separate physical devices on the network with their own MAC addresses. Useful in specialized network integration scenarios.
Bridge vs host networking
Bridge                              Host
Separate network namespace          Shares host network namespace
Port mapping generally needed       No normal port mapping
Provides network isolation          Less network isolation
Common for standalone containers    Used for specific network requirements
Important networking commands
docker network ls
docker network inspect bridge
docker network create mynetwork
docker network connect mynetwork container1
docker network disconnect mynetwork container1
docker network rm mynetwork
Scenario: Two containers cannot communicate
Troubleshooting approach:
Step 1: Check whether both containers are running.
docker ps
Step 2: Check their network configuration.
docker inspect container1
docker inspect container2
Step 3: Check network membership.
docker network ls
docker network inspect mynetwork
Step 4: Test connectivity.
docker exec -it container1 sh
Then:
curl http://container2:8080
Step 5: Check application configuration.
Is the application listening on 0.0.0.0 rather than only 127.0.0.1?
Is it listening on the expected port?
Is a firewall blocking traffic?
Is DNS resolution working?
Is the destination service healthy?
Ping may fail even when application communication works because ICMP may be unavailable. Test the actual service port too.
13. Docker volumes and storage
Why do we need Docker volumes?
Containers are disposable. If a container is removed, its writable layer is removed.
If a database stores data only in its
