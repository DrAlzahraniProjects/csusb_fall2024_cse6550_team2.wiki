# Table of content

1. [Installation](#installation)  
2. [Configuration](#configuration)  
3. [Implementation](#implementation)  
4. [Usage](#usage)  
5. [Troubleshooting](#troubleshooting)

---

## **1. Installation**
Docker Scout is integrated into Docker Desktop, which is compatible with Windows, macOS, and Linux. Below are detailed installation instructions for each platform.
### **For Windows:**
1. Visit the [Docker Scout Releases](https://github.com/docker/scout/releases).. 
2. Download the latest installer file (`Docker-Scout-Setup.exe`).
3. Run the downloaded file to install Docker Scout.
4. After installation, open Command Prompt and verify the installation by running:
   ```bash
   docker-scout --version
   ```
    Expected Output: 
   ```bash
   Docker Scout version 1.2.3
   ```
### **For macOS:**
You can install Docker Scout using Homebrew or manually download and install it.

**Option 1: Homebrew Installation**
1. Open Terminal and run the following commands:
   ```bash
   brew tap docker/scout
   brew install docker-scout
   ```
2. Verify the installation by checking the version:
   ```bash
   docker-scout --version
   ```
    Expected Output: 
   ```bash
   Docker Scout version 1.2.3
   ```
**Option 2: Manual Installation**
1. Visit the [Docker Scout Releases](https://github.com/docker/scout/releases) page.
2. Download the `.dmg` file for the latest release.
3. Open the downloaded `.dmg` file and move the application to your Applications folder.
4. Verify the installation in Terminal:
   ```bash
   docker-scout --version
   ```
   Expected Output: 
   ```bash
   Docker Scout version 1.2.3
   ```

### **For Linux:**
1. Ensure Docker is installed and running:
   ```bash
   docker --version
   ```
2. Update your package lists to ensure you have the latest updates:
   ```bash
   sudo apt-get update
   ```
3. Download Docker Scout (replace <version> with the latest version from [Docker Scout Releases](https://github.com/docker/scout/releases)):
   ```bash
   wget https://github.com/docker/scout/releases/download/<version>/docker-scout_<version>_amd64.deb
   sudo dpkg -i docker-scout_<version>_amd64.deb
   ```
4. Verify the installation:
   ```bash
   docker-scout --version
   ```
   Expected Output: 
   ```bash
   Docker Scout version 1.2.3
   ```
---

## **2. Configuration**

Before configuring Docker Scout, ensure you have the following:

1. **Docker Scout Installed**: Make sure Docker Scout is already installed on your system.
2. **Docker Engine Running**: Docker Scout requires the Docker Engine to be running. Verify by executing:
   ```bash
   docker-scout --version
   ```

### **Windows:**
1. Edit  `Docker\scout\config.yaml`:

   ```yaml
   enableTelemetry: true
   updateFrequency: daily
   scanOnBuild: true
   ```
2. Authentication:
   ```yaml
   apiKey: YOUR_API_KEY_HERE
   ```
3. Set environment variables in PowerShell:
   ```powershell
   $env:DOCKER_SCOUT_API_KEY = "YOUR_API_KEY_HERE"
   ```

### **macOS:**
1. Modify  `~/Library/Application Support/Docker/scout/config.yaml`:
   
   ```yaml
   enableTelemetry: true
   updateFrequency: daily
   scanOnBuild: true
   ```
2. Authentication:
   ```yaml
   apiKey: YOUR_API_KEY_HERE
   ```
3. Set environment variables in your shell profile (`~/.zshrc` or `~/.bash_profile`):
   ```bash
   export DOCKER_SCOUT_API_KEY="YOUR_API_KEY_HERE"
   ```

### **Linux:**
1. Update the config file located at `~/.docker/scout/config.yaml`:
   ```yaml
   enableTelemetry: true
   updateFrequency: daily
   scanOnBuild: true
   ```
2. Authentication:
   ```yaml
   apiKey: YOUR_API_KEY_HERE
   ```
3. Add environment variables in `.bashrc` or `.zshrc`:
   ```bash
   export DOCKER_SCOUT_API_KEY="YOUR_API_KEY_HERE"
   ```

---

## **3. Implementation**

### **Create a Dockerfile**

Create a `Dockerfile` to set up the environment and install Docker Scout:

```dockerfile
FROM python:3.10-slim
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y wget
RUN pip install docker-scout
COPY config.yaml /etc/docker/scout/config.yaml
```

### **Build the Docker Image**

Run the following command in the terminal to build the Docker image:

```bash
docker build -t docker-scout-image .
```

### **Run the Docker Container**

To run the Docker container, use the following command:

```bash
docker run -d --name docker-scout-container docker-scout-image
```

---

## **4. Usage**

### **Common Docker Scout Commands**

1. **Check Docker Scout Version**:
   ```bash
   docker-scout --version
   ```
   This command displays the currently installed version of Docker Scout.
   Example output:
   ```bash
   Docker Scout version 1.2.3
   ```

2. **Run Docker Scout**:
   ```bash
   docker-scout scan --all
   ```
   The `docker-scout scan --all` command scans all available Docker images for security vulnerabilities and optimization opportunities.

3. **View Docker Scout Logs**:
   ```bash
   docker-scout logs
   ```
   This command displays logs from the Docker Scout container, useful for debugging or checking the status of recent scans.

### **Accessing Docker Scout Interface**

If Docker Scout provides a web interface, you can access it via your web browser at `http://localhost:5000` or the port you have configured.
![WhatsApp Image 2024-10-12 at 01 40 05_8274f06b](https://github.com/user-attachments/assets/6c163999-3a95-40ac-bb65-65f715c3c790)
![WhatsApp Image 2024-10-12 at 01 40 06_a7d2b412](https://github.com/user-attachments/assets/a862c628-2361-4f9c-88aa-d38057c2dccf)
![WhatsApp Image 2024-10-12 at 01 40 06_a25b0970](https://github.com/user-attachments/assets/0d074937-7afb-430d-b510-fccda4c2670b)
![WhatsApp Image 2024-10-12 at 01 40 06_3c837e89](https://github.com/user-attachments/assets/3b19fbde-b94e-4dcc-857d-864184f243da)
![WhatsApp Image 2024-10-12 at 01 40 05_cc7775ce](https://github.com/user-attachments/assets/12efe8a3-dfed-4290-81b0-c828596d815c)
![WhatsApp Image 2024-10-12 at 01 40 06_b51f1b90](https://github.com/user-attachments/assets/31fd6ef0-56fa-44dc-a2b6-4b214178d8ac)
![WhatsApp Image 2024-10-12 at 01 40 06_54da663a](https://github.com/user-attachments/assets/726c7eb1-bda7-48c5-880b-9f71d0f3bf20)
![WhatsApp Image 2024-10-12 at 01 40 07_63f3450b](https://github.com/user-attachments/assets/f258bf3f-1139-4091-958c-ce0d33c37f22)
![WhatsApp Image 2024-10-12 at 01 40 07_fe3be4d5](https://github.com/user-attachments/assets/b254ddc6-4cae-478d-9996-0d7bd858a74e)
![WhatsApp Image 2024-10-12 at 01 40 07_d82e7b1d](https://github.com/user-attachments/assets/51edbb9d-285d-4548-a1ed-607764bdf719)

---

## **5. Troubleshooting**

### **Common Issues:**

1. **Docker Scout Installation Issues**:  
   If you encounter issues during installation, ensure you have the correct permissions and environment:
   ```bash
   pip check
   ```

2. **Configuration Errors**:  
   If there are errors with Docker Scout, verify the YAML configuration file format:
   ```bash
   cat /etc/docker/scout/config.yaml
   ```

3. **Testing Installed Libraries**:  
   To check if Docker Scout is correctly installed, access the container:
   ```bash
   docker exec -it <container_name> /bin/bash
   ```