#  NeMo Curator and NeMo Guardrails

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
RUN apt-get update && apt-get install -y wget
```

### Install NeMo
Install NeMo and its dependencies:

```Dockerfile
RUN pip install nemo_toolkit[all]
```

### Install Additional Libraries
If you need additional libraries for functionalities like Guardrails:

```Dockerfile
RUN pip install guardrails
```

## Configuration
### Set Environment Variables
Add any necessary environment variables for NeMo Curator and Guardrails:
```Dockerfile
ENV NEMO_DATA_PATH=/data
ENV GUARDRAILS_CONFIG=/app/guardrails.yaml
```

## Implementation
### Create Directory Structure
Create necessary directories for data and configuration:
```Dockerfile
RUN mkdir -p /data /app
```

### Copy Configuration Files
Copy your configuration files for NeMo Guardrails:
```Dockerfile
COPY guardrails.yaml /app/guardrails.yaml
```

## Usage
### Running NeMo Curator
Run NeMo Curator with specific commands:
```bash
python -m nemo.collections.asr.models.automatic_speech_recognition \
    --config-file /app/guardrails.yaml
```

### Execute Guardrails
You can implement Guardrails during model inference:
```python## # ### ### 
from guardrails import Guard
guard = Guard(config_path="/app/guardrails.yaml")
response = guard.run(model_input)
```

### Expose Ports
Expose required ports for your application if necessary:
``Dockerfile
EXPOSE 5000
```

### Running the Application
Run the application with Python:
```Dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

## Troubleshooting
### NeMo Installation Issues
If you encounter issues during installation, ensure you have the correct permissions and environment:
```bash
pip check
```

### Guardrails Configuration Errors
If there are errors with Guardrails, verify the YAML configuration file format:
```bash
cat /app/guardrails.yaml
```

### Testing Installed Libraries
To check if NeMo and Guardrails are correctly installed, access the container:
```bash
docker exec -it <container_name> /bin/bash
python -c "import nemo; import guardrails"
```


