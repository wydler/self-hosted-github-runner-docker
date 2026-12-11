# self-hosted-github-runner-docker

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Self--Hosted-blue)
![Docker](https://img.shields.io/badge/Docker-Supported-blue)
![Docker Swarm](https://img.shields.io/badge/Docker%20Swarm-Supported-blue)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

Docker-based self-hosted GitHub Actions Runner with automatic installation, registration and lifecycle management.

This project provides a lightweight solution to run GitHub Actions self-hosted runners inside Docker containers.

It supports:

- Organization runners
- Repository runners
- Docker Compose deployments
- Docker Swarm deployments
- Ephemeral runners
- Token handling using Docker secrets


# Overview

The goal of this project is to provide GitHub Actions runners that register
automatically and execute one job per registration.

Each container:

1. Creates a dedicated runner user
2. Installs the GitHub Actions runner
3. Requests a registration token from GitHub
4. Registers itself
5. Starts the runner process
6. Executes one workflow job
7. Exits so Docker can restart or replace it according to the deployment policy


# Docker Image
This project does not build the Docker images itself. The Compose configuration
uses an image from [runner-images-docker](https://github.com/wydler/runner-images-docker);
the Swarm configuration currently uses an image from
[runner-images-hetzner-cloud](https://github.com/wydler/runner-images-hetzner-cloud).
The images provide the runtime environment and required tooling.

This repository provides the runner bootstrap and deployment configuration:
- GitHub Actions runner installation
- registration token handling
- organization/repository registration
- runner configuration
- Docker Compose / Swarm deployment


Architecture:

```
runner image
            |
            v
self-hosted-github-runner-docker
            |
            v
GitHub Actions Runner
```


# Features

- Automatic GitHub Actions Runner installation
- Runner installation supports x64 and ARM64 when the selected image supports the platform
- Organization and Repository runners
- Ephemeral runners (`--ephemeral`)
- Automatic registration token creation
- Shutdown cleanup for registered runners
- Custom runner names & labels
- Runner groups
- Docker secrets support
- Docker Swarm rolling updates


# Requirements

- Docker Engine
- Docker Compose plugin for Compose deployments
- Docker Swarm for Swarm deployments
- GitHub Fine-grained Personal Access Token


# GitHub Token

The runner requires a GitHub Fine-grained Personal Access Token.

The required permissions depend on the runner type.


## Organization Runner

For organization-level runners the token requires:

```
Organization permissions:

Self-hosted runners:
Read and write
```


The token must be allowed to manage self-hosted runners inside the organization.


## Repository Runner

For repository-level runners the token requires:

```
Repository permissions:

Administration:
Read and write
```

The token must be allowed to manage self-hosted runners for the repository.


Create token file:

```bash
echo "YOUR_TOKEN" > github_token.txt

chmod 600 github_token.txt
```
Do not commit this file.


# Installation

Install Docker Engine and, for Compose deployments, the Docker Compose plugin.
```bash
curl https://raw.githubusercontent.com/wydler/self-hosted-github-runner-docker/refs/heads/master/misc/docker-shared/01-docker-installation.sh | bash
```

Clone the repository:

```bash
git clone https://github.com/wydler/self-hosted-github-runner-docker.git /opt/containers/self-hosted-github-runner-docker
git -C /opt/containers/self-hosted-github-runner-docker checkout $(git -C /opt/containers/self-hosted-github-runner-docker tag | tail -1)
cd /opt/containers/self-hosted-github-runner-docker
```

Create `github_token.txt` as described above and adjust the organization or
repository, runner group, labels, and image in the relevant deployment file.
For repository runners, set `GITHUB_SCOPE: repo` and `GITHUB_REPOSITORY` to
`owner/repository`. The current bootstrap also requires a non-empty
`RUNNER_GROUP` value for repository runners, although it is not used in registration.

# Docker Compose

Start the runner:

```bash
docker compose up -d
```

Check status and follow logs:

```bash
docker compose ps -a
docker compose logs -f github-runner
```

To run multiple runners, specify the desired count:

```bash
docker compose up -d --scale github-runner=2
```

Stop the runners with `docker compose stop`, or stop and remove the containers
with `docker compose down`. The configured stop grace period is two hours.
`stop` retains the containers and their logs; `down` removes them.

The Compose service runs in privileged mode to support its Docker daemon and
limits each runner container to one CPU and 2 GB of memory. Container logs use
the `json-file` driver, with up to three 10 MB files per container.


# Docker Swarm

Initialize Swarm:

```bash
docker swarm init
```

Create the external Swarm overlay network used by the GitHub Actions runner stack.
This step is required before running docker stack deploy.

```bash
docker network create -d overlay ci_github_network
```

Deploy:

```bash
docker stack deploy -c docker-stack.yml ci -d
```


Check services:

```bash
docker service ls
docker service ps ci_github-runner
```


Logs:

```bash
docker service logs -f ci_github-runner
```

To remove the GitHub Actions runner stack and stop all running services, execute:

```bash
docker stack rm ci
```

# Updating

Update the image reference in the deployment file if needed. For Compose,
pull the configured image and recreate the containers:

```bash
docker compose pull
docker compose up -d --force-recreate
```

Reapply `--scale github-runner=<count>` when using a non-default runner count.
For Swarm, deploy the updated stack:

```bash
docker stack deploy -c docker-stack.yml ci -d
```


Docker Swarm performs a rolling update.

Example:

```yaml
update_config:
  parallelism: 1
  delay: 60s
  order: start-first
  monitor: 60s
  failure_action: pause
```


# Runner Lifecycle

Each registration uses `--ephemeral`: GitHub assigns at most one job to it and
removes the ephemeral runner after that job. In Compose, `restart: unless-stopped`
restarts the same container; it does not create a fresh container or clear its
filesystem and volumes. Swarm manages replacement according to its restart
policy. A new container alone does not necessarily remove existing volumes.

On shutdown the bootstrap attempts to stop and deregister an idle runner, or
wait for a busy runner. Successful cleanup depends on signal propagation, the
stop grace period, and GitHub API access. Deregistration can fail; inspect the
logs and remove stale runners in GitHub if necessary.

Startup process:

```
Container start
        |
        v
Create runner user
        |
        v
Install GitHub Actions Runner
        |
        v
Create registration token
        |
        v
Register runner
        |
        v
Start runner
        |
        v
Execute workflow
        |
        v
Runner removed
```


# Environment Variables

| Variable | Description |
|---|---|
| GITHUB_SCOPE | `org` or `repo` |
| GITHUB_ORGANIZATION | GitHub organization |
| GITHUB_REPOSITORY | Repository name |
| RUNNER_GROUP | Runner group |
| RUNNER_NAME_PREFIX | Optional prefix for the unique container hostname used as the runner name |
| RUNNER_LABELS | Runner labels |
| INPUT_RUNNER_VERSION | Runner version without `v`; defaults to `latest` |

The image version and an Ubuntu label are added to `RUNNER_LABELS`.
When `IMAGE_UBUNTU_VERSION` is set by the image, its value is used, producing
labels such as `ubuntu-24.04` on AMD64 and `ubuntu-24.04-arm64` on ARM64.
If it is unset or empty, the label is `ubuntu-slim` (or `ubuntu-slim-arm64`).
GitHub also adds its standard runner labels. The runner name is the container
hostname, optionally preceded by `RUNNER_NAME_PREFIX`; the resulting name
must be at most 64 characters and contain only letters, digits, `_`, or `-`.


# Security Notes

- Use Docker secrets for tokens.
- The Compose secret is backed by a local file; restrict access to that file.
- Avoid passing tokens through environment variables.
- Use Fine-grained tokens.
- Grant only required permissions.
- Do not commit secret files.
- Prefer ephemeral runners for CI workloads.
- Privileged containers and access to the Docker daemon grant extensive host
  privileges; run only trusted workflows on appropriately isolated hosts.


# Troubleshooting

View Compose logs before removing the containers:

```bash
docker compose logs github-runner
```

View Docker Swarm logs:

```bash
docker service logs -f ci_github-runner
```


Check runners:
```
GitHub
 → Settings
 → Actions
 → Runners
```

To display all services currently running in the Docker Swarm, execute:

```bash
docker service ls
```

To display all nodes currently part of the Docker Swarm cluster, execute:

```bash
docker node ls
```


# License

This project is licensed under the Apache License 2.0.