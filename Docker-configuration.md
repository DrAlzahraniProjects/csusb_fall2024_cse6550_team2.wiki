# Welcome to the docker configuration wiki

## Quick Links
- [Docker role in the projec](#Docker role in the projec)
- [Structured breakdown of Dockerfile configuration](#Structured breakdown of Dockerfile configuration)
- [Prerequisites for Docker](#Prerequisites for Docker)

---

**Docker role in the project**

* Environment Consistency: Docker ensures that the application runs in the same environment regardless of the underlying operating system. This minimizes the "it works on my machine" problem by providing a uniform setup for development, testing, and production.

* Dependency Management: By using a Docker container, you can specify all the required libraries and dependencies in the requirements.txt and Dockerfile.This makes it easy to install everything the application needs without conflicts.

* Isolation: Each Docker container runs in isolation, allowing you to develop and test the chatbot without affecting other applications or services on your system.

* Scalability: Docker containers can be easily scaled up or down based on demand. This is particularly useful for your chatbot, as it may need to handle varying levels of traffic.

* Simplified Deployment: Once your application is containerized, deploying it to different environments (like staging or production) becomes much simpler. You can just run the same Docker image on any machine that supports Docker.

* Version Control: Docker images can be versioned, making it easy to roll back to previous versions if needed.

* Collaboration: Using Docker allows team members to quickly replicate the development environment on their machines, facilitating collaboration and onboarding for new developers.

Overall, Docker helps streamline development, improve reliability, and simplify the deployment process for your chatbot project.

**Structured breakdown of Dockerfile configuration:**

* Base Image:
  FROM python:3.11-slim
  Purpose: Starts with a minimal environment based on Python 3.11, which reduces the image size while providing the necessary Python runtime.

* Environment Variables:
  ENV DEBIAN_FRONTEND=noninteractive
  ENV PYTHONUNBUFFERED=1
  ENV PYTHONDONTWRITEBYTECODE=1
  DEBIAN_FRONTEND: Prevents interactive prompts during package installations, facilitating automated builds.
  PYTHONUNBUFFERED: Ensures Python outputs are sent directly to the terminal without being buffered, making logs more real-time.
  PYTHONDONTWRITEBYTECODE: Prevents the creation of .pyc files, saving space in the image.

* Working Directory:
  WORKDIR /app
  Purpose: Sets /app as the working directory, where all subsequent commands will be executed.

* Package Installation:
  RUN apt-get update && apt-get install -y wget bzip2 ca-certificates && rm -rf /var/lib/apt/lists/*
  Purpose: Updates the package list and installs essential packages (wget, bzip2, ca-certificates). The cleanup step reduces the final image size.

* Mamba Forge Installation:
  RUN arch=$(uname -m) && \
  if [ "${arch}" = "x86_64" ]; then \
     wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O mambaforge.sh; \
  elif [ "${arch}" = "aarch64" ]; then \
     wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh" -O mambaforge.sh; \
  else \
     echo "Unsupported architecture: ${arch}"; \
     exit 1; \
  fi && \
  bash mambaforge.sh -b -p /opt/mambaforge && \
  rm mambaforge.sh
  Architecture Check: Detects the architecture of the machine (e.g., x86_64 or aarch64) and downloads the appropriate Mambaforge installer.
  Mamba Forge Installation: Installs Mamba Forge in the specified directory (/opt/mambaforge) and removes the installer script afterward.

* Update PATH:
  ENV PATH=/opt/mambaforge/bin:$PATH
  Purpose: Adds Mambaforge’s bin directory to the PATH, enabling the use of its commands directly in the shell.

* Shell Configuration:
  SHELL ["mamba", "run", "-n", "team3_env", "/bin/bash", "-c"]
  Purpose: Sets the shell to run commands within the specified conda environment (team3_env).

* Requirements File:
  COPY requirements.txt /app/requirements.txt
  Purpose: Copies the requirements.txt file into the container for package installation.

* Install Python Packages:
  RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
  Purpose: Installs the Python packages specified in requirements.txt and cleans up to reduce the image size.

* Copy Application Code:
  COPY . /app
  Purpose: Copies the entire application codebase into the /app directory in the container.

* Port Exposure:
  EXPOSE 5003
  Purpose: Exposes port 5003, indicating that the application will listen on this port for incoming traffic.

* Final Environment Configuration:
  ENV PATH=/opt/mambaforge/envs/team3_env/bin:$PATH
  Purpose: Updates the PATH again to include the bin directory of the created conda environment.

* Entry Point and Command:
  ENTRYPOINT ["python"]
  CMD ["app.py"]
  Entry Point: Sets python as the default executable.
  Command: Specifies app.py as the default argument to the Python interpreter, meaning the application will start by running this script.

**Prerequisites for Docker:**

* Docker Engine:
The core component required to build, run, and manage Docker containers.
Available for various platforms (Windows, macOS, Linux).

* Python:
Ensure Python is installed for developing the application inside the Docker container.
You'll typically use a Python base image in your Dockerfile

* Mamba:
A fast package manager compatible with conda. If using Mamba in your Docker setup, you'll need to include it in your Dockerfile

* Version Control System:
Git: For managing your Dockerfiles and application code, facilitating collaboration through platforms like GitHub.