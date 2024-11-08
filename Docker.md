
* [Installation](#Installation)
* [Configuration](#Configuration)
* [Implementation](#Implementation)
* [Usage](#Usage)
* [Troubleshooting](#Troubleshooting)

---

## **1. Installation**

### **Docker Setup on macOS**

1. **Download Docker Desktop**  
   - Get it from the official [Docker Desktop page](https://www.docker.com/products/docker-desktop).

2. **Install Docker Desktop**  
   - Open the `.dmg` file, drag Docker to the **Applications** folder, and follow the setup instructions.

3. **Verify Installation**  
   - Run the following command:  
     ```
     docker --version
     ```

---

## **2. Configuration**

### **Docker Daemon Settings**

1. Access **Preferences > Docker Engine** in Docker Desktop to edit settings like CPU, memory, and disk allocation.

### **Useful Docker Commands:**

- **Start Docker Daemon** (if not automatically running):  
  ```
  open -a Docker
  ```

- **Check Docker Daemon Status**:  
  ```
  docker info
  ```

---

## **3. Implementation**

### **Role of Docker in My Project**

1. **Create Dockerfile**  
   This is the Dockerfile used in the project:

   ```dockerfile
   FROM python:3.10-slim
   WORKDIR /app
   COPY requirements.txt /app/requirements.txt
   RUN pip install -r requirements.txt
   COPY . /app
   ENTRYPOINT ["python"]
   CMD ["app.py"]
   ```
<img width="1430" alt="Screenshot 2024-10-21 at 4 42 46 PM" src="https://github.com/user-attachments/assets/063fa3e7-c25d-458e-a52d-42d995be502e">

2. **Build Docker Image**  
   Use the following command to build the Docker image for the app:
   ```
   docker build -t team2-app .
   ```
<img width="1407" alt="Screenshot 2024-10-21 at 2 27 37 PM" src="https://github.com/user-attachments/assets/55f8acd4-281f-4a66-a681-70933be32df5">

3. **Run Docker Container**  
   To run the container:
   ```
   docker run -d -p 5000:5000 team2-app
   ```
   This exposes the app on port 5000.
<img width="1427" alt="Screenshot 2024-10-21 at 2 27 54 PM" src="https://github.com/user-attachments/assets/ff70ee8a-22ab-4dcf-b862-e9971207a6ab">

4. **Container is running in the docker app**

<img width="1261" alt="Screenshot 2024-10-21 at 2 28 32 PM" src="https://github.com/user-attachments/assets/9702f721-ed9a-4cde-a142-668ae892e03e">
<img width="1255" alt="Screenshot 2024-10-21 at 2 28 18 PM" src="https://github.com/user-attachments/assets/5f95d33b-839d-4300-9160-7feacf5f3442">

5. **Application is running on http://localhost:5002/team2/**

<img width="1438" alt="Screenshot 2024-10-21 at 9 41 21 PM" src="https://github.com/user-attachments/assets/36d4dd53-7ed2-4e3a-b8b6-93c2f20a6ef6">

---

## **4. Usage**

### **Common Docker Commands in Project**

- **List Running Containers**:  
  ```
  docker ps
  ```

- **Stop a Container**:  
  ```
  docker stop <container_id>
  ```

- **Remove a Container**:  
  ```
  docker rm <container_id>
  ```

- **Check Logs of a Container**:  
  ```
  docker logs <container_id>
  ```

---

## **5. Troubleshooting**

### **Common Issues Faced:**

- **Docker Daemon Not Running**  
  Solution: Restart Docker Desktop or run:  
  ```
  open -a Docker
  ```

- **Port Already in Use**  
  Solution: Use a different port when running:  
  ```
  docker run -d -p 5001:5000 team2-app
  ```

- **Permission Errors**  
  Solution: Adjust user permissions with:  
  ```
  docker run --user $(id -u):$(id -g) -v $(pwd):/app team2-app
  ```

- **Increase Resources**  
  Solution: Adjust memory and CPU in **Preferences > Resources**.

---