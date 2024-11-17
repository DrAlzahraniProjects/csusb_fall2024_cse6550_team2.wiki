---

# Mistral for CSE Chatbot Wiki

## Sections
* [Installation](#installation)
* [Configuration](#configuration)
* [Implementation](#implementation)
* [Usage](#usage)
* [Troubleshooting](#troubleshooting)
* [Security Considerations](#security-considerations)
* [Version Control and Contributions](#version-control-and-contributions)

---

## Installation

#### Requirements for Windows:
- **Docker:**
  - **Minimum version:** Docker Desktop 4.0 or higher.
  - Ensure Docker is running with virtualization enabled.
  - **Verify Docker installation:**
    ```bash
    docker --version
    ``` 
    **Figure 1:** Docker Version Check for Windows
    ![Docker Version Check for Windows](https://github.com/user-attachments/assets/80945860-9902-4506-b00b-771cb5b4951b)

- **Windows Subsystem for Linux (WSL):**
  - **Minimum version:** WSL 2 is required. Ensure WSL 2 is enabled and configured by following [this guide](https://docs.microsoft.com/en-us/windows/wsl/install).
  - **Verify WSL version:**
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
    **Figure 2:** Homebrew Version Check
    ![Homebrew Version Check](https://github.com/user-attachments/assets/46e4a847-fa5b-491c-a43f-482dd9a36fad)

- **Miniconda:**
  - Ensure you're using Miniconda 4.11.0 or higher for Python 3.11 compatibility.
  - Verify the Miniconda version with:
    ```bash
    conda --version
    ```

### Step 1: Create a new Mamba Environment 
```bash
RUN mamba create -n team2_env python=3.10 -y
SHELL ["mamba", "run", "-n", "team2_env", "/bin/bash", "-c"]
```
**Figure 3:** Create Mamba Environment
![Create Mamba Environment](https://github.com/user-attachments/assets/e89659b7-f491-4a89-9ba4-fa9de209246c)

### Step 2: Add Command for Mistral AI Installation
In your Dockerfile, add:
```bash
RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
```

### Step 3: Update `requirements.txt` for Hugging Face Transformers
Ensure your `requirements.txt` file includes:
```bash
transformers>=4.0
```
> **Note:** If using GPUs, ensure Docker has GPU support configured for performance optimization.

---

## Configuration

### Step 1: Install Mistral Dependencies
Install additional dependencies for integrating Mistral AI:
```bash
pip install langchain-mistralai
```

### Step 2: Configure API Key
Securely store and load the API key from an `.env` file:
```bash
MISTRAL_API_KEY=
HF_TOKEN=
```
**Figure 4:** API Key Configuration
![API Key Configuration](https://github.com/user-attachments/assets/45d3f79c-ee2c-4cd6-b63c-725caafa7363)

### Step 3: Initialize the Mistral Model
For generating responses, initialize the Mistral model:
```python
def invoke_llm_for_response(query):
    """Generate a response with highlighted keywords and exclude sources if no information is provided."""
    llm = ChatMistralAI(model='open-mistral-7b', api_key=os.getenv("API_KEY"))
```
**Figure 5:** Mistral Model Initialization
![Mistral Model Initialization](https://github.com/user-attachments/assets/f9f26c50-5a04-4635-9444-9cd522fadad5)

#### Advanced Configuration
1. **Model Temperature and Max Tokens:** Adjust the temperature and max_tokens parameters to control the randomness and response length of the chatbot.
```python
model = ChatMistralAI(model='open-mistral-7b', temperature=0.7, max_tokens=150)
```
Explanation:
- **Temperature:** Controls randomness (0.0 for deterministic, 1.0 for more randomness).
- **Max Tokens:** Limits the response length to avoid excessively long outputs.

---

## Implementation

### Enhanced Explanation:
- **Temperature**: Controls the level of randomness in the response. A value of 0 means deterministic responses (the same response for the same input), while a value closer to 1 introduces more variation in the model’s answers. 
- **Max Tokens**: Limits the length of the response. This can be adjusted to ensure responses are concise or more elaborate, depending on the use case.

**Example**:  
```python
model = ChatMistralAI(model='open-mistral-7b', temperature=0.7, max_tokens=150)
```

In practice:
- Use **low temperature** for factual responses (e.g., technical explanations).
- Use **high temperature** for creative tasks (e.g., generating stories or ideas).

If no context is found, pass a generic fallback context to the LLM:
```python
if not selected_chunks:
        fallback_context = (
            "The context does not provide specific information relevant to the query. "
            "Generate a general response to help the user."
        )
        response = rag_chain.invoke({"context": fallback_context, "question": query})
        return format_response_with_highlights(response, [], [])
```
**Figure 6:** Fallback Context Implementation
![Fallback Context Implementation](https://github.com/user-attachments/assets/d3572267-3430-40d0-b495-0f88931fb46c)

---

## Usage

### Step 1: Initialize the Chatbot Environment
Ensure all dependencies, including `langchain-mistralai`, are installed and the `.env` file is properly configured with the API key.

### Step 2: Run the Chatbot Service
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

---

## Troubleshooting

### Docker Container Fails to Start:
Ensure that Docker is running properly. If the container isn't starting, check the logs with:
```bash
docker logs <container_name>
```
Common issues include missing Docker images or insufficient permissions.

### Missing Dependencies:
If dependencies are missing, ensure that the `requirements.txt` file is up-to-date and install them using:
```bash
pip install -r requirements.txt
```

### API Key Not Loading:
Check if the `.env` file is in the correct directory. Ensure it contains the correct keys and that you're loading the environment variables correctly:
```python
from dotenv import load_dotenv
load_dotenv()  # Ensure this is called before using the API key
```

### Model Response Delay:
Performance issues could be due to resource limitations. To monitor container performance, use:
```bash
docker stats
```

---

## Security Considerations

### API Key Security:
- **Environment Variables**: Store API keys in environment variables and load them using `dotenv`.
- **Encryption**: Consider encrypting sensitive information in the `.env` file or using a vault system for production environments.
- **HTTPS**: Always use HTTPS to securely transmit API keys.

### Docker Security:
1. **User Namespaces**: Enable user namespaces to ensure Docker containers run with minimal privileges.
2. **Limit Permissions**: Use the least privilege principle by restricting containers to only the necessary resources.
3. **Regular Updates**: Regularly update Docker images to include the latest security patches. For example:
   ```bash
   docker pull <image_name>:latest
   ```

---

## Version Control and Contributions

### Versioning:
To view the current version of the repository:
```bash
git describe --tags
```

### Contributing:
1. Fork the repository.
2. Create a new branch for your changes.
3. Write unit tests for any new functionality.
4. Submit a pull request with a clear description of your changes.

---