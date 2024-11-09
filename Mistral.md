This wiki provide the information about Mistral for CSE chatbot 
* [Requirements](#Requirements)
* [Installation](#Installation)
* [Configuration](#Configuration)
* [Implementation](#Implementation)
* [Usage](#Usage)
* [Troubleshooting](#Troubleshooting)
----
## Requirements
### Checklist for windows-
  * Docker file already installs the necessary tools like ```wget``` and Miniconda as these are used to manage python packages
  * Mamba is installed via Conda 
  * Miniconda Installation
  * Ensure Windows Subsytem for Linux (WSL) is set up for linux environment
### Checklist for macOS-
  * Install Miniconda or Anaconda
  * Ensure Homebrew is Installed
----
## Installation
  * Run the following command to create mamba environment for Mistral AI
   ```bash
      mamba create -n mistral_env python=3.11
   ```
  * Activate the environment
   ```bash
      conda activate mistral_env
   ```
  * Add this below command to the present docker file for Mistral AI installation via Mamba environment 
   ```bash
      RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
   ```

 ![mistralimg1](https://github.com/user-attachments/assets/d6cfb776-acec-4d1e-a1fd-82e519793ca6)

    
  * As Hugging face models are used, in the ```requirements.txt``` file make sure to check ```transformers>=4.0``` command
Need to add GPU settings

![mistral5](https://github.com/user-attachments/assets/f487bccf-cae0-4d43-83f3-4dae2593a415)

----
## Configuration
 * Need to install Mistral dependencies like ```langchain-mistralai```
 * API key configuration and model initialization helps to access and initialize Mistral
 1. API key configuration:
 * Loads Mistral API key from an environment file (```bash .env```) for secure API access

  ```bash
     load_dotenv()
     MISTRAL_API_KEY = "your_mistral_api_key"
  ```

![mistralimg3](https://github.com/user-attachments/assets/13b87a2e-54ad-42ee-a3ae-9e6c3d2a953f)


 2. Model Initialization:

 * Helps to generate responses for user queries
 ```bash
    from langchain_mistralai.chat_models import ChatMistralAI
    model = ChatMistralAI(model='open-mistral-7b')
  ```

![mistralimg2](https://github.com/user-attachments/assets/c536a0f1-c300-4b37-b140-035b7ca58607)


----
## Implementation
 *  In ```query_rag``` function, initialize the Mistral AI model to handle chatbot's responses
 1. Use Mistral for query generation based on the prompt template and retrieved documents.
 ```python
    def query_rag(query):
    # Load Mistral AI model
    model = ChatMistralAI(model='open-mistral-7b')
    print("Mistral Model Loaded")

    # Load the vector store and retriever
    vector_store = load_exisiting_db(uri=MILVUS_URI)
    retriever = vector_store.as_retriever()

    # Create the prompt and document chain
    prompt = create_prompt()
    document_chain = create_stuff_documents_chain(model, prompt)
    retrieval_chain = create_retrieval_chain(retriever, document_chain)

    # Generate the response using the Mistral model
    response = retrieval_chain.invoke({"input": f"{query}"})
    return response["answer"], response["context"][0].metadata["source"]

    # ... (rest of the retrieval and document handling code)
 ```
 * Below image shows the way of querying generation


![mistralimg6](https://github.com/user-attachments/assets/d8789a2c-72ab-46d8-8ffd-8ecd5c90e98d)


2. Prompt setup creates a template for how the chatbot uses the retrieved documents to formulate a response using the function ```create_prompt()```
 ```python
    def create_prompt():
    PROMPT_TEMPLATE = """
    Human: You are an AI assistant, and provide answers to questions using fact-based and statistical information when possible.
    Use the following information to provide a concise answer to the question enclosed in <question> tags.
    Only use the information provided in the <context> tags.
    If you don't know the answer, just say that you don't know.
    <context>
    {context}
    </context>

    <question>
    {input}
    </question>

    Assistant:"""

    return PromptTemplate(template=PROMPT_TEMPLATE, input_variables=["context", "question"])
  ```
 * Below image shows the responses for these queries


![mistralimg7](https://github.com/user-attachments/assets/b45f31eb-7ceb-491f-b7b0-9525bc5d6b99)
-----
## Usage
To use the CSE department chatbot powered by Mistral AI, follow these steps:

### Initialize the Chatbot Environment:

Start your Docker container with the environment configured for Mistral AI.
Ensure that all necessary dependencies, including langchain-mistralai and other specified libraries, are installed.
Start the Chatbot Service:

Run the main script or service that activates the chatbot, making sure that the MISTRAL_API_KEY is set in your .env file and loaded properly.
This will initialize the Mistral AI model with the open-mistral-7b version, configured to generate responses based on the information retrieved.
Query the Chatbot:

Input a question or query related to the CSE department.
The query_rag function will process your query, retrieve relevant documents, and use Mistral AI to generate a response based on the information found.
Response Interpretation:

The chatbot will generate concise and fact-based responses, referencing any relevant sources.
If the chatbot doesn't have enough information, it will indicate it doesn't know the answer, providing transparency in responses.
## Troubleshoot
 * It has several issues like
 1. Environment and installation issues
   1. Environment and installation issues 
   * Docker fails to build, missing dependencies or runtime errors like "ModuleNotFoundError"
   * Run the following command within your Docker container to verify
   ```bash
      docker exec -it <container_name> bash
      pip list  # To verify installed packages
   ```
   2. Missing API keys or environment variables
   *  Ensure your MISTRAL_API_KEY is stored correctly in your ```.env``` file and is loaded properly using ```dotenv```
   * Run the following command within your Docker container to verify
   ```bash
      docker exec -it <container_name> bash
      pip list  # To verify installed packages
   ```





 

