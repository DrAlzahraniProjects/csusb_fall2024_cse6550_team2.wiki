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
<img width="496" alt="Screenshot 2024-10-13 at 10 51 25 PM" src="https://github.com/user-attachments/assets/2ffbcfbe-b343-46d7-8814-194d0bb9b368">


### **Step-2: Install System Dependencies**

Install the essential system dependencies required for the NeMo setup, such as ```wget``` and ```git```.

```dockerfile
RUN apt-get update && apt-get install -y wget
```
<img width="528" alt="Screenshot 2024-10-13 at 10 54 31 PM" src="https://github.com/user-attachments/assets/e9c9b314-aabb-4759-80d1-5c4fd88c569c">


### **Step-3: Install NeMo Toolkit and Nemo Guardrails**

Install NeMo toolkit and NeMo guardrails 

```dockerfile
RUN pip install --no-cache-dir nemo_toolkit[all] nemo-guardrails

```
<img width="676" alt="Screenshot 2024-10-13 at 11 01 50 PM" src="https://github.com/user-attachments/assets/5abe2890-0824-4648-9557-2b3e16ecc53d">


---

## **2. Configuration**

### **Step-1: Set Environment Variables**

Set up environment variables to manage data paths and configuration files.

```Dockerfile
ENV GUARDRAILS_CONFIG=/app/guardrails_config.yaml

```
<img width="482" alt="Screenshot 2024-10-13 at 11 17 51 PM" src="https://github.com/user-attachments/assets/b2648339-e5e8-4195-9532-a2f80eed888b">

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
<img width="450" alt="Screenshot 2024-10-13 at 11 19 31 PM" src="https://github.com/user-attachments/assets/28e58953-1311-4c18-8f11-95235e6400be">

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
<img width="482" alt="Screenshot 2024-10-13 at 11 11 31 PM" src="https://github.com/user-attachments/assets/1944c73c-0fa2-4aca-a717-c2fa8db0756a">


### **Step-3: Running the Application**

Run with Python:

```dockerfile
CMD ["sh", "-c", "streamlit run app.py --server.port=5002 --server.address=0.0.0.0 --server.baseUrlPath=/team2", "tail -f /dev/null"]
```
<img width="884" alt="Screenshot 2024-10-13 at 11 12 26 PM" src="https://github.com/user-attachments/assets/57370055-f339-4643-b996-5948c8402aea">

---

## **5. Troubleshooting**

### **Step 1: Debugging Guardrails**
If guardrails are not being applied as expected, check for errors in the configuration file or the rules specified.

```bash
docker logs <8ba42b6ac65a893856c37939f4bee62cf64ae2f6372e53989c22272a8854aae5>
```

### **Step 3: File Access Issues**
Ensure that the guardrails configuration file is properly loaded into the container and accessible via the environment variable ```GUARDRAILS_CONFIG```.

### **Step-4: Rebuild Docker Image**

Delete the current docker image:
```bash
docker stop 8ba42b6ac65a893856c37939f4bee62cf64ae2f6372e53989c22272a8854aae5
```
<img width="885" alt="Screenshot 2024-10-13 at 11 31 51 PM" src="https://github.com/user-attachments/assets/52259a3d-6139-4872-9668-96cbac9b0e47">

Rebuild Docker Image:
```bash
docker build -t team2-app .
```
<img width="1098" alt="Screenshot 2024-10-13 at 11 25 59 PM" src="https://github.com/user-attachments/assets/1ac2f2ae-e983-4730-b554-55a1bca6ab4a">


Delete the current docker image and rebuild the latest image to avoid errors due to cache during changes in the code.