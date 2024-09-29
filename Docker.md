# Contents
* [Installation](#Installation)
* [Configuration](#Configuration)
* [Implementation](#Implementation)
* [Usage](#Usage)
* [Troubleshooting](#Troubleshooting)
# Installation
## Docker Setup on macOS
1. ### Download Docker Desktop
   Get it from the official [Docker Desktop](https://www.docker.com/products/docker-desktop/) page.
2. ### Install Docker Desktop
   Open the `.dmg` file, drag Docker to the Applications folder, and follow the setup instructions.
3. ### Verify Installation
   ```bash
   docker --version
# Configuration
## Docker Daemon Settings
* Access **Preferences > Docker Engine** in Docker Desktop to edit settings like CPU, memory, and disk allocation.
## Useful Docker Commands:
* ### Start Docker Daemon (if not automatically running):
  ```bash
  open -a Docker
* ### Check Docker Daemon Status:
  ```bash
  docker info
# Implementation
## Role of Docker in My Project
1. ### Create Dockerfile
   This is the `Dockerfile` used in the project:
   ```dockerfile
   FROM python:3.10-slim
   WORKDIR /app
   COPY requirements.txt /app/requirements.txt
   RUN pip install -r requirements.txt
   COPY . /app
   ENTRYPOINT ["python"]
   CMD ["app.py"]
2. ### Build Docker Image
   Use the following command to build the Docker image for our app:
   ```bash
   docker build -t team2-app .
3. ### Run Docker Container
   To run the container:
   ```bash
   docker run -d -p 5000:5000 team2-app
   This exposes our app on port 5000.
# Usage
## Common Docker Commands in Project
* ### List Running Containers:
  ```bash
  docker ps
* ### Stop a Container:
  ```bash
  docker stop <container_id>
* ### Remove a Container:
  ```bash
  docker rm <container_id>
* ### Check Logs of a Container:
  ```bash
  docker logs <container_id>
# Troubleshooting
## Common Issues Faced:
1. ### Docker Daemon Not Running
   Solution: Restart Docker Desktop or run:
   ```bash
   open -a Docker
2. ### Port Already in Use
   Solution: Use a different port when running:
   ```bash
   docker run -d -p 5001:5000 team2-app
3. ### Permission Errors
   Solution: Adjust user permissions with:
   ```bash
   docker run --user $(id -u):$(id -g) -v $(pwd):/app team2-app
4. ### Increase Resources
   Solution: Adjust memory and CPU in **Preferences > Resources**.



   