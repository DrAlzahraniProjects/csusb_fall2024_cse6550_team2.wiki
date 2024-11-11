---

# Mistral for CSE Chatbot Wiki

## Sections
* [Installation](#installation)
* [Configuration](#configuration)
* [Implementation](#implementation)
* [Usage](#usage)
* [Troubleshooting](#troubleshooting)
* [Validation](#validation)
* [Security Considerations](#security-considerations)
* [Version Control and Contributions](#version-control-and-contributions)
* [Advanced Usage](#advanced-usage)

---

## Installation

#### Requirements for Windows:
- **Docker:**
  - **Minimum version:** Docker Desktop 4.0 or higher is recommended for Windows users.
  - Ensure Docker is set up and running with virtualization enabled. For troubleshooting Docker setup on Windows, refer to the official Docker troubleshooting guide.
  - **Verify Docker installation:** Run the following command to check if Docker is installed correctly:
    ```bash
    docker --version
    ```

- **Windows Subsystem for Linux (WSL):**
  - **Minimum version:** WSL 2 is required for compatibility with Docker. Ensure WSL 2 is enabled and configured. Refer to [this guide](https://docs.microsoft.com/en-us/windows/wsl/install) for setting up WSL 2.
  - **Verify WSL version:** Run the following command to confirm your WSL version:
    ```bash
    wsl --list --verbose
    ```

#### Requirements for macOS:
- **Homebrew:**
  - **Minimum version:** Homebrew 3.0 or higher.
  - Ensure Homebrew is installed by running:
    ```bash
    brew --version
    ```

- **Miniconda:**
  - Ensure you're using Miniconda 4.11.0 or higher for Python 3.11 compatibility.
  - You can verify the Miniconda version with:
    ```bash
    conda --version
    ```

### Step 1: Create a Mamba Environment for Mistral AI
```bash
mamba create -n mistral_env python=3.11
conda activate mistral_env
```

### Step 2: Add Command for Mistral AI Installation
In your Dockerfile, add:
```bash
RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
```

### Step 3: Update requirements.txt for Hugging Face Transformers
Ensure your `requirements.txt` file includes:
```bash
transformers>=4.0
```
> **Note:** If using GPUs, ensure Docker has GPU support configured for performance optimization.

---

## Installation for Linux

### Requirements:
- **Docker:** Install Docker using the following commands:
  ```bash
  sudo apt update
  sudo apt install docker.io
  ```

- **Install Docker Compose:**  
  ```bash
  sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
  sudo chmod +x /usr/local/bin/docker-compose
  ```

- **Verify Docker and Docker Compose installation:**
  ```bash
  docker --version
  docker-compose --version
  ```

### Step 1: Setup Docker Environment
Ensure Docker and Docker Compose are running. Start Docker service if necessary:
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Step 2: Create Mamba Environment and Install Dependencies
```bash
mamba create -n mistral_env python=3.11
conda activate mistral_env
mamba install mistral -c conda-forge
```

---

## Configuration

### Step 1: Install Mistral Dependencies
Install additional dependencies such as `langchain-mistralai` by running:
```bash
pip install langchain-mistralai
```

### Step 2: Configure API Key
Securely store and load the API key from an `.env` file:
```bash
from dotenv import load_dotenv
load_dotenv()
MISTRAL_API_KEY = "your_mistral_api_key"
```

### Step 3: Initialize the Mistral Model
Set up the Mistral model for generating responses:
```python
from langchain_mistralai.chat_models import ChatMistralAI
model = ChatMistralAI(model='open-mistral-7b')
```

#### Advanced Configuration
1. **Model Temperature and Max Tokens:** Adjust the temperature and max_tokens parameters to control the randomness and response length of the chatbot.
```python
model = ChatMistralAI(model='open-mistral-7b', temperature=0.7, max_tokens=150)
```
Explanation:
- **Temperature:** Controls randomness (0.0 for deterministic, 1.0 for more randomness).
- **Max Tokens:** Limits the response length to avoid excessively long outputs.

2. **API Request Handling:** Handle timeouts and retries for robust integration:
```python
import requests
from requests.exceptions import Timeout

def fetch_data_from_api(url):
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        return response.json()
    except Timeout:
        print("Request timed out")
    except requests.exceptions.RequestException as e:
        print(f"API request failed: {e}")
```

---

## Implementation

### Query Handling with `query_rag` Function
Use Mistral AI to process user queries through a retrieval-augmented generation (RAG) approach. Here’s a breakdown of how the `query_rag` function works:

```python
def query_rag(query):
    # Load the Mistral model for query processing
    model = ChatMistralAI(model='open-mistral-7b')
    print("Mistral Model Loaded")

    # Load the vector store from an existing database or index
    vector_store = load_existing_db(uri=MILVUS_URI)  # URI points to the database or search index
    
    # Convert the vector store into a retriever
    retriever = vector_store.as_retriever()
    
    # Create a prompt combining context and query
    prompt = create_prompt()
    
    # Build document chain to process query with context
    document_chain = create_stuff_documents_chain(model, prompt)
    
    # Create retrieval chain
    retrieval_chain = create_retrieval_chain(retriever, document_chain)

    # Invoke retrieval chain and generate response
    response = retrieval_chain.invoke({"input": f"{query}"})
    
    # Return the generated answer and metadata source
    return response["answer"], response["context"][0].metadata["source"]
```

#### Enhanced Explanation:
1. **Mistral Model Initialization:** 
   - The `ChatMistralAI` model is initialized with `open-mistral-7b`, which is fine-tuned for conversational tasks and processing user input.
   
2. **Vector Store & Retriever:**
   - The vector store (e.g., Milvus or another search index) stores pre-processed data for similarity searches. The retriever fetches the most relevant documents.
   
3. **Prompt & Document Chain:**
   - The prompt combines context from the retrieved documents with the query to ensure the chatbot generates contextually relevant responses.
   
4. **Error Handling & Robustness:** 
   - In case of failures (e.g., missing context or retrieval issues), add appropriate fallback mechanisms such as retry logic or informative error messages.

---

## Usage

### Step 1: Initialize the Chatbot Environment
Ensure all dependencies, including `langchain-mistralai`, are installed and the `.env` file is properly configured with the API key.

### Step 2: Start the Chatbot Service
Run the main script to start the chatbot service:
```bash
python start_chatbot_service.py
```

### Step 3: Interact with the Chatbot
Once the service is running, users can query the chatbot.

#### Example Queries:
- **Basic Query:**  
  Query: "What are the core courses in the CSE major?"  
  Response: "The core courses include 'Intro to Programming,' 'Data Structures and Algorithms,' and 'Discrete Mathematics.'"

- **Edge Case:**  
  Query: "What is quantum computing?"  
  Response: "I don't have information on quantum computing. Please refer to the Physics Department."

- **Complex Query:**  
  Query: "What are the prerequisites for Data Structures, and what textbooks do you recommend?"  
  Response: "Prerequisites include 'Intro to Programming.' Recommended books: 'Introduction to Algorithms' by Cormen."

- **Performance Under Load:**  
  Multiple simultaneous queries should be handled without delay:
  - User 1: "Difference between Algorithms and Data Structures?"
  - User 2: "Can I learn AI from the CSE department?"

#### Advanced Customization:
Modify response behavior with parameters:
```python
model = ChatMistralAI(model='open-mistral-7b', temperature=0.5, max_tokens=200)
```
- **Temperature:** Controls randomness (0.0 for deterministic).
- **Max Tokens:** Limits the response length.

---

## Troubleshooting

### Common Issues and Solutions

- **Docker Container Fails to Start:**  
  Ensure Docker is properly configured. Check logs with:
  ```bash
  docker logs <container_name>
  ```

- **Missing Dependencies:**  
  Ensure all dependencies in `requirements.txt` are installed:
  ```bash
  pip install -r requirements.txt
  ```

- **API Key Not Loading:**  
  Ensure the `.env` file is in the correct directory and the

 key is correctly formatted. Use `load_dotenv()` to load the key.

- **Model Response Delay:**  
  Ensure that the Docker container has adequate resources (memory/CPU). Monitor system performance with:
  ```bash
  docker stats
  ```

---

## Validation

### Step 1: Verify Mistral AI Installation
To ensure Mistral AI is properly installed, run the following command to test if the model is accessible:
```bash
python -c "from langchain_mistralai.chat_models import ChatMistralAI; model = ChatMistralAI(model='open-mistral-7b'); print(model)"
```

If the command returns a model object without errors, the installation is successful.

### Step 2: Run a Test Query
To further validate, run a simple test query:
```python
query = "What is the capital of France?"
response, source = query_rag(query)
print(response)
```
If the response is generated without errors, then the setup is complete.

---

## Security Considerations

### API Key Security:
It’s essential to store your API keys securely. Here are some best practices:
1. Use environment variables (as shown with `dotenv` in the configuration section).
2. Encrypt your `.env` files if possible or store them in secure vaults for production environments.
3. Always use HTTPS when transmitting API keys or other sensitive data.

### Docker Security:
1. Limit container permissions using Docker's user namespaces.
2. Run containers with the least privilege principle.
3. Regularly update Docker images to ensure vulnerabilities are patched.

---

## Version Control and Contributions

### Versioning:
Ensure to specify the version of the software you are working with. You can view the current version with:
```bash
git describe --tags
```

### Contributing:
To contribute to the project, follow these guidelines:
1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Write tests for any new functionality.
4. Submit a pull request describing your changes.
5. Ensure your code adheres to the project's coding standards and passes all tests.

### Issue Tracking:
If you encounter any bugs or have feature requests, please create an issue on the GitHub repository. Make sure to provide detailed information for effective issue resolution.

---
