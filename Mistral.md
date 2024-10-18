# Table of Content
1. [Requirements Installation](#Requirements_Installation)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>

## 1. Requirements Installation
  * Python 3.10
  * Pip
  * FAISS
  * Mistral AI

  1. Install the required packages
  ```bash
     pip install langchain langchain-mistralai faiss-cpu python-dotenv
  ```
 2. Create an API key to authenticate requests to Mistral API using 
 following the cmd
 
 ```bash
    MISTRAL_API_KEY=<your-mistral-api-key>
 ```
## 2. Configuration
   Setting up FAISS for document retrieval involves loading documents 
   from a specified directory (e.g., ```data/textbook``` in this case) 
   and creating a FAISS vector store to embed those documents for 
   efficient retrieval
   Lets see this with an example

   ```python
        from document_loading import (
        load_documents_from_directory,
        load_or_create_faiss_vector_store,
        get_hybrid_retriever
        )

        # Specify the path where documents are stored
        document_path = "data/textbook"

        # Load documents from the given directory
        documents = load_documents_from_directory(document_path)

        # Create or load an existing FAISS vector store for fast retrieval
        faiss_store = load_or_create_faiss_vector_store(documents, 
        "pdf_collection", "faiss_indexes")
   ```
### Mistral API Configuration:
  To configure the Mistral AI model, load the API key and set parameters like ⁠ temperature ⁠ and ⁠ max_tokens ⁠:
  ```bash
     ⁠ from langchain_mistralai import ChatMistralAI

      def load_llm_api():
         api_key = os.getenv("MISTRAL_API_KEY")
         return ChatMistralAI(
            model="open-mistral-7b",
            mistral_api_key=api_key,
            temperature=0.2,
            max_tokens=256,
            top_p=0.4
      )
 ```
## 3. Implementation⁠ 
  The system combines document retrieval (using FAISS) with Mistral AI for generating answers. The retriever fetches relevant documents based on the input query.
  Here is an example
  ```bash
     retriever = get_hybrid_retriever(
     documents=documents,
     vector_store=faiss_store, 
     k=15  # Number of documents to retrieve
     )
  ```
## 4. Usage
  Once the RAG system is set up, you can easily query the model using the ⁠ chat_completion ⁠ function
 ```bash
    question = "What are the key principles of quantum mechanics?"
    response = chat_completion(question)
    print(response)
 ```
## 5. Troubleshooting
 Issues:
 * Missing API Key: Ensure your ⁠ .env ⁠ file contains a valid ⁠ MISTRAL_API_KEY ⁠. If not found, the system will raise an error
 ```bash   
⁠    ValueError: "MISTRAL_API_KEY not found in .env"
 ```
 * Document Retrieval Fails: If the FAISS index is not created properly or documents aren't loaded
 * API Key Authentication Fails: Double-check your Mistral API key validity by logging into the Mistral platform and verifying token usage
  -----------------------------------------------------------------------------------------------------------------------------------------
## Requirements
### Checklist- 
  * Docker file already installs the necessary tools like ```wget``` and Miniconda as these are used to manage python packages
  * Mamba is installed via Conda 
  * Miniconda Installation
## Installation
* Add this below command to the present docker file for Mistral AI installation via Mamba environment 
 ```bash
    RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
 ```
* As Hugging face models are used, in the ```requirements.txt``` file make sure to check ```transformers>=4.0``` command
Need to add GPU settings

