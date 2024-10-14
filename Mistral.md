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
 ⁠   
