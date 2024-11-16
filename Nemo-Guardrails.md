NeMo Guardrails is a feature within NVIDIA's NeMo framework that ensures AI-powered systems (e.g., conversational agents, models) follow specific, user-defined constraints or "guardrails" to make their outputs reliable, safe, and relevant. This guide provides steps to implement NeMo Guardrails within a Python 3.10 slim Dockerized environment.


1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

---

## **1. Installation**

### **Step-1: Base Image**

Start with the Python 3.9 slim image as the base for efficiency.

```dockerfile
FROM python:3.9-slim
```
<img width="496" alt="Screenshot 2024-10-13 at 10 51 25 PM" src="https://github.com/user-attachments/assets/2ffbcfbe-b343-46d7-8814-194d0bb9b368">


### **Step-2: Install System Dependencies**

Install the essential dependencies:

```dockerfile
RUN apt-get update && apt-get install -y wget
```
<img width="528" alt="Screenshot 2024-10-13 at 10 54 31 PM" src="https://github.com/user-attachments/assets/e9c9b314-aabb-4759-80d1-5c4fd88c569c">


### **Step-3: Install NeMo Toolkit and Nemo Guardrails**

Install NeMo toolkit and guardrails using pip:

```dockerfile
RUN pip install --no-cache-dir nemo_toolkit[all] nemo-guardrails

```
<img width="676" alt="Screenshot 2024-10-13 at 11 01 50 PM" src="https://github.com/user-attachments/assets/5abe2890-0824-4648-9557-2b3e16ecc53d">


---

## **2. Configuration**

### **Step-1: Set Environment Variables**

Define necessary environment variables for configuration:

```bash
ENV GUARDRAILS_CONFIG=/app/guardrails_config.yaml

```
<img width="482" alt="Screenshot 2024-10-13 at 11 17 51 PM" src="https://github.com/user-attachments/assets/b2648339-e5e8-4195-9532-a2f80eed888b">

### **Step 2: Create and Add Configuration File**

Example guardrails_config.yaml:
yaml
guardrails:
- type: "block"
condition: "intent == 'sensitive_topic'"
message: "Sorry, I cannot discuss this topic."

- Copy the configuration file into the Docker container:

```dockerfile
COPY guardrails_config.yaml /app/guardrails_config.yaml
```

<img width="450" alt="Screenshot 2024-10-13 at 11 19 31 PM" src="https://github.com/user-attachments/assets/28e58953-1311-4c18-8f11-95235e6400be">

---

## **3. Implementation**

### **Step 1: Using NeMo Guardrails in Your Application**

Example Python code to apply guardrails:
```python
import nemo_guardrails as ng

# Load guardrails from configuration file
guardrails = ng.Guardrails.from_config("/app/guardrails_config.yaml")

# Example user query
user_input = "Can you discuss politics?"

# Apply guardrails to user input
response = guardrails.apply(user_input)

# Output the response
print(response)
```
---

## **4. Usage**

### **Step-1: etting Up Guardrails**

Add multiple types of guardrails in the configuration file:
```yaml
guardrails:
- type: "block"
condition: "intent == 'sensitive_topic'"
message: "This topic is not allowed."

- type: "redirect"
condition: "intent == 'offensive_language'"
redirect_to: "polite_response"
```

### **Step 2: Expose Ports**
- Expose necessary ports in the Dockerfile:
```dockerfile
EXPOSE 5002
```

### **Step 3: Running the Application**
- Run the application using Streamlit:
```bash
CMD ["streamlit", "run", "app.py", "--server.port=5002", "--server.address=0.0.0.0"]
```
<img width="482" alt="Screenshot 2024-10-13 at 11 11 31 PM" src="https://github.com/user-attachments/assets/1944c73c-0fa2-4aca-a717-c2fa8db0756a">


## **5. Troubleshooting**

### **Step 1: Debugging Guardrails**
- Use Docker logs to debug errors in guardrails:
```bash
docker logs <container_id>
```

### **Step 2: File Access Issues**
- Ensure the configuration file is accessible in the container and matches the environment variable path.```GUARDRAILS_CONFIG```.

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