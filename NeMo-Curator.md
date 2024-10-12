NeMo Curator is a module in NVIDIA's NeMo framework, designed to manage and deploy neural network models for a variety of tasks such as automatic speech recognition (ASR), natural language processing (NLP), and text-to-speech (TTS). This guide provides comprehensive steps to set up NeMo Curator within a Miniconda-based Docker environment, aligned with a robust AI project workflow.


1. [Installation](#installation)<br/>
2. [Configuration](#configuration)<br/>
3. [Implementation](#implementation)<br/>
4. [Usage](#usage)<br/>
5. [Troubleshooting](#troubleshooting)<br/>

---

## **1. Installation**

### **Step-1: Base Image**

We start with the Python 3.9 slim image as the base for efficiency in both size and performance.

```dockerfile
FROM python:3.9-slim
```

### **Step-2: Install System Dependencies**

Install the essential system dependencies required for the NeMo setup, such as ```wget``` and ```git```.

```dockerfile
RUN apt-get update && apt-get install -y wget
```

### **Step-3: Install Mamba and Python packages**

Install Mamba for efficient package management. You can also directly install Python packages with pip or Mamba based on your requirements.

```dockerfile
RUN /root/miniconda3/bin/conda install mamba -c conda-forge -y \

    && /root/miniconda3/bin/mamba create -n team2_env python=3.11 -y \
    && /root/miniconda3/bin/mamba clean --all -f -y
```

### **Step-4: Install NeMo Toolkit and Nemo Curator**

Install NeMo toolkit and NeMo curator 

```dockerfile
RUN mamba install -c conda-forge nemo_toolkit[all]

RUN pip install nemo-curator==0.3.0
```

---

## **2. Configuration**

### **Set Environment Variables**

Add environment variables for NeMo Curator and Guardrails:

```bash
ENV NEMO_DATA_PATH=/data
ENV GUARDRAILS_CONFIG=/app/guardrails.yaml
```

---

## **3. Implementation**

### **Create Directory Structure**

Create directories for data and configuration:

```bash
RUN mkdir -p /data /app
```

### **Copy Configuration Files**

Copy configuration files for NeMo Guardrails:

```bash
COPY guardrails.yaml /app/guardrails.yaml
```

---

## **4. Usage**

### **Running NeMo Curator**

Run NeMo Curator:

```bash
python -m nemo.collections.asr.models.automatic_speech_recognition --config-file /app/guardrails.yaml
```

### **Execute Guardrails**

```python
from guardrails import Guard
guard = Guard(config_path="/app/guardrails.yaml")
response = guard.run(model_input)
```

### **Expose Ports**

Expose necessary ports:

```dockerfile
EXPOSE 5002
```

### **Running the Application**

Run with Python:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

---

## **5. Troubleshooting**

### **NeMo Installation Issues**

Ensure correct permissions and environment:

```bash
pip check
```

### **Guardrails Configuration Errors**

Verify the YAML configuration format:

```bash
cat /app/guardrails.yaml
```

### **Testing Installed Libraries**

Check if NeMo and Guardrails are correctly installed:

```bash
docker exec -it <container_name> /bin/bash
python -c "import nemo; import guardrails"
```