# Development, Docker, MySQL & Kubernetes Command Reference

A GitHub-safe command reference for Java/Spring Boot development, Git,
Docker, MySQL, Minikube, Kubernetes, Linux networking, firewall
management, and deployment troubleshooting.

> **Security note:** This README intentionally uses placeholders.
> Replace them locally before running commands. Never commit real
> passwords, tokens, private IP addresses, personal usernames,
> production hostnames, or populated `.env` files.

## Table of contents

-   [1. Placeholder conventions](#1-placeholder-conventions)
-   [2. Placeholder discovery (find your actual values)](#2-placeholder-discovery-find-your-actual-values)
-   [3. Java and Maven](#3-java-and-maven)
-   [4. Git and GitHub](#4-git-and-github)
-   [5. Docker basics and troubleshooting](#5-docker-basics-and-troubleshooting)
-   [6. Docker networks](#6-docker-networks)
-   [7. MySQL administration](#7-mysql-administration)
-   [8. MySQL databases and users](#8-mysql-databases-and-users)
-   [9. Spring Boot configuration and execution](#9-spring-boot-configuration-and-execution)
-   [10. Dockerized Spring Boot environments](#10-dockerized-spring-boot-environments)
-   [11. Docker Hub](#11-docker-hub)
-   [12. Minikube](#12-minikube)
-   [13. Kubernetes resources](#13-kubernetes-resources)
-   [14. Kubernetes rollout and scaling](#14-kubernetes-rollout-and-scaling)
-   [15. Kubernetes networking and testing](#15-kubernetes-networking-and-testing)
-   [16. Kubernetes cleanup](#16-kubernetes-cleanup)
-   [17. Linux services and logs](#17-linux-services-and-logs)
-   [18. Linux networking diagnostics](#18-linux-networking-diagnostics)
-   [19. UFW firewall](#19-ufw-firewall)
-   [20. Application testing with curl](#20-application-testing-with-curl)
-   [21. GitHub-safe configuration](#21-github-safe-configuration)
-   [22. Suggested execution workflow](#22-suggested-execution-workflow)
-   [23. Important safety reminders](#23-important-safety-reminders)


## 1. Placeholder conventions

| Placeholder | Meaning |
|---|---|
| `<PROJECT_DIR>` | Local project directory |
| `<FILE_PATH>` | File path relative to the repository |
| `<HOST>` / `<HOSTNAME>` | Hostname or IP address used for a connection |
| `<PORT>` / `<HOST_PORT>` | Port on the machine running the command |
| `<CONTAINER_PORT>` | Port exposed inside a container |
| `<SERVICE_PORT>` | Kubernetes Service port |
| `<TARGET_PORT>` | Port targeted by a Kubernetes Service |
| `<NODE_PORT>` | Kubernetes NodePort assigned to a Service |
| `<CONTAINER_NAME>` / `<MYSQL_CONTAINER>` | Docker container name |
| `<IMAGE_NAME>` / `<TAG>` | Local image name and tag |
| `<DOCKERHUB_USERNAME>` | Docker Hub account name |
| `<MYSQL_ROOT_PASSWORD>` | MySQL root password supplied securely |
| `<DB_NAME>` | Database/schema name |
| `<DB_USER>` | MySQL application user |
| `<DB_PASSWORD>` | MySQL application password |
| `<DB_HOST_PATTERN>` | MySQL account host part, such as a narrowly scoped client address/pattern |
| `<DOCKER_NETWORK>` | Docker network name |
| `<DOCKER_SUBNET>` | Docker network CIDR |
| `<LAN_SUBNET>` | Trusted LAN CIDR |
| `<NETWORK_INTERFACE>` | Linux network interface name |
| `<MINIKUBE_IP>` | Minikube node IP address |
| `<NAMESPACE>` | Kubernetes namespace |
| `<DEPLOYMENT>` | Kubernetes Deployment name |
| `<SERVICE>` | Kubernetes Service name |
| `<POD_NAME>` | Kubernetes Pod name |
| `<SECRET_NAME>` | Kubernetes Secret name |
| `<LOCAL_PORT>` / `<REMOTE_PORT>` | Local and destination ports |
| `<APPLICATION_JAR>` | Packaged Spring Boot JAR path |
| `<API_PATH>` | Application API route |
| `<REPOSITORY_URL>` | Git remote URL |

The angle-bracket values are placeholders, not literal values. Replace
them before execution.

## 2. Placeholder discovery (find your actual values)

Use this section before running the commands in the rest of the README.
The commands below help you discover the values represented by the
placeholders. Run them on the machine or in the environment where the
application is deployed. Copy only the value you need into your **local**
notes or command; do not replace placeholders in this public README with
private values.

> **Privacy reminder:** Some commands display usernames, hostnames, IP
> addresses, network details, database names, image names, or application
> paths. Their output is for local use. Do not publish screenshots or raw
> output containing private infrastructure details.

### Linux and project values

```bash
# Print the absolute path of the current directory; use it for <PROJECT_DIR>.
pwd
# Print the current Linux username; keep it out of public documentation if private.
whoami
# Print the machine hostname; use it only where a host name is required.
hostname
# Show the Linux distribution and version for environment documentation.
cat /etc/os-release
# Show the current date/time and timezone when recording environment details.
timedatectl
```

### Network interface, LAN address, subnet, and gateway

```bash
# List interfaces and their assigned addresses; identify the active LAN interface.
ip -br addr
# Show IPv4 addresses with prefix lengths; the prefix helps identify the subnet.
ip -o -f inet addr show
# Show the routing table and default gateway used by the machine.
ip route
# Show the source address and interface Linux would use to reach an external IP.
ip route get 1.1.1.1
# Print host IP addresses in a compact form; inspect locally before using one.
hostname -I
# Show listening TCP/UDP ports and the processes that own them.
sudo ss -tulpn
```

Use the address and prefix from `ip -o -f inet addr show` to identify
`<LAN_SUBNET>` (for example, a prefix such as `/24` is part of the CIDR
notation). Do not assume every address shown by `hostname -I` is your
LAN address; VPN, container, and virtual-machine interfaces may also
appear. The interface name is the value for `<NETWORK_INTERFACE>`.

If `ipcalc` is installed, it can calculate the network address from an
IP/prefix pair:

```bash
# Calculate the network address and usable range from an IP/prefix pair.
ipcalc <IP_ADDRESS>/<PREFIX_LENGTH>
```

### Docker values

```bash
# List running containers and their names, images, and published ports.
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
# Include stopped containers when looking for an existing container name.
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
# List locally available image names and tags.
docker image ls
# List Docker network names and IDs.
docker network ls
# Inspect a network to find its subnet, gateway, and connected containers.
docker network inspect <DOCKER_NETWORK>
# Print the selected container's configured network names and IP addresses.
docker inspect -f '{{range $name, $network := .NetworkSettings.Networks}}{{$name}}: {{$network.IPAddress}}{{println}}{{end}}' <CONTAINER_NAME>
# Print the selected container's published host-to-container port mappings.
docker port <CONTAINER_NAME>
# Print the Docker daemon's storage and runtime information.
docker info
```

Use the container name shown by `docker ps` for `<CONTAINER_NAME>`.
Use the network name shown by `docker network ls` for
`<DOCKER_NETWORK>`. The `docker network inspect` output contains the
network subnet (`<DOCKER_SUBNET>`) and gateway. For a published port,
read the host-side and container-side ports from `docker port` or the
`PORTS` column of `docker ps`; do not confuse the two.

### MySQL values (run inside the MySQL client)

First open the MySQL client without putting a password in the command:

```bash
# Open a MySQL client inside the selected container; enter the password at the prompt.
docker exec -it <MYSQL_CONTAINER> mysql -u <DB_USER> -p
```

Then run these SQL statements:

```sql
-- Show the database selected by this connection, if one is selected.
SELECT DATABASE();
-- List databases visible to the account used for this connection.
SHOW DATABASES;
-- Show the MySQL server port configured inside the server.
SHOW VARIABLES LIKE 'port';
-- Show the server version for compatibility checks.
SELECT VERSION();
-- Show the account identity and client host used for this connection.
SELECT USER(), CURRENT_USER();
-- Display grants for the account that authenticated this session.
SHOW GRANTS FOR CURRENT_USER();
-- List MySQL account names and allowed client hosts (requires account-inspection privileges).
SELECT User, Host FROM mysql.user;
```

Use the database name returned by `SELECT DATABASE()` after selecting
one with `USE <DB_NAME>;`, or choose the intended schema from
`SHOW DATABASES`. The MySQL server's internal port is commonly `3306`,
but the host-published port may be different; check `docker port` on the
host. Never use a password query or paste credentials into the README.

### Minikube and Kubernetes values

```bash
# Print the Minikube node IP; use it for <MINIKUBE_IP> when appropriate.
minikube ip
# Show whether the Minikube cluster and its components are running.
minikube status
# Show all configured Kubernetes contexts.
kubectl config get-contexts
# Show the current context selected by kubectl.
kubectl config current-context
# Show nodes and their IP addresses.
kubectl get nodes -o wide
# List namespaces available in the current cluster.
kubectl get namespaces
# List Deployments in the current namespace.
kubectl get deployments
# List Services and their ClusterIP/port/NodePort details.
kubectl get services
# List Pods with their node and IP details.
kubectl get pods -o wide
# List Services, Deployments, and Pods in a selected namespace.
kubectl get all -n <NAMESPACE>
# Display the Service ports, targetPorts, and NodePorts in YAML form.
kubectl get service <SERVICE> -n <NAMESPACE> -o yaml
# Display the Deployment name and container image names.
kubectl get deployment <DEPLOYMENT> -n <NAMESPACE> -o jsonpath='{.metadata.name}{"\n"}{range .spec.template.spec.containers[*]}{.name}{"\t"}{.image}{"\n"}{end}'
```

Use the exact names returned by Kubernetes for `<NAMESPACE>`,
`<DEPLOYMENT>`, `<SERVICE>`, and `<POD_NAME>`. In a Service manifest,
`port` is the Service port, `targetPort` is the destination port on the
Pod, and `nodePort` is the externally exposed NodePort when configured.
Do not assume they are the same number.

If you use Minikube's bundled kubectl instead of a separately installed
`kubectl`, run the equivalent commands as `minikube kubectl -- <COMMAND>`.

### Spring Boot application values

Run these commands from the project root. They inspect configuration
keys and source declarations; review output locally because project
files may contain sensitive values.

```bash
# Show the Maven project coordinates and artifact metadata from pom.xml.
grep -nE '<groupId>|<artifactId>|<version>' pom.xml
# Find configured server ports in YAML or properties files without searching datasource credentials.
grep -RInE '^[[:space:]]*server\.port[[:space:]]*[:=]' src/main/resources --include='*.yml' --include='*.yaml' --include='*.properties'
# Find configured Spring profile names in resource filenames.
find src/main/resources -maxdepth 1 -type f \( -name 'application*.yml' -o -name 'application*.yaml' -o -name 'application*.properties' \) -printf '%f\n'
# Find controller route annotations to identify API paths in the source code.
grep -RInE '@(RequestMapping|GetMapping|PostMapping|PutMapping|PatchMapping|DeleteMapping)' src/main/java
# Find the packaged application JAR name after a Maven build.
find target -maxdepth 1 -type f -name '*.jar' -printf '%f\n'
```

For `<APPLICATION_JAR>`, use the JAR path under `target/` (excluding
`*.original` when present). For `<API_PATH>`, combine the relevant class
level and method-level request mappings. The application's actual port
may come from `server.port`, an environment variable, or Spring Boot's
default; verify the startup log before testing it.

### Placeholder lookup table

| Placeholder | Where/how to find it |
|---|---|
| `<PROJECT_DIR>` | `pwd` from the project root |
| `<HOST>` / `<HOSTNAME>` | `hostname`, `ip -br addr`, or the host used by the client |
| `<PORT>` | Application configuration and `ss -tulpn` |
| `<HOST_PORT>` / `<CONTAINER_PORT>` | `docker ps` or `docker port <CONTAINER_NAME>` |
| `<NETWORK_INTERFACE>` | `ip -br addr` |
| `<LAN_SUBNET>` | `ip -o -f inet addr show` plus the interface prefix |
| `<DOCKER_SUBNET>` | `docker network inspect <DOCKER_NETWORK>` |
| `<DOCKER_NETWORK>` | `docker network ls` |
| `<CONTAINER_NAME>` / `<MYSQL_CONTAINER>` | `docker ps -a` |
| `<IMAGE_NAME>` / `<TAG>` | `docker image ls` or `docker ps` |
| `<DB_NAME>` | MySQL `SELECT DATABASE()` / `SHOW DATABASES` |
| `<DB_USER>` | Your approved application account; `SELECT USER(), CURRENT_USER()` shows the current login |
| `<DB_PASSWORD>` / `<MYSQL_ROOT_PASSWORD>` | Your local secret store or password manager; never retrieve or publish it from command output |
| `<DB_HOST_PATTERN>` | MySQL account definition and `SHOW GRANTS`; use the narrowest required host |
| `<MINIKUBE_IP>` | `minikube ip` |
| `<NAMESPACE>` | `kubectl get namespaces` |
| `<DEPLOYMENT>` | `kubectl get deployments -n <NAMESPACE>` |
| `<SERVICE>` | `kubectl get services -n <NAMESPACE>` |
| `<POD_NAME>` | `kubectl get pods -n <NAMESPACE>` |
| `<SERVICE_PORT>` / `<TARGET_PORT>` / `<NODE_PORT>` | `kubectl get service <SERVICE> -n <NAMESPACE> -o yaml` |
| `<APPLICATION_JAR>` | `find target -maxdepth 1 -type f -name '*.jar'` |
| `<API_PATH>` | Spring controller mapping annotations in `src/main/java` |
| `<REPOSITORY_URL>` | `git remote -v` (inspect locally before sharing) |


## 3. Java and Maven

### Check installed tools

```bash
# Print the installed Java runtime version.
java -version
# Print the installed Java compiler version.
javac -version
# Print the installed Maven version and Java runtime Maven uses.
mvn -version
```

### Build and test

```bash
# Delete the previous Maven build output in target/.
mvn clean
# Compile and execute the project's tests.
mvn test
# Clean old output, compile the project, run tests, and create the package.
mvn clean package
# Clean, build, test, package, and install the artifact in the local Maven repository.
mvn clean install
# Run the Maven verification lifecycle and configured checks.
mvn verify
```

### Build without running tests

```bash
# Build the application without executing tests; test sources are still compiled.
mvn clean package -DskipTests
```

`-DskipTests` skips test execution but still compiles tests.

To skip test compilation and execution:

```bash
# Build without compiling or executing tests.
mvn clean package -Dmaven.test.skip=true
```

### Run a Spring Boot application

```bash
# Run the Spring Boot application; the second form activates the dev profile.
mvn spring-boot:run
# Run the Spring Boot application; the second form activates the dev profile.
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

### Inspect dependencies

```bash
# Display direct and transitive Maven dependencies.
mvn dependency:tree
```

## 4. Git and GitHub

### Initialize and inspect a repository

```bash
# Initialize a Git repository in the current directory.
git init
# Show staged, unstaged, and untracked file changes.
git status
# List configured Git remotes and their URLs.
git remote -v
# List local branches.
git branch
# Rename the current branch to main.
git branch -M main
```

### Stage and commit

```bash
# Stage all changes under the current directory.
git add .
# Stage the specified file for the next commit.
git add <FILE_PATH>
# Show staged, unstaged, and untracked file changes.
git status
# Create a commit using the staged changes.
git commit -m "Describe the change"
```

### Configure a remote and push

```bash
# Add the remote repository URL under the name origin.
git remote add origin <REPOSITORY_URL>
# List configured Git remotes and their URLs.
git remote -v
# Push the current branch and set its upstream tracking branch.
git push -u origin main
```

If the remote already exists:

```bash
# Change the URL configured for an existing remote.
git remote set-url origin <REPOSITORY_URL>
```

### Pull and push updates

```bash
# Fetch remote commits and replay local commits on top of them.
git pull --rebase origin main
# Push committed local changes to the configured upstream branch.
git push
```

### Inspect history and changes

```bash
# Show the commit history as a compact graph.
git log --oneline --graph --decorate
# Show tracked-file changes that have not been staged.
git diff
# Show changes staged for the next commit.
git diff --staged
# Display details and changed-file summary for a commit.
git show --stat
```

### Branch operations

```bash
# Create a new branch and switch to it.
git switch -c <NEW_BRANCH>
# Switch to the named local branch.
git switch main
# List local branches.
git branch
# Delete the named local branch; Git prevents deletion if it is not safely merged.
git branch -d <BRANCH_NAME>
# Download remote branch and tag updates without merging them.
git fetch --all --prune
```

### Stop tracking a file without deleting the local copy

```bash
# Stop tracking the file in Git but keep the local file on disk.
git rm --cached <FILE_PATH>
```

If a secret was committed, removing it in a later commit is not enough.
Rotate the exposed credential and clean the repository history where
appropriate.

## 5. Docker basics and troubleshooting

### Check Docker

```bash
# Print the installed Docker CLI version.
docker --version
# Show Docker daemon configuration and system information.
docker info
# List currently running containers.
docker ps
# List all containers, including stopped containers.
docker ps -a
# List images stored locally.
docker images
```

### Build an image

```bash
# Build an image using the Dockerfile in the current directory.
docker build -t <IMAGE_NAME>:<TAG> .
```

### Run and inspect containers

```bash
# Create and start a container using the supplied image and options.
docker run -d --name <CONTAINER_NAME> <IMAGE_NAME>:<TAG>
# List currently running containers.
docker ps
# List all containers, including stopped containers.
docker ps -a
# Display detailed configuration, state, mounts, networks, and other metadata.
docker inspect <CONTAINER_NAME>
# Print the container's existing logs.
docker logs <CONTAINER_NAME>
# Stream new log lines from the container.
docker logs -f <CONTAINER_NAME>
# Display live CPU, memory, network, and disk-I/O usage.
docker stats
# List processes running inside the container.
docker top <CONTAINER_NAME>
# Show published host-to-container port mappings.
docker port <CONTAINER_NAME>
```

### Execute commands inside a container

```bash
# Run a shell or command inside an already-running container.
docker exec -it <CONTAINER_NAME> sh
# Run a shell or command inside an already-running container.
docker exec -it <CONTAINER_NAME> bash
```

Use the shell that exists in the image; minimal images may not include
Bash.

### Container lifecycle

```bash
# Start an existing stopped container.
docker start <CONTAINER_NAME>
# Gracefully stop a running container.
docker stop <CONTAINER_NAME>
# Restart the named container.
docker restart <CONTAINER_NAME>
# Remove the named container; its writable container layer is deleted.
docker rm <CONTAINER_NAME>
```

### Copy files

```bash
# Copy a file or directory between the host and a container.
docker cp <CONTAINER_NAME>:/path/in/container ./local-copy
# Copy a file or directory between the host and a container.
docker cp ./local-file <CONTAINER_NAME>:/path/in/container
```

### Resource and cleanup commands

```bash
# Show how much disk space Docker objects are using.
docker system df
# Remove all stopped containers after confirmation.
docker container prune
# Remove dangling or unused images according to Docker's prune rules.
docker image prune
# Remove Docker networks that are not used by containers.
docker network prune
```

> **Caution:** Prune commands remove unused Docker resources. Review
> what will be removed before confirming. Avoid
> `docker system prune -a --volumes` unless you fully understand the
> data-loss implications.

## 6. Docker networks

### List and inspect networks

```bash
# List Docker networks.
docker network ls
# Show network configuration and connected containers.
docker network inspect <DOCKER_NETWORK>
```

### Create and connect a network

```bash
# Create a user-defined Docker network.
docker network create <DOCKER_NETWORK>
# Connect an existing container to an additional Docker network.
docker network connect <DOCKER_NETWORK> <CONTAINER_NAME>
```

### Disconnect a container

```bash
# Disconnect a container from the specified Docker network.
docker network disconnect <DOCKER_NETWORK> <CONTAINER_NAME>
```

Only disconnect a container when you are sure no application depends on
that network.

### Check container network details

```bash
# Display detailed configuration, state, mounts, networks, and other metadata.
docker inspect -f '{{json .NetworkSettings.Networks}}' <CONTAINER_NAME>
```

## 7. MySQL administration

### Open a MySQL shell in a container

```bash
# Run a shell or command inside an already-running container.
docker exec -it <MYSQL_CONTAINER> mysql -u root -p
```

Enter the password at the prompt. Do not place real passwords directly
in shell history or README commands.

### Inspect MySQL container health

```bash
# List currently running containers.
docker ps --filter name=<MYSQL_CONTAINER>
# Print the container's existing logs.
docker logs <MYSQL_CONTAINER>
# Display detailed configuration, state, mounts, networks, and other metadata.
docker inspect <MYSQL_CONTAINER>
# Show published host-to-container port mappings.
docker port <MYSQL_CONTAINER>
```

### Useful SQL inspection commands

```sql
-- Display the MySQL server version.
SELECT VERSION();
-- Display the database selected in this session.
SELECT DATABASE();
-- Compare the login identity with the MySQL account used for permission checks.
SELECT USER(), CURRENT_USER();
-- Display the MySQL server hostname.
SELECT @@hostname;
-- List databases visible to the current MySQL account.
SHOW DATABASES;
-- List active MySQL connections and running statements.
SHOW PROCESSLIST;
-- Display the configured MySQL server port.
SHOW VARIABLES LIKE 'port';
```

### Inspect schema objects

```sql
-- Select the database for the following SQL statements.
USE <DB_NAME>;
-- List tables in the selected database.
SHOW TABLES;
-- Show the selected table's columns and data types.
DESCRIBE <TABLE_NAME>;
-- Display the CREATE TABLE definition.
SHOW CREATE TABLE <TABLE_NAME>;
```

### Inspect grants

```sql
-- Display privileges granted to the specified MySQL account.
SHOW GRANTS FOR '<DB_USER>'@'<DB_HOST_PATTERN>';
```

`CURRENT_USER()` identifies the MySQL account that authenticated the
session; `USER()` shows the presented login and client host.

## 8. MySQL databases and users

### Create separate environment databases

```sql
-- Create a database for the selected application environment.
CREATE DATABASE <APP>_dev;
-- Create a database for the selected application environment.
CREATE DATABASE <APP>_qa;
-- Create a database for the selected application environment.
CREATE DATABASE <APP>_prod;
```

### Create an application user

```sql
-- Create a MySQL login restricted to the specified client host pattern.
CREATE USER '<DB_USER>'@'<DB_HOST_PATTERN>'
-- Execute this MySQL statement.
IDENTIFIED BY '<DB_PASSWORD>';
```

Choose the host part carefully. Prefer the narrowest host pattern that
matches the actual connection source. Avoid using `'%'` unless broad
access is intentionally required and protected by other controls.

### Grant application permissions

Example permissions for an application that must read and modify data
and apply schema changes:

```sql
-- Grant only the listed privileges on the specified database.
GRANT SELECT, INSERT, UPDATE, DELETE,
      -- Execute this MySQL statement.
      CREATE, DROP, REFERENCES, INDEX, ALTER
-- Execute this MySQL statement.
ON <DB_NAME>.*
-- Execute this MySQL statement.
TO '<DB_USER>'@'<DB_HOST_PATTERN>';
```

For a runtime-only account, grant only the operations the application
needs. Do not give an application account global privileges or
`GRANT OPTION` without a specific requirement.

### Apply changed grants and verify

```sql
-- Reload grant tables; normally unnecessary after CREATE USER or GRANT.
FLUSH PRIVILEGES;
-- Display privileges granted to the specified MySQL account.
SHOW GRANTS FOR '<DB_USER>'@'<DB_HOST_PATTERN>';
```

`FLUSH PRIVILEGES` is generally unnecessary after `CREATE USER` or
`GRANT`, but is included here as a familiar administrative command.

### Change a password

```sql
-- Change the password for the specified MySQL account.
ALTER USER '<DB_USER>'@'<DB_HOST_PATTERN>'
-- Execute this MySQL statement.
IDENTIFIED BY '<NEW_DB_PASSWORD>';
```

### Remove an account

```sql
-- Permanently delete the specified MySQL account.
DROP USER '<DB_USER>'@'<DB_HOST_PATTERN>';
```

> **Caution:** `DROP USER`, `DROP DATABASE`, and `DROP TABLE` are
> destructive. Confirm the target and take a backup first.

## 9. Spring Boot configuration and execution

### Common profile configuration files

Typical examples:

``` text
src/main/resources/
├── application.yaml
├── application-dev.yaml
├── application-docker.yaml
└── application-prod.yaml
```

Keep credentials outside committed configuration files. Use
environment-variable placeholders:

``` yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

### Run with a profile

```bash
# Run the Spring Boot application; the second form activates the dev profile.
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Or run a packaged JAR:

```bash
# Run this command with your own environment-specific values.
java -jar <APPLICATION_JAR>
```

### Supply environment variables for one command

```bash
# Set a Spring datasource environment variable for this process only.
DB_URL='<JDBC_URL>' \
DB_USERNAME='<DB_USER>' \
DB_PASSWORD='<DB_PASSWORD>' \
java -jar <APPLICATION_JAR>
```

Use your operating system's secure secret-management method for real
deployments.

## 10. Dockerized Spring Boot environments

### Build an application image

Run from the directory containing the Dockerfile:

```bash
# Build an image using the Dockerfile in the current directory.
docker build -t <IMAGE_NAME>:<TAG> .
```

### Run an application container

```bash
# Create and start a container using the supplied image and options.
docker run -d \
  --name <CONTAINER_NAME> \
  --network <DOCKER_NETWORK> \
  -p <HOST_PORT>:<CONTAINER_PORT> \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e DB_URL='<JDBC_URL>' \
  -e DB_USERNAME='<DB_USER>' \
  -e DB_PASSWORD='<DB_PASSWORD>' \
  <IMAGE_NAME>:<TAG>
```

For real deployments, prefer a protected environment file or secret
manager rather than placing passwords directly in command history. Do
not commit populated environment files.

### Check the application container

```bash
# List currently running containers.
docker ps --filter name=<CONTAINER_NAME>
# Stream new log lines from the container.
docker logs -f <CONTAINER_NAME>
# Run a shell or command inside an already-running container.
docker exec -it <CONTAINER_NAME> sh
# Display detailed configuration, state, mounts, networks, and other metadata.
docker inspect <CONTAINER_NAME>
```

### Docker Compose essentials

```bash
# Render and validate the resolved Compose configuration.
docker compose config
# Build if requested, create/update services, and start them in the background.
docker compose up -d --build
# Show the state of services in the Compose project.
docker compose ps
# Print or stream logs from Compose services.
docker compose logs -f
# Restart the selected Compose service.
docker compose restart <SERVICE_NAME>
# Stop and remove Compose containers and networks; volumes remain unless -v is added.
docker compose down
```

> `docker compose down -v` also removes named and anonymous volumes
> declared by the Compose project. This can delete database data.

## 11. Docker Hub

### Authenticate

```bash
# Sign in to the configured container registry interactively.
docker login
```

Use the interactive prompt or a supported credential helper. Avoid
putting a password or access token directly in the command.

### Tag, push, and pull

```bash
# Create another tag for a local image, commonly for registry publishing.
docker tag <IMAGE_NAME>:<TAG> <DOCKERHUB_USERNAME>/<REPOSITORY>:<TAG>
# Upload the tagged image to the registry.
docker push <DOCKERHUB_USERNAME>/<REPOSITORY>:<TAG>
# Download an image from the registry.
docker pull <DOCKERHUB_USERNAME>/<REPOSITORY>:<TAG>
```

### Log out

```bash
# Sign out of the container registry on this machine.
docker logout
```

## 12. Minikube

### Cluster lifecycle and status

```bash
# Print the installed Minikube version.
minikube version
# Check the status of the Minikube cluster components.
minikube status
# Start the local Kubernetes cluster.
minikube start
# Stop the cluster without deleting its configuration and resources.
minikube stop
# Delete the Minikube cluster and its managed resources.
minikube delete
# Print the Minikube node IP address.
minikube ip
```

### Kubernetes context and cluster information

```bash
# List Kubernetes contexts configured in kubeconfig.
kubectl config get-contexts
# Show which Kubernetes context kubectl currently targets.
kubectl config current-context
# Show the Kubernetes control-plane and cluster service addresses.
kubectl cluster-info
# List or retrieve the requested Kubernetes resource type.
kubectl get nodes -o wide
# Show kubectl client and Kubernetes server versions.
kubectl version
```

If you use Minikube's bundled kubectl:

```bash
# Run kubectl through Minikube's bundled kubectl wrapper.
minikube kubectl -- get nodes
```

### Load a local image into Minikube

```bash
# Load a locally built image into Minikube so Pods can use it.
minikube image load <IMAGE_NAME>:<TAG>
# List images available in Minikube's image cache.
minikube image ls
```

The image name and tag in the Deployment must match the image loaded
into Minikube.

## 13. Kubernetes resources

### Apply manifests

```bash
# Create or update Kubernetes resources from the manifest or directory.
kubectl apply -f <MANIFEST.yaml>
# Create or update Kubernetes resources from the manifest or directory.
kubectl apply -f <MANIFEST_DIRECTORY>/
# List or retrieve the requested Kubernetes resource type.
kubectl get -f <MANIFEST.yaml>
```

### List common resources

```bash
# List or retrieve the requested Kubernetes resource type.
kubectl get pods
# List or retrieve the requested Kubernetes resource type.
kubectl get pods -o wide
# List or retrieve the requested Kubernetes resource type.
kubectl get deployments
# List or retrieve the requested Kubernetes resource type.
kubectl get services
# List or retrieve the requested Kubernetes resource type.
kubectl get configmaps
# List or retrieve the requested Kubernetes resource type.
kubectl get secrets
# List or retrieve the requested Kubernetes resource type.
kubectl get pvc
# List or retrieve the requested Kubernetes resource type.
kubectl get namespaces
# List or retrieve the requested Kubernetes resource type.
kubectl get all
```

`kubectl get all` does not literally include every Kubernetes resource
type; query specific resource types when needed.

### Inspect a resource

```bash
# Show detailed resource configuration, status, and related events.
kubectl describe pod <POD_NAME>
# Show detailed resource configuration, status, and related events.
kubectl describe deployment <DEPLOYMENT>
# Show detailed resource configuration, status, and related events.
kubectl describe service <SERVICE>
# List or retrieve the requested Kubernetes resource type.
kubectl get deployment <DEPLOYMENT> -o yaml
# List or retrieve the requested Kubernetes resource type.
kubectl get service <SERVICE> -o yaml
```

### Logs and shell access

```bash
# Print logs; --previous retrieves logs from the previous container instance.
kubectl logs <POD_NAME>
# Stream live logs from the selected Pod/container.
kubectl logs -f <POD_NAME>
# Print logs; --previous retrieves logs from the previous container instance.
kubectl logs <POD_NAME> --previous
# Run a command or open a shell inside a container in the Pod.
kubectl exec -it <POD_NAME> -- sh
```

For a multi-container Pod:

```bash
# Print logs; --previous retrieves logs from the previous container instance.
kubectl logs <POD_NAME> -c <CONTAINER_NAME>
# Run a command or open a shell inside a container in the Pod.
kubectl exec -it <POD_NAME> -c <CONTAINER_NAME> -- sh
```

### Events and resource usage

```bash
# List or retrieve the requested Kubernetes resource type.
kubectl get events --sort-by=.metadata.creationTimestamp
# Show CPU and memory metrics; Metrics Server must be available.
kubectl top nodes
# Show CPU and memory metrics; Metrics Server must be available.
kubectl top pods
```

`kubectl top` requires Metrics Server or another compatible metrics
provider.

### Create a Kubernetes Secret from a local environment file

```bash
# Create/update a Secret from a protected local env file; do not commit the file or rendered secret values.
kubectl create secret generic <SECRET_NAME> \
  --from-env-file=<PROTECTED_ENV_FILE> \
  --dry-run=client -o yaml
```

To create/update it directly:

```bash
# Create/update a Secret from a protected local env file; do not commit the file or rendered secret values.
kubectl create secret generic <SECRET_NAME> \
  --from-env-file=<PROTECTED_ENV_FILE> \
  --dry-run=client -o yaml | kubectl apply -f -
```

Do not commit the environment file or generated Secret manifest
containing encoded values. Base64 encoding is not encryption.

## 14. Kubernetes rollout and scaling

### Restart and monitor a Deployment

```bash
# Trigger a rolling restart of the Deployment's Pods.
kubectl rollout restart deployment/<DEPLOYMENT>
# Watch the Deployment until its rollout completes or fails.
kubectl rollout status deployment/<DEPLOYMENT>
# Show the recorded Deployment rollout revisions.
kubectl rollout history deployment/<DEPLOYMENT>
```

### Roll back

```bash
# Roll the Deployment back to its previous revision.
kubectl rollout undo deployment/<DEPLOYMENT>
```

### Scale replicas

```bash
# Set the desired number of Deployment replicas.
kubectl scale deployment/<DEPLOYMENT> --replicas=<REPLICA_COUNT>
# List or retrieve the requested Kubernetes resource type.
kubectl get deployments
# List or retrieve the requested Kubernetes resource type.
kubectl get pods -o wide
```

### Update an image

```bash
# Change the container image in the Deployment's Pod template.
kubectl set image deployment/<DEPLOYMENT> \
  <CONTAINER_NAME>=<IMAGE_NAME>:<TAG>
# Watch the Deployment until its rollout completes or fails.
kubectl rollout status deployment/<DEPLOYMENT>
```

## 15. Kubernetes networking and testing

### Inspect Services and endpoints

```bash
# List or retrieve the requested Kubernetes resource type.
kubectl get services
# Show detailed resource configuration, status, and related events.
kubectl describe service <SERVICE>
# List or retrieve the requested Kubernetes resource type.
kubectl get endpoints <SERVICE>
# List or retrieve the requested Kubernetes resource type.
kubectl get endpointslices
```

### Port-forward a Service

```bash
# Forward a local port to a Kubernetes Service or Pod.
kubectl port-forward service/<SERVICE> <LOCAL_PORT>:<SERVICE_PORT>
```

### Port-forward a Pod

```bash
# Forward a local port to a Kubernetes Service or Pod.
kubectl port-forward pod/<POD_NAME> <LOCAL_PORT>:<CONTAINER_PORT>
```

The Service port and target port are not necessarily the same. Check the
Service manifest before choosing the right port mapping.

### Check DNS from inside a Pod

```bash
# Run a command or open a shell inside a container in the Pod.
kubectl exec -it <POD_NAME> -- nslookup <SERVICE>
```

If `nslookup` is unavailable in the application image, use a temporary
diagnostic Pod with suitable networking tools.

### Access a NodePort Service

```bash
# Print or open an access URL for the selected Kubernetes Service.
minikube service <SERVICE> --url
# List or retrieve the requested Kubernetes resource type.
kubectl get service <SERVICE>
```

A NodePort is normally in the Kubernetes NodePort range configured for
the cluster. Use the actual port shown by `kubectl get service`; do not
assume a port number.

## 16. Kubernetes cleanup

```bash
# Delete the named resource or resources described by the manifest.
kubectl delete pod <POD_NAME>
# Delete the named resource or resources described by the manifest.
kubectl delete service <SERVICE>
# Delete the named resource or resources described by the manifest.
kubectl delete deployment <DEPLOYMENT>
# Delete the named resource or resources described by the manifest.
kubectl delete configmap <CONFIGMAP_NAME>
# Delete the named resource or resources described by the manifest.
kubectl delete secret <SECRET_NAME>
# Delete the named resource or resources described by the manifest.
kubectl delete -f <MANIFEST.yaml>
```

### Persistent volume claims

```bash
# List or retrieve the requested Kubernetes resource type.
kubectl get pvc
# Show detailed resource configuration, status, and related events.
kubectl describe pvc <PVC_NAME>
```

> **Data-loss warning:** Deleting a PVC may result in permanent data
> loss depending on the StorageClass and reclaim policy. Verify backups
> and storage behavior before deleting it.

## 17. Linux services and logs

### Check service status

```bash
# Display the current status of the systemd service.
systemctl status docker --no-pager
# Display the current status of the systemd service.
systemctl status <SERVICE_NAME> --no-pager
```

### Start, stop, restart, and enable a service

```bash
# Start the systemd service now.
sudo systemctl start <SERVICE_NAME>
# Stop the systemd service now.
sudo systemctl stop <SERVICE_NAME>
# Restart the systemd service.
sudo systemctl restart <SERVICE_NAME>
# Configure the service to start automatically at boot.
sudo systemctl enable <SERVICE_NAME>
# Disable automatic startup of the service.
sudo systemctl disable <SERVICE_NAME>
```

### Read service logs

```bash
# Read service logs; -f follows new log entries.
sudo journalctl -u <SERVICE_NAME> -n 100 --no-pager
# Read service logs; -f follows new log entries.
sudo journalctl -u <SERVICE_NAME> -f
```

## 18. Linux networking diagnostics

### Inspect addresses and routes

```bash
# Show network interfaces and assigned IP addresses.
ip addr
# Show the system routing table and default gateway.
ip route
# Print IP addresses assigned to the host.
hostname -I
```

### Inspect listening ports and processes

```bash
# List listening sockets and associated process information.
sudo ss -tulpn
# List listening sockets and associated process information.
sudo ss -lntp
```

### Test connectivity

```bash
# Send test packets to check basic network reachability.
ping -c 4 <HOST>
# Test whether the specified TCP port is reachable.
nc -vz <HOST> <PORT>
# Send an HTTP HEAD request and display response headers.
curl -I http://<HOST>:<PORT>
```

### DNS lookup

```bash
# Query DNS for the specified hostname.
nslookup <HOSTNAME>
```

If `nslookup` is not installed, use an available DNS diagnostic utility
such as `getent hosts <HOSTNAME>`.

## 19. UFW firewall

### Inspect firewall status and rules

```bash
# Show whether UFW is active and list configured rules.
sudo ufw status
# Show UFW status, defaults, and detailed rules.
sudo ufw status verbose
# Show firewall rules with numbers so individual rules can be deleted.
sudo ufw status numbered
```

### Allow a port

```bash
# Add a firewall allow rule for the specified port/protocol/source.
sudo ufw allow <PORT>/tcp
# Add a firewall allow rule for the specified port/protocol/source.
sudo ufw allow <PORT>/udp
```

### Allow a port only from a trusted LAN subnet

```bash
# Add a firewall allow rule for the specified port/protocol/source.
sudo ufw allow from <LAN_SUBNET> to any port <PORT> proto tcp
```

### Restrict SSH to a trusted interface or subnet

Example pattern; adapt to your actual network and remote-access
requirements before applying:

```bash
# Add a firewall allow rule for the specified port/protocol/source.
sudo ufw allow in on <TRUSTED_INTERFACE> to any port 22 proto tcp
# Add a firewall allow rule for the specified port/protocol/source.
sudo ufw allow from <LAN_SUBNET> to any port 22 proto tcp
```

Before changing SSH rules on a remote machine, keep an existing working
session open and verify that a new connection succeeds.

### Delete a rule and reload

```bash
# Delete a UFW rule using its rule number or exact rule.
sudo ufw delete <RULE_NUMBER>
# Reload UFW to apply the current firewall configuration.
sudo ufw reload
```

Do not enable or reset the firewall remotely until you have confirmed
that the required SSH access rule is in place.

## 20. Application testing with curl

### Check an application root or health endpoint

```bash
# Send an HTTP request and include response headers in the output.
curl -i http://<HOST>:<PORT>/
# Send an HTTP request and include response headers in the output.
curl -i http://<HOST>:<PORT>/actuator/health
```

The Actuator endpoint is available only if Spring Boot Actuator is
included and the endpoint is exposed/configured.

### Test a REST endpoint

```bash
# Send an HTTP request and include response headers in the output.
curl -i http://<HOST>:<PORT>/<API_PATH>
```

### Send JSON

```bash
# Send an HTTP request and include response headers in the output.
curl -i -X POST http://<HOST>:<PORT>/<API_PATH> \
  -H 'Content-Type: application/json' \
  -d '{"key":"value"}'
```

### Test an endpoint through a local port-forward

```bash
# Send an HTTP request and include response headers in the output.
curl -i http://127.0.0.1:<LOCAL_PORT>/<API_PATH>
```

## 21. GitHub-safe configuration

### Recommended `.gitignore` entries

``` gitignore
# Environment variables and secrets
.env
.env.*
!.env.example

# Java / Maven
target/
*.class

# IDE and editor files
.idea/
.vscode/
*.iml

# Logs
*.log

# OS files
.DS_Store
Thumbs.db
```

Adjust the ignore rules to match files that your project intentionally
versions. Do not blindly ignore required shared configuration.

### Safe `.env.example`

``` dotenv
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:mysql://<DB_HOST>:<DB_PORT>/<DB_NAME>
DB_USERNAME=<DB_USER>
DB_PASSWORD=replace_me
```

This is a template only. Keep the real `.env` file untracked.

### Check for accidentally tracked environment files

```bash
# Show staged, unstaged, and untracked file changes.
git status --short
# Run this command with your own environment-specific values.
git ls-files | grep -E '(^|/)\.env($|\.)'
```

### Remove an accidentally tracked local environment file

```bash
# Stop tracking the file in Git but keep the local file on disk.
git rm --cached <PATH_TO_ENV_FILE>
# Create a commit using the staged changes.
git commit -m "Stop tracking local environment file"
```

This does not erase the secret from previous Git commits. Rotate any
exposed credential and consider rewriting Git history before publishing.

## 22. Suggested execution workflow

A practical order for a typical Spring Boot + MySQL + Docker +
Kubernetes project:

1.  Check Java and Maven versions.
2.  Inspect the Git working tree and confirm secrets are ignored.
3.  Build and test the Spring Boot application with Maven.
4.  Verify MySQL container health, network attachment, database, user,
    and grants.
5.  Run the application locally using the intended Spring profile.
6.  Test the API with `curl`.
7.  Build the Docker image and test the container.
8.  Push the image to Docker Hub using authenticated access.
9.  Start Minikube and confirm the active Kubernetes context.
10. Load or pull the correct image, then apply Kubernetes manifests.
11. Verify Pods, Deployments, Services, endpoints, events, and logs.
12. Test the Service using port-forwarding or the configured NodePort.
13. Confirm firewall access is limited to the intended sources.
14. Check logs and resource usage after deployment.

## 23. Important safety reminders

-   Never commit real passwords, API keys, access tokens, private keys,
    or populated `.env` files.
-   Use placeholders in public documentation and example manifests.
-   Prefer separate database accounts for development, QA, and
    production.
-   Grant each database account only the privileges it needs.
-   Avoid broad MySQL host patterns and public database exposure unless
    explicitly required.
-   Keep Kubernetes Secret source files out of Git. Kubernetes Secret
    values are base64-encoded, not automatically encrypted.
-   Verify the actual Service port, target port, NodePort, and container
    port before using port-forward or firewall commands.
-   Do not delete database volumes, PVCs, or production resources
    without verifying backups.
-   Before changing firewall rules over SSH, ensure you will not lock
    yourself out.
-   If a credential was ever pushed to a remote repository, rotate it
    even after removing it from the current files.
