# Docker Fundamentals for Kubernetes (CKA 2024) -- Video 1 Notes

## Course Overview

This is the first video in the CKA 2024 series. The course starts with
Docker fundamentals because Kubernetes manages containers rather than
creating them.

Learning path:

``` text
Docker Fundamentals
        ↓
Containers
        ↓
Docker
        ↓
Kubernetes
        ↓
CKA Exam
```

## Why Docker Before Kubernetes?

-   Kubernetes is a container orchestration platform.
-   Understanding containers and Docker is essential before learning
    Kubernetes.

## Why Containers Were Introduced

Traditional deployment flow:

``` text
Developer
   ↓
Development ✔
   ↓
Testing ✔
   ↓
Production ❌
```

Common production failures: - Missing dependencies - Missing libraries -
Environment mismatch - OS/package version differences

This led to the famous phrase:

> "It works on my machine."

## What is a Container?

A container is an isolated environment that packages: - Application
code - Runtime - Libraries - Dependencies - Configuration - Minimal
operating system files

### Benefits

-   Lightweight
-   Portable
-   Fast
-   Consistent across environments
-   Efficient resource utilization

## Docker

Docker is a platform used to: 1. Build containers 2. Ship containers 3.
Run containers

Docker itself is **not** a container.

## Docker vs Container

  Docker               Container
  -------------------- ---------------------
  Platform/tool        Running application
  Builds images        Runs images
  Manages containers   Isolated runtime

Alternative: **Podman**

## Container vs Virtual Machine

### Virtual Machine

-   Full guest operating system
-   Runs on a hypervisor
-   Higher CPU, RAM, and storage usage
-   Slower startup

### Container

-   Shares host OS kernel
-   Uses a container engine (Docker Engine)
-   Lightweight
-   Faster startup
-   Better resource utilization

## House vs Apartment Analogy

**Virtual Machine = Independent House** - One family - Own
infrastructure - Many unused resources

**Container = Apartment** - Shared infrastructure - Multiple isolated
tenants - Better utilization

## Virtual Machine Architecture

``` text
Physical Server
    ↓
Host Operating System
    ↓
Hypervisor
    ↓
Guest Operating Systems
    ↓
Applications
```

## Container Architecture

``` text
Physical Server
    ↓
Host Operating System
    ↓
Container Engine
    ↓
Containers
    ↓
Applications
```

## Docker Workflow

``` text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker push
    ↓
Docker Registry
    ↓
docker pull
    ↓
Docker Image
    ↓
docker run
    ↓
Running Container
```

## Dockerfile

A text file containing build instructions: - Base image - Install
packages - Copy application - Configure environment - Startup command

Example:

``` dockerfile
FROM ubuntu
RUN apt update
COPY app/ /app
CMD ["python3","/app/app.py"]
```

## Docker Image

A portable package containing: - Application - Runtime - Dependencies -
Configuration

## Docker Registry

Stores Docker images centrally.

Examples: - Docker Hub - JFrog Artifactory - Nexus Repository - Google
Artifact Registry - Amazon ECR - Azure Container Registry

## Core Docker Commands

  Command          Purpose
  ---------------- -----------------
  `docker build`   Build image
  `docker push`    Upload image
  `docker pull`    Download image
  `docker run`     Start container

## Docker Architecture

``` text
Docker Client
      ↓
Docker Daemon (dockerd)
      ↓
Docker Image
      ↓
Docker Registry
      ↓
Container Runtime
      ↓
Running Container
```

## Important Interview Questions

1.  Why do we need containers?
2.  What is Docker?
3.  Docker vs Container?
4.  Why are containers lightweight?
5.  VM vs Container?
6.  What is a Dockerfile?
7.  What is a Docker Image?
8.  What is a Docker Registry?
9.  What is the Docker Daemon?
10. Explain the Docker workflow.

## Quick Revision

-   Containers solve "works on my machine" problems.
-   Docker builds, ships, and runs containers.
-   Containers share the host kernel.
-   Images are immutable packages.
-   Containers are running instances of images.
-   Workflow:
    -   Dockerfile → Build → Image → Push → Registry → Pull → Run →
        Container
