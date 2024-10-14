NeMo Guardrails is a feature within NVIDIA's NeMo framework that ensures AI-powered systems (e.g., conversational agents, models) follow specific, user-defined constraints or "guardrails" to make their outputs reliable, safe, and relevant. This guide provides steps to implement NeMo Guardrails within a Python 3.10 slim Dockerized environment.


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

### **Step-3: Install NeMo Toolkit and Nemo Guardrails**

Install NeMo toolkit and NeMo guardrails 

```dockerfile
RUN pip install --no-cache-dir nemo_toolkit[all] nemo-guardrails

```

---

## **2. Configuration**

### **Step-1: Set Environment Variables**

Set up environment variables to manage data paths and configuration files.

```bash
ENV GUARDRAILS_CONFIG=/app/guardrails_config.yaml

```
### **Step 2: NeMo Guardrails Configuration**

Create the configuration file for NeMo Curator (```guardrails_config.yaml```) and ensure it’s copied into the Docker container. Example configuration:

```yaml
guardrails:
  - type: "block"
    condition: "intent == 'sensitive_topic'"
    message: "Sorry, I cannot discuss this topic."

```
Copy the configuration file into the Docker container:

```dockerfile
COPY guardrails_config.yaml /app/guardrails_config.yaml
```
---

## **3. Implementation**

### **Step 1: Applying Guardrails in Your Application**

Once NeMo Guardrails is installed and configured, use it in your Python application to enforce guardrails on conversations or model outputs:

```bash
import nemo_guardrails as ng

# Load guardrails from the configuration file
guardrails = ng.Guardrails.from_config("/app/guardrails_config.yaml")

# Define a sample user query
user_input = "Can you discuss politics?"

# Apply guardrails to the query
response = guardrails.apply(user_input)

# Output the response (blocked or modified based on guardrails)
print(response)

```

### **Step 2: Integrating NeMo Curator**

You can integrate NeMo Curator into your Python applications like so:

```python
import nemo.collections.asr as nemo_asr

# Load a pre-trained ASR model
asr_model = nemo_asr.models.ASRModel.from_pretrained(model_name="QuartzNet15x5")

# Transcribe an audio file
transcription = asr_model.transcribe(paths2audio_files=['/data/audio_files/sample.wav'])
print(transcription)

```

---

## **4. Usage**

### **Setting Up Guardrails**

After setting up NeMo Curator, you can transcribe audio files with the following Python code:

```python
import nemo_guardrails as ng

# Load Guardrails from configuration
guardrails = ng.Guardrails.from_config("/app/guardrails_config.yaml")

# Apply Guardrails to the conversation
response = guardrails.apply("Hello, can you discuss politics?")
print(response)  # Should block or modify based on guardrails

```
### **Step-2: Expose Ports**

Expose necessary ports:

```dockerfile
EXPOSE 5002
```

### **Step-3: Running the Application**

Run with Python:

```dockerfile
CMD ["sh", "-c", "streamlit run app.py --server.port=5002 --server.address=0.0.0.0 --server.baseUrlPath=/team2", "tail -f /dev/null"]
```

---

## **5. Troubleshooting**

### **Step 1: Verifying Installation**
Check whether NeMo is installed properly by opening an interactive terminal inside the container and running:

```bash
docker exec -it <container_name> /bin/bash
python -c "import nemo; print(nemo.__version__)"

```

### **Step 2: File Paths and Permissions**

Ensure that paths like NEMO_DATA_PATH and CURATOR_CONFIG are correctly set and accessible.

```bash
docker exec -it <container_name> ls /data/audio_files/

```

### **Step-3: Model Loading Issues**

Check the container logs for any issues with model loading or transcription:

```bash
docker logs <container_name>

```

### **Step-4: Rebuild Docker Image**

Delete the current docker image:
```bash
docker stop container_id
```
Rebuild Docker Image:
```bash
docker build -t team2-app .
```

Delete the current docker image and rebuild the latest image to avoid errors due to cache.