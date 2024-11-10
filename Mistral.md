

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
> - **Minimum version:** Docker Desktop 4.0 or higher is recommended for Windows users.
> - Ensure that Docker is correctly set up and running with virtualization enabled.
Follow the official Docker installation guide for Windows.
**Windows Subsystem for Linux (WSL):**
- **Minimum version:** WSL 2 is required for compatibility with Docker. Ensure that WSL 2 is enabled and configured. Refer to [this guide](https://docs.microsoft.com/en-us/windows/wsl/install) for setting up WSL 2.
#### Requirements for macOS:
Homebrew:

**Minimum version:** Homebrew 3.0 or higher.
Ensure Homebrew is installed by running:
```bash
brew --version
```
If it’s not installed, use the following command:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
#### Miniconda:

Ensure you're using Miniconda 4.11.0 or higher for Python 3.11 compatibility.
You can verify the Miniconda version with:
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
**Image Caption**: Docker installation setup for Mistral AI.

### Step 3: Update requirements.txt for Hugging Face Transformers
Ensure your `requirements.txt` file includes:
```bash
transformers>=4.0
```
> **Note**: Configure GPU settings in Docker for performance optimization.

**Image Caption**: Example of `requirements.txt` including Hugging Face transformers.

## Configuration

### Step 1: Install Mistral Dependencies
Install additional dependencies, such as `langchain-mistralai`.

### Step 2: Configure API Key
Securely store and load the API key from an `.env` file:
```bash
from dotenv import load_dotenv
load_dotenv()
MISTRAL_API_KEY = "your_mistral_api_key"
```
**Image Caption**: API key setup in `.env` file for secure access.

### Step 3: Initialize the Mistral Model
Set up the Mistral model to generate responses:
```python
from langchain_mistralai.chat_models import ChatMistralAI
model = ChatMistralAI(model='open-mistral-7b')
```
**Image Caption**: Mistral model initialization example.
#### Advanced configuration
1. **Model Temperature and Max Tokens:** Adjust the temperature and max_tokens parameters to control the randomness and response length of the chatbot.

```python
model = ChatMistralAI(model='open-mistral-7b', temperature=0.7, max_tokens=150)
```
Temperature: Controls randomness (0.0 for deterministic, 1.0 for more randomness).
Max Tokens: Limits the response length to avoid excessively long outputs.
2. **API Request Handling:** If you need to interact with the model using API requests, make sure to handle timeouts and retries for robust integration:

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
Timeout: Always set a timeout to avoid hanging requests.

Error Handling: Implement retries and error handling to manage network-related issues.


## Implementation

### Query Handling with `query_rag` Function
Use Mistral AI to process user queries:
```python
def query_rag(query):
    model = ChatMistralAI(model='open-mistral-7b')
    print("Mistral Model Loaded")

    vector_store = load_exisiting_db(uri=MILVUS_URI)
    retriever = vector_store.as_retriever()
    
    prompt = create_prompt()
    document_chain = create_stuff_documents_chain(model, prompt)
    retrieval_chain = create_retrieval_chain(retriever, document_chain)

    response = retrieval_chain.invoke({"input": f"{query}"})
    return response["answer"], response["context"][0].metadata["source"]
```
**Image Caption**: Example of Mistral model handling queries.

### Prompt Setup
Format the chatbot responses using the `create_prompt()` function:
```python
def create_prompt():
    PROMPT_TEMPLATE = """
    Human: You are an AI assistant. Provide fact-based answers using the information in <context> tags.
    <context>
    {context}
    </context>
    <question>
    {input}
    </question>
    Assistant:"""
    return PromptTemplate(template=PROMPT_TEMPLATE, input_variables=["context", "question"])
```
**Image Caption**: Formatting chatbot responses based on prompts.

## Usage
### Step 1: Initialize the Chatbot Environment
Start your Docker container with the configured Mistral AI environment. Ensure all dependencies, including langchain-mistralai, are installed.

### Step 2: Start the Chatbot Service
Run the main script or service to activate the chatbot, ensuring MISTRAL_API_KEY is correctly set and loaded.

### Step 3: Query the Chatbot with Examples
You can input queries such as:

Example 1: “What courses are required for the CSE major?”
Expected Response: "The required courses include Intro to Programming, Data Structures, and Algorithms. See [source link] for details."

Example 2: “Who is the advisor for CSE undergrads?”
Expected Response: "The current advisor is Dr. Jane Doe, reachable at jdoe@university.edu."

Example 3: “What research labs are available for AI in CSE?”
Expected Response: "The AI Lab focuses on machine learning. More info at [lab homepage]."

Additional Real-Life Use Cases
Example 4: “Can you help me find internship opportunities for CSE students?”
Expected Response: "The Career Center offers internships, including those in Computer Science. Please visit [career page link] for more information."

Example 5: “What software tools are recommended for CSE coursework?”
Expected Response: "Popular tools include Git for version control, Visual Studio Code for coding, and Docker for containerization. Check with your instructors for specific recommendations."

Edge Case Examples (Invalid or Unsupported Inputs)
Example 6: “Tell me about quantum physics research in CSE.”
Expected Response: "No information on quantum physics research is available in the CSE department. Please contact the Physics department for more details."

Example 7: “Explain the philosophy of ancient Greece.”
Expected Response: "This query is outside the scope of available information. Please try a question related to Computer Science."

Example 8: “Help” (Input is too vague) Expected Response: "Please provide more specific information or ask a direct question related to CSE, such as 'What are the core courses in CSE?'"

Example 9: “Find details on xyz function” (Unrecognized term) Expected Response: "No information is available on xyz. Could you clarify or provide more context?"

### Step 4: Response Interpretation
If the chatbot lacks information or cannot process a query, it will indicate so clearly, as shown in the edge case examples. This helps users understand when to rephrase or try different questions.

**Complex Query Handling Example:**
- In this scenario, the chatbot interacts with multiple users at once and handles queries related to various CSE topics.

- Multi-User Interaction: Example 1: User 1 asks: “What are the prerequisites for Data Structures?” Expected Response: "The prerequisites include understanding programming fundamentals, especially in languages like Python or C. You can refer to [course page] for more details."

> - Example 2: User 2 asks: “What is the scope of machine learning in CSE?” Expected Response: "Machine learning is a core area in Computer Science. Courses like Introduction to Machine Learning and Advanced ML are available. For research opportunities, visit the [ML Lab page]."

> - Example 3: User 1 follows up: “Do you recommend any specific textbooks for Data Structures?” Expected Response: "Yes, 'Introduction to Algorithms' by Cormen et al. is widely recommended. See your course syllabus for additional resources."

Complex Query with Multiple Parameters: Example: “Can you provide me with research papers on the applications of deep learning in CSE?” Expected Response: "Here are some papers on Deep Learning in CSE: [Paper 1], [Paper 2], and [Paper 3]. You can download them from [repository link](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2.git)."



## Troubleshooting

Here are additional troubleshooting tips to address common API key and environment management issues, especially for macOS and Windows users. You can add these to the **Troubleshooting** section.

---

## Troubleshooting

### Common Issues and Solutions

1. **Docker Build Fails**
   - **Error Message**: "ModuleNotFoundError: No module named 'transformers'"
   - **Solution**: Ensure `transformers` is in `requirements.txt` and rebuild the Docker container:
     ```bash
     docker build -t mistral_chatbot .
     ```
   - **Verification**: Inside the Docker container, run:
     ```bash
     docker exec -it <container_name> pip show transformers
     ```

2. **API Key Missing or Misconfigured**
   - **Error Message**: "MISTRAL_API_KEY not found" or "Invalid API key provided"
   - **Solution**:
     - Ensure `.env` includes `MISTRAL_API_KEY` in the following format:
       ```bash
       MISTRAL_API_KEY=your_mistral_api_key
       ```
     - Confirm the key loads correctly by running:
       ```python
       import os
       from dotenv import load_dotenv
       load_dotenv()
       assert os.getenv("MISTRAL_API_KEY"), "API key is missing!"
       ```
     - If the error persists, verify that the API key is valid and has the necessary permissions for Mistral AI.

3. **Environment Variables Not Loading on macOS**
   - **Issue**: Environment variables aren’t loading in macOS.
   - **Solution**:
     - Confirm `python-dotenv` installation:
       ```bash
       pip install python-dotenv
       ```
     - On macOS, check that your `.env` file is saved in the correct project directory and that it has the proper permissions:
       ```bash
       chmod 600 .env
       ```
     - For security, avoid adding `.env` to version control. Use `.gitignore` to exclude it:
       ```bash
       echo ".env" >> .gitignore
       ```

4. **Environment Variables Not Loading on Windows**
   - **Issue**: Environment variables aren’t loading in Windows.
   - **Solution**:
     - Verify that `python-dotenv` is installed:
       ```bash
       pip install python-dotenv
       ```
     - Use double backslashes `\\` in the file paths within `.env` (e.g., `C:\\Users\\username\\path\\to\\file`) to avoid syntax issues.
     - If using PowerShell, manually export environment variables:
       ```powershell
       $env:MISTRAL_API_KEY="your_mistral_api_key"
       ```
     - Run PowerShell as an administrator to ensure the script has permission to access and load environment variables.

5. **Model Initialization Errors**
   - **Error Message**: "Error initializing ChatMistralAI model."
   - **Solution**: Verify `langchain-mistralai` installation:
     ```bash
     docker exec -it <container_name> pip list | grep langchain-mistralai
     ```
   - **Verification**: If the issue persists, check Docker logs for further details:
     ```bash
     docker logs <container_name>
     ```

6. **Performance Optimization for Large Queries**
   - **Issue**: Chatbot lag on large queries.
   - **Solution**: Enable GPU in Docker:
     ```bash
     docker run --gpus all -it mistral_chatbot
     ```
   - **Additional Tips**: Modify prompt and retrieval chain settings to manage context size.

--- 

