# Table of Content
1. [Requirements Installation](#Requirements Installation)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>

## 1. Requirements Installation
  * Python 3.10
  * Pip
  * FAISS
  * Mistral AI

  Install the required packages
  ```bash
     pip install langchain langchain-mistralai faiss-cpu python-dotenv
  ```
  
## 2. Environment setup
 Create an API key to authenticate requests to Mistral API using 
 following the cmd
 
 ```bash
    MISTRAL_API_KEY=<your-mistral-api-key>
 ```
 * Docker file
 ```bash
    # Use Python base image
    FROM python:3.9-slim

    # Set environment variables
    ENV PYTHONDONTWRITEBYTECODE=1
    ENV PYTHONUNBUFFERED=1

    # Set the working directory
    WORKDIR /app

    # Install system dependencies
    RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

    # Install Python dependencies
    COPY requirements.txt /app/
    RUN pip install --no-cache-dir -r requirements.txt

    # Copy application files
    COPY . /app/

    # Expose the chatbot port
    EXPOSE 5000

    # Command to run your chatbot
    CMD ["python", "app.py"]
 ```
 2. You can add mistral to your requirements.txt to install it with the other Python packages
 * requirements.txt
 ```bash
    streamlit
    jupyter
    mistral
 ```
![img1](https://github.com/user-attachments/assets/85813b27-4f7a-4df3-9536-91297935303a)
 
