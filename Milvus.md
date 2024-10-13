## Contents
1. [Milvus Background](#Installation)<br/>
2. [Implementation Details](#Implementation)<br/>
2. [Configuration](#Configuration)<br/>
3. [Troubleshooting](#Troubleshooting)<br/>
4. [Usage](#IntegratingData)<br/>

## 1. Milvus Background

Milvus is an open-source vector database designed for scalable similarity search and analytics. This document presents a comprehensive guide on integrating Milvus with a Streamlit-based chatbot application. The chatbot leverages advanced natural language processing models from Hugging Face to provide meaningful responses based on user queries. The integration facilitates efficient storage, retrieval, and management of high-dimensional vector embeddings, enhancing the chatbot's ability to understand and respond accurately. This guide covers the system architecture, implementation details, deployment strategies, and best practices to ensure a robust and scalable application.

### 1.1 Installation

The Milvus distribution standalone, comprising three services—etcd, minio, and standalone—was obtained via Docker Images from https://milvus.io/, and we used those images to deploy Milvus in our project. One dockerfile, docker.compose.yaml, has been composed in order to guarantee that the current service (creating a Docker file separately) is introduced as an application. Consequently, every service is powered by a single docker file.

<img width="958" alt="image" src="https://github.com/user-attachments/assets/6159ba20-f0db-4ad4-a555-309e56112bb6">

### 1.2 To build and launch the docker file, use the command

 ```
   docker-compose up --build -d
   ```  
### 1.3 A screen grab of the build as it appears in the CLI 

<img width="930" alt="image" src="https://github.com/user-attachments/assets/e94d6027-f2c7-491a-b37b-1918f34efa56">

## 2. Implementation Details
### 2.1 Installation of pymilvus Client to access the Milvus Server

<img width="937" alt="image" src="https://github.com/user-attachments/assets/50f2b35f-8b1f-41fd-bcb7-eb9423740080">

### 2.1 Code Walkthrough

#### 2.1.1 Milvus Connection and Collection Setup

<img width="818" alt="image" src="https://github.com/user-attachments/assets/9da13762-aa5b-407d-9e4b-cf2cc0d31461">

### 3. Configuration Setup

* **docker-compose.yml**: Defines and manages the multi-container setup.
* **.env.local and .env.prod**: Store environment-specific variables like MILVUS_HOST, MILVUS_PORT, and HUGGINGFACE_TOKEN.
* **config.toml**: Configures Streamlit settings to enable auto-reload and set server parameters.

### 4. Troubleshooting

#### 4.1 Security Considerations

* **HTTPS Configuration**: Serve the Streamlit app over HTTPS, especially in production, using reverse proxies like Apache or Nginx.

#### 4.2 Performance Optimization

* **Indexing in Milvus**: Choosing appropriate indexing parameters (IVF_FLAT, nlist, nprobe) based on dataset size and query requirements.

<img width="467" alt="image" src="https://github.com/user-attachments/assets/6d95b93c-8154-4dcb-a944-f0818c0a73ea">

#### 4.3 Monitoring and Logging

<img width="936" alt="image" src="https://github.com/user-attachments/assets/d7733141-481a-40a3-826c-d015b4481ef1">

### 5. Usage

```
def insert_data(collection, texts, model):
    # Encode texts to get embeddings
    embeddings = model.encode(texts).tolist()

    # Prepare data for insertion
    data = [
        texts,
        embeddings
    ]

    # Insert data into Milvus
    collection.insert(data)
    print(f"Inserted {len(texts)} records into '{collection.name}'.")

```