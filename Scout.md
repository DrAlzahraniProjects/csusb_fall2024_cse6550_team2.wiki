[Installation](#Installation)<br/>
[configuration](#configuration)<br/>
[Implementation](#Implementation)<br/>
[Usage](#Usage)<br/>
[Troubleshooting](#Troubleshooting)<br/>

## Installation
**Windows:**
1. Visit the Docker Scout Releases page.
2. Download the latest installer (`Docker-Scout-Setup.exe`).
3. Open Command Prompt and run:
##
       docker-scout --version

**macOS:**
1. Open Terminal, run:
## 
      brew tap docker/scout
      brew install docker-scout
2. For manual installation, download the .dmg file from Docker Scout Releases, move it to Applications, and check with:
##
      docker-scout --version

**Linux:**
1. Ensure package lists are updated:
##
     sudo apt-get update
2. Start and enable Docker:
##
     sudo systemctl start docker
     sudo systemctl enable docker
3. Download and install Docker Scout using wget, replacing <version> with the desired version number:
##
     wget https://github.com/docker/scout/releases/download/<version>/docker-scout_<version>_amd64.deb
     sudo dpkg -i docker-scout_<version>_amd64.deb
4. Verify the installation:
##
     docker-scout --version
      
## Configuration

Before configuring Docker Scout, ensure you have the following
1. Docker Scout Installed: Make sure Docker Scout is already installed on your system
2. Docker Engine Running: Docker Scout requires the Docker Engine to be running. 
3. Verify by executing using following command in command prompt
##
     docker-scout --version

**Windows:**

1.Edit Docker\scout\config.yaml:
##
     enableTelemetry: true
     updateFrequency: daily
     scanOnBuild: true

2. Authentication:
##
     apiKey: YOUR_API_KEY_HERE

3. Set environment variables in PowerShell:
##
     $env:DOCKER_SCOUT_API_KEY = "YOUR_API_KEY_HERE"

**macOS:**
1. Modify ~/Library/Application Support/Docker/scout/config.yaml with the following settings:
##
     enableTelemetry: true
     updateFrequency: daily
     scanOnBuild: true

2. Authentication:
##
     apiKey: YOUR_API_KEY_HERE


3.Set environment variables in your shell profile (~/.zshrc or ~/.bash_profile):
##
     export DOCKER_SCOUT_API_KEY="YOUR_API_KEY_HERE"

**Linux:**
1. Update the config file located at ~/.docker/scout/config.yaml:
##
     enableTelemetry: true
     updateFrequency: daily
     scanOnBuild: true

2. Authentication:
##
     apiKey: YOUR_API_KEY_HERE

3. environment variables in .bashrc or .zshrc:
##
     export DOCKER_SCOUT_API_KEY="YOUR_API_KEY_HERE"

## Implementation
## Usage
## Troubleshooting

