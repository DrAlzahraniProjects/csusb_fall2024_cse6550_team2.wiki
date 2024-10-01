# Mamba

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

## Installation

### Base Image
We use `python:3.10-slim` as the base image for a lightweight container with necessary Python functionalities:
```Dockerfile
FROM python:3.10-slim
ENV DEBIAN_FRONTEND=noninteractive
```

### Install System Dependencies
Install essential dependencies:
```Dockerfile
RUN apt-get update && apt-get install -y wget nginx
```

### Install Mambaforge
Install Mambaforge based on system architecture:
```Dockerfile
RUN ARCH=$(uname -m) && \
    if [ "$ARCH" = "x86_64" ]; then \
        wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh; \
    elif [ "$ARCH" = "aarch64" ]; then \
        wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh; \
    else \
        echo "Unsupported architecture: $ARCH" && exit 1; \
    fi && \
    bash Mambaforge-Linux-*.sh -b && \
    rm Mambaforge-Linux-*.sh && \
    apt-get clean
```
## Configuration

### Set Mambaforge in PATH
Add Mambaforge to the system path:
```Dockerfile
ENV PATH="/root/mambaforge/bin:$PATH"
```
### Create Python 3.10 Environment
Create a new environment and clean cache:
```Dockerfile
RUN /root/mambaforge/bin/mamba create -n team_env python=3.10 -y && \
    /root/mambaforge/bin/mamba clean --all -f -y
```
## Implementation
### Activate the Environment
Activate the environment on each shell:
```Dockerfile
SHELL ["/bin/bash", "-c"]
RUN echo "source /root/mambaforge/bin/activate team_env" >> ~/.bashrc
```
### Install Python Packages
Install required packages from `requirements.txt`:
```Dockerfile
COPY requirements.txt /app/requirements.txt
RUN /bin/bash -c "source ~/.bashrc && mamba install --yes --file /app/requirements.txt && mamba clean --all -f -y"
```
## Usage
### NGINX Setup
Copy NGINX configuration:
```Dockerfile
COPY nginx.conf /etc/nginx/nginx.conf
```
### Expose Ports
Expose required ports for services like Streamlit:
```Dockerfile
EXPOSE 5003
EXPOSE 6003
```
### Running the Application
Run the application with Python:
```Dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```
## Troubleshooting
### Mambaforge Installation Issues
Ensure you are using a supported architecture. Check it using:
```Dockerfile
RUN uname -m
```
### Python Packages Not Installing
If package installation fails, verify the `requirements.txt` format and contents. To troubleshoot, access the container:
```Dockerfile
docker exec -it <container_name> /bin/bash
source /root/mambaforge/bin/activate team_env
mamba install --yes --file /app/requirements.txt
```