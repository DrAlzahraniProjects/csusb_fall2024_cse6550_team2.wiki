---

# Mistral for CSE Chatbot Wiki

## Sections
* [Installation](#installation)
* [Configuration](#configuration)
* [Implementation](#implementation)
* [Usage](#usage)
* [Troubleshooting](#troubleshooting)

---

## Installation

#### Requirements for Windows:
- **Docker:**
  - **Minimum version:** Docker Desktop 4.0 or higher is recommended for Windows users. <img width="640" alt="Screenshot 2024-11-17 at 8 10 11 AM" src="https://github.com/user-attachments/assets/65789190-77a7-4817-b0b5-75af9e4d0e3c">

  - Ensure Docker is set up and running with virtualization enabled. For troubleshooting Docker setup on Windows, refer to the official Docker troubleshooting guide.
  - **Verify Docker installation:** Run the following command to check if Docker is installed correctly:
    ```bash
    docker --version
    ``` 
     <img width="565" alt="Screenshot 2024-11-17 at 8 13 44 AM" src="https://github.com/user-attachments/assets/80945860-9902-4506-b00b-771cb5b4951b">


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
     <img width="557" alt="Screenshot 2024-11-17 at 8 16 43 AM" src="https://github.com/user-attachments/assets/46e4a847-fa5b-491c-a43f-482dd9a36fad">

- **Miniconda:**
  - Ensure you're using Miniconda 4.11.0 or higher for Python 3.11 compatibility.
  - You can verify the Miniconda version with:
    ```bash
    conda --version
    ```

### Step 1: Create a new Mamba Environment 
```bash
RUN mamba create -n team2_env python=3.10 -y
SHELL ["mamba", "run", "-n", "team2_env", "/bin/bash", "-c"]
```
<img width="570" alt="Screenshot 2024-11-17 at 8 26 32 AM" src="https://github.com/user-attachments/assets/e89659b7-f491-4a89-9ba4-fa9de209246c">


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
  RUN arch=$(uname -m) && \
	if [ "${arch}" = "x86_64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh" -O miniforge.sh; \
	elif [ "${arch}" = "aarch64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh" -O miniforge.sh; \
	else \
		echo "Unsupported architecture: ${arch}"; \
		exit 1; \
	fi && \
	bash miniforge.sh -b -p /opt/miniforge && \
	rm miniforge.sh
  ```
    <img width="1010" alt="Screenshot 2024-11-17 at 8 40 58 AM" src="https://github.com/user-attachments/assets/d848c429-e40f-4654-b655-f877a2175b1a">


- **Verify Docker and Docker Compose installation:**
  ```bash
  docker --version
  ```
    <img width="565" alt="Screenshot 2024-11-17 at 8 13 44 AM" src="https://github.com/user-attachments/assets/ed5a0220-ccba-4c8b-8c65-5e81a6cb8c2a">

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
MISTRAL_API_KEY=
HF_TOKEN=
```
<img width="371" alt="Screenshot 2024-11-17 at 8 46 26 AM" src="https://github.com/user-attachments/assets/45d3f79c-ee2c-4cd6-b63c-725caafa7363">

### Step 3: Initialize the Mistral Model
Set up the Mistral model for generating responses:
```python
def invoke_llm_for_response(query):
    """Generate a response with highlighted keywords and exclude sources if no information is provided."""
    llm = ChatMistralAI(model='open-mistral-7b', api_key=os.getenv("API_KEY"))
```
<img width="825" alt="Screenshot 2024-11-17 at 8 49 23 AM" src="https://github.com/user-attachments/assets/f9f26c50-5a04-4635-9444-9cd522fadad5">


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

### If no context is found, pass a generic fallback context to the LLM
Use Mistral AI to process user queries through a retrieval-augmented generation (RAG) approach. Here’s a breakdown of how the `query_rag` function works:

```python
if not selected_chunks:
        fallback_context = (
            "The context does not provide specific information relevant to the query. "
            "Generate a general response to help the user."
        )
        response = rag_chain.invoke({"context": fallback_context, "question": query})
        # Do not include sources in the response
        return format_response_with_highlights(response, [], [])

    # Generate the response using the retrieved context
    response = rag_chain.invoke({"context": context, "question": query})

    # Define fallback phrases to exclude sources
    fallback_phrases = [
        "The context does not provide information",
        "The context does not provide specific information",
        "you may want to visit the university's official website"
    ]
```
<img width="654" alt="Screenshot 2024-11-17 at 8 52 25 AM" src="https://github.com/user-attachments/assets/d3572267-3430-40d0-b495-0f88931fb46c">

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
