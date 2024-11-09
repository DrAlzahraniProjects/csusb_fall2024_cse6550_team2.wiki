NeMo Curator is a module in NVIDIA's NeMo framework, designed to manage and deploy neural network models for a variety of tasks such as automatic speech recognition (ASR), natural language processing (NLP), and text-to-speech (TTS). This guide provides comprehensive steps to set up NeMo Curator within a Miniconda-based Docker environment, aligned with a robust AI project workflow.


1. [Installation](#1-installation)
2. [Configuration](#2-configuration)
3. [Implementation](#3-implementation)
4. [Usage](#4-usage)
5. [Troubleshooting](#5-troubleshooting)

---

## **1. Installation**

### **Step-1: Base Image**

Start with the Python 3.9 slim image as the base for efficiency in both size and performance. You can try versions like Python 3.10 or Python 3.11, all are same. Here we used Python 3.9 slim.

```dockerfile
FROM python:3.9-slim
```
<img width="496" alt="Screenshot 2024-10-13 at 10 51 25 PM" src="https://github.com/user-attachments/assets/b4a8ea70-3840-46a1-b639-a191f919f4a3">

Above is the command snippet that explains python implementation in docker file.

### **Step-2: Install System Dependencies**

Install the essential system dependencies required for the NeMo setup, such as ```wget``` and ```git```. Make sure to install these system dependencies as these are key features for NeMo setup. Copy below command and use in your docker file to install these dependencies.

```dockerfile
RUN apt-get update && apt-get install -y wget
```
<img width="528" alt="Screenshot 2024-10-13 at 10 54 31 PM" src="https://github.com/user-attachments/assets/f476d853-174e-4799-8dc0-1ba3dd160e96">

Above diagram shows how it looks like in the docker, I just put one line snippet for better understanding and avoid any confusions.

### **Step-3: Install Mamba and Python packages**

Install Mamba for efficient package management. You can also directly install Python packages with pip or Mamba based on your requirements.

Below is the command for installing mamba from dockerfile. You can install mamba via mentioning in requirements file as well.

```dockerfile
RUN /root/miniconda3/bin/conda install mamba -c conda-forge -y \

    && /root/miniconda3/bin/mamba create -n team2_env python=3.11 -y \
    && /root/miniconda3/bin/mamba clean --all -f -y
```
<img width="707" alt="Screenshot 2024-10-13 at 10 55 39 PM" src="https://github.com/user-attachments/assets/2d20ab41-47ef-4bd8-b71b-2d9ef9da68f7">

Above is the snippet used in the docker for better understanding.

### **Step-4: Install NeMo Toolkit and Nemo Curator**

Install NeMo toolkit and NeMo curator 

```dockerfile
RUN mamba install -c conda-forge nemo_toolkit[all]

RUN pip install nemo-curator==0.3.0
```
<img width="658" alt="Screenshot 2024-10-13 at 10 57 29 PM" src="https://github.com/user-attachments/assets/4bf0251f-b157-44b5-81a1-b0bd63567996">


---

## **2. Configuration**

### **Step-1: Set Environment Variables**

Environment variables are crucial for specifying paths to data, configuration files, and other project-specific settings. In this step, you will set up the environment variables for NeMo Curator inside the Docker container. Refer the below commands and setup your environment.

```bash
ENV NEMO_DATA_PATH=/data
ENV CURATOR_CONFIG=/app/curator_config.yaml

```
<img width="569" alt="Screenshot 2024-10-13 at 11 06 22 PM" src="https://github.com/user-attachments/assets/26585ded-a76e-466b-ab3d-f101c6bd7cb5">

Refer the above snippet to avoid confusions in code while setting up the NeMo environment.

After building the Docker container, you can check if these environment variables are set correctly by running:

```bash
docker run --rm nemo_curator_image env | grep "NEMO_DATA_PATH\|CURATOR_CONFIG"
```

After running the above command on terminal, you will get the below output.

```bash
NEMO_DATA_PATH=/data
CURATOR_CONFIG=/app/curator_config.yaml
```


### **Step 2: NeMo Curator Configuration**

Create the configuration file for NeMo Curator (```curator_config.yaml```) and ensure it’s copied into the Docker container. Example configuration:

```yaml
model:
  type: "asr"
  pretrained_model: "QuartzNet15x5"
  data:
    path: "/data/audio_files"
```

### **Step 3: NeMo GitHub Repository**

The official NeMo GitHub repository contains code examples and additional configuration tips that can be helpful for setting up NeMo Curator in a project.

#### NeMo GitHub repository:- https://github.com/NVIDIA/NeMo


### **Step 4: Verify The Configuration**

Once the environment variables are set and the configuration file is copied into the container, it is important to verify that everything is configured correctly.

#### Verifying Paths and Configurations

You can check if the paths and environment variables are correctly set by running the following command inside the container:

```docker
docker run --rm -v $(pwd)/data:/data nemo_curator_image \
    python -c "import os; print(f'NEMO_DATA_PATH: {os.getenv("NEMO_DATA_PATH")}'); print(f'CURATOR_CONFIG: {os.getenv("CURATOR_CONFIG")})"
```

After this commands, we will et the following output
```bash
NEMO_DATA_PATH: /data
CURATOR_CONFIG: /app/curator_config.yaml
```
---

## **3. Implementation**

### **Step 1: Running NeMo Curator**

To run NeMo Curator, load the ASR model based on the configuration file inside the container. Copy the below command and run it in the development environment.

```bash
python -m nemo.collections.asr.models.automatic_speech_recognition --config-file /app/curator_config.yaml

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
<img width="799" alt="Screenshot 2024-10-13 at 11 09 14 PM" src="https://github.com/user-attachments/assets/92150e27-e886-477e-9352-c36bb7b80057">


---

## **4. Usage**

### **Step-1: ASR Inference Example**

After configuring NeMo Curator, you can run Automatic Speech Recognition (ASR) to transcribe audio files. This example demonstrates how to use Python to perform ASR on a sample audio file stored within the Docker container.
* Here, audio_file represents the path to the audio file you want to transcribe, which should be located in the specified data directory within the Docker container (e.g., /data/audio_files/sample.wav).

```bash
audio_file = '/data/audio_files/sample.wav'
```

* Call the transcribe() method on the ASR model (asr_model), passing in the file path. The transcribe method processes the audio file, converting spoken words into text, making it suitable for speech-to-text applications. The parameter paths2audio_files accepts a list, allowing for batch processing of multiple audio files.

```bash
transcription = asr_model.transcribe(paths2audio_files=[audio_file])
```
* After transcribing, transcription will store the results as a list of text strings. Here, transcription[0] contains the transcription of the first file in paths2audio_files. Print the transcription to verify successful ASR processing.

```bash
audio_file = '/data/audio_files/sample.wav'
transcription = asr_model.transcribe(paths2audio_files=[audio_file])
print(f"Transcription: {transcription[0]}")
```
This process is beneficial for applications that require real-time or batch speech-to-text conversion, and it demonstrates how NeMo Curator's ASR capabilities can be utilized within the Dockerized setup.
### **Step-2: Expose Ports**

Expose necessary ports: 
The EXPOSE command in the Dockerfile specifies the port on which the container will listen. It’s a way of informing Docker about the network ports in use, and while EXPOSE doesn’t automatically map the ports, it is a critical setup for container networking.

```dockerfile
EXPOSE 5002
```
<img width="482" alt="Screenshot 2024-10-13 at 11 11 31 PM" src="https://github.com/user-attachments/assets/bfb7afb2-9173-4198-aeb1-74386a8056aa">

After building the Docker image, you’ll run the container and map the host’s port to the container’s port with the -p option in the docker run command.

### **Step-3: Running the Application**

Run with Python:

```dockerfile
CMD ["sh", "-c", "streamlit run app.py --server.port=5002 --server.address=0.0.0.0 --server.baseUrlPath=/team2", "tail -f /dev/null"]
```
<img width="884" alt="Screenshot 2024-10-13 at 11 12 26 PM" src="https://github.com/user-attachments/assets/d6933ba2-e78f-437d-ab16-dab41116f940">


### **Step 4: Running the Application in Streamlit**

#### Run Streamlit with Custom Settings:
The CMD command starts Streamlit, instructing it to serve the application (app.py) on port ```5002```. By using ```--server.port=5002``` command, you’re explicitly setting the port, and ```--server.address=0.0.0.0``` ensures that Streamlit listens on all available network interfaces, allowing external access to the app from outside Docker.

```bash
docker run --rm -p 5002:5002 nemo_curator_image sh -c "streamlit run app.py --server.port=5002 --server.address=0.0.0.0 --server.baseUrlPath=/team2"
```

This command runs app.py on Streamlit, exposing it on port 5002 for browser access. Use the ```--server.baseUrlPath=/team2``` to specify a custom base URL path.

#### Custom Base URL Path:

The option ```--server.baseUrlPath=/team2``` sets a custom base URL for the app (e.g., ```http://localhost:5002/team2```). This path makes it easier to configure sub-routes when deploying multiple applications on the same host. It provides a convenient way for users to navigate directly to the ASR interface without conflicting with other running applications.

#### Open a browser and navigate to http://localhost:5002/team2 to interact with the ASR functionality in a user-friendly interface.

---

## **5. Troubleshooting**

### **Step 1: Verifying Installation**
Check whether NeMo is installed properly by opening an interactive terminal inside the container and running:

```bash
docker exec -it <8ba42b6ac65a893856c37939f4bee62cf64ae2f6372e53989c22272a8854aae5> /bin/bash
python -c "import nemo; print(nemo.__version__)"

```

### **Step 2: File Paths and Permissions**

Ensure that paths like NEMO_DATA_PATH and CURATOR_CONFIG are correctly set and accessible.

```bash
docker exec -it <8ba42b6ac65a893856c37939f4bee62cf64ae2f6372e53989c22272a8854aae5> ls /data/audio_files/

```

### **Step-3: Model Loading Issues**

Check the container logs for any issues with model loading or transcription:

```bash
docker logs <8ba42b6ac65a893856c37939f4bee62cf64ae2f6372e53989c22272a8854aae5>

```

### **Step-4: Rebuild Docker Image**

When you delete the docker container it deletes all the previous container data. Delete the current docker image, by using the below commands. Sometimes the new builds are ignored without proper building of docker container. So deleting and rebuilding helps in most of the cases.
```bash
docker stop <Container_ID>
```
<img width="885" alt="Screenshot 2024-10-13 at 11 31 51 PM" src="https://github.com/user-attachments/assets/52259a3d-6139-4872-9668-96cbac9b0e47">

Rebuild Docker Image: Once you delete the docker image, rebuild it with the below command and make sure you have the latest docker image.
```bash
docker build -t team2-app .
```
<img width="1098" alt="Screenshot 2024-10-13 at 11 25 59 PM" src="https://github.com/user-attachments/assets/1ac2f2ae-e983-4730-b554-55a1bca6ab4a">

Delete the current docker image and rebuild the latest image to avoid errors due to cache.