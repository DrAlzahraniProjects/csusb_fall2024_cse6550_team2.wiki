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

### **Step 1: Applying Guardrails in Our Application**

Once NeMo Guardrails is installed and configured, use it in your Python application to enforce guardrails on conversations or model outputs:

```python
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
---

## **4. Usage**

### **Step-1: etting Up Guardrails**

We can define multiple types of guardrails in the configuration file, such as blocking specific intents or redirecting conversations:

```yaml
guardrails:
  - type: "block"
    condition: "intent == 'sensitive_topic'"
    message: "This topic is not allowed."

  - type: "redirect"
    condition: "intent == 'offensive_language'"
    redirect_to: "polite_response"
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

### **Step 1: Debugging Guardrails**
If guardrails are not being applied as expected, check for errors in the configuration file or the rules specified.

```bash
docker logs <container_name>
```

### **Step 3: File Access Issues**
Ensure that the guardrails configuration file is properly loaded into the container and accessible via the environment variable ```GUARDRAILS_CONFIG```.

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

Delete the current docker image and rebuild the latest image to avoid errors due to cache during changes in the code.