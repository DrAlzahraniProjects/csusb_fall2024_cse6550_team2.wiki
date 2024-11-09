# Table of Content 
1. [Installation](#Installation)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>

## 1.Installation 
* LangChain can be installed on Windows, macOS, and Linux. Below are detailed instructions for each operating system.

Prerequisites
* Python 3.8 or later
* pip (Python package manager)

### **Windows**
* Install Python: Ensure that Python 3.8 or higher is installed. You can download Python from the [official Python website](https://www.python.org/downloads/).

* During installation, check the box for "Add Python to PATH".
Install the pip: pip is bundled with Python, but if you need to reinstall or upgrade it:
##
       python -m ensurepip --upgrade
* Set Up Virtual Environment:
##
       python -m venv chatbot-env
       chatbot-env\Scripts\activate

![Group 2](https://github.com/user-attachments/assets/233a9ead-aa42-4b28-9fff-3726294682c5)

* Installing through command prompt:
##
     pip install langchain

![WhatsApp Image 2024-10-12 at 00 51 48_098289cb](https://github.com/user-attachments/assets/4ffe6ddf-e968-4d63-bd77-7cdc2f1bd57a)

* Install LangChain and any additional dependencies using pip:
##
       pip install langchain
       pip install transformers
       pip install torch
![WhatsApp Image 2024-10-12 at 00 27 59_0cf1e932](https://github.com/user-attachments/assets/cad22099-4539-423d-b1e9-4ea10aa19921)

![WhatsApp Image 2024-10-12 at 00 27 58_be61abf1](https://github.com/user-attachments/assets/fa31f09b-48e6-4073-af43-4b9888f6a42b)

![WhatsApp Image 2024-10-12 at 00 27 57_76694aed](https://github.com/user-attachments/assets/4bd70f9d-2377-46ac-bc49-1e6f19c79a35)

### **MacOS**
* Install Python: macOS comes with Python, but it might be outdated. It’s recommended to install a modern version via [Homebrew](https://brew.sh/):
##
       brew install python

* Set Up Virtual Environment:
##
       python3 -m venv chatbot-env
       source chatbot-env/bin/activate

* Install LangChain and any additional dependencies:
##
       pip install langchain
       pip install transformers
       pip install torch

### **Linux**
* Install Python: Most Linux distributions have Python pre-installed, but ensure it's the correct version:
##
       python3 --version

* Install pip: Install pip if it’s not already installed:
##
       sudo apt-get update
       sudo apt-get install python3-pip

* Set Up Virtual Environment:
##
       python3 -m venv chatbot-env
       source chatbot-env/bin/activate

* Install LangChain and additional dependencies:
##
       pip install langchain
       pip install transformers
       pip install torch

## 2. Configuration
* After installation, you need to set up your environment for Langchain.

### **Environment Variables**
* Langchain may require API keys or configuration parameters based on the services you use. Create a .env file in your project directory and add your configurations:
##
       OPENAI_API_KEY=your_openai_api_key
       FAISS_INDEX_PATH=path_to_your_faiss_index
       # Add other relevant environment variables here
* For no API keys:
##
       from transformers import pipeline

       # Load a local GPT-2 model
       generator = pipeline('text-generation', model='gpt2')

       # Example usage
       prompt = "Explain the importance of machine learning."
       response = generator(prompt, max_length=100, num_return_sequences=1)

       print(response[0]['generated_text'])
![WhatsApp Image 2024-10-12 at 00 38 40_4391cbe9](https://github.com/user-attachments/assets/a0242ab4-f75b-41c2-95dc-d043d390ad2e)

## 3. Implementation
### **Basic Setup**
Here's a simple example of setting up a chatbot using Langchain:
##
       from langchain import HuggingFacePipeline
       from transformers import pipeline
       from langchain.prompts import PromptTemplate
       from langchain.chains import LLMChain

       # Load a local model (GPT-2 in this case)
       generator = pipeline('text-generation', model='gpt2')

       # Wrap Hugging Face pipeline for LangChain compatibility
       llm = HuggingFacePipeline(pipeline=generator)

       # Create a prompt template
       template = "You are an academic assistant. Answer the following question: {question}"
       prompt = PromptTemplate(input_variables=["question"], template=template)

       # Create a LangChain instance
       llm_chain = LLMChain(llm=llm, prompt=prompt)

       # Example question
       question = "What is the difference between artificial intelligence and machine learning?"
       response = llm_chain.run(question)

       # Print the result
       print(response)
![WhatsApp Image 2024-10-11 at 02 41 28_1d11af0f](https://github.com/user-attachments/assets/7baffa5a-1bb0-4299-a2c4-709184273a0f)

* Working of the above implementation is below:

![WhatsApp Image 2024-10-11 at 02 51 04_03603512](https://github.com/user-attachments/assets/8e25a324-fe00-48b9-8b52-030a5023028a)

### **Adding Memory**
* If you want your chatbot to remember context across conversations, you can implement memory:
##
       from langchain.memory import ConversationBufferMemory

       # Initialize memory
       memory = ConversationBufferMemory()

       # Integrate memory with your chatbot
       chatbot_with_memory = LLMChain(llm=llm, memory=memory)

       # Use the chatbot with memory
       response = chatbot_with_memory.run(prompt)
       print(response)

![image](https://github.com/user-attachments/assets/6dd4db23-1d86-41ad-b241-1557dbf9e583)

### **FAISS for Retrieval**
##
       If you are using FAISS for retrieval, you can set it up like this:
       from langchain.vectorstores import FAISS
       from langchain.embeddings import OpenAIEmbeddings

       # Initialize embeddings and FAISS
       embeddings = OpenAIEmbeddings(openai_api_key=api_key)
       faiss_index = FAISS(embedding_function=embeddings)

       # Add documents to FAISS
       faiss_index.add_documents(["Document 1 content", "Document 2 content"])

       # Query the FAISS index
       retrieved_docs = faiss_index.similarity_search("What is Document 1 about?")
       print(retrieved_docs)

## 4. Usage
* Activate the virtual environment:
##
     .\langchain-env\Scripts\activate
* Run the python script without API key:
##
     python chatbot.py

You can now use your Langchain-powered chatbot in various ways:
* Interactive Chatbot: Create a loop to continuously accept user input and provide responses.
* Integrations: Integrate with web frameworks (e.g., Flask or FastAPI) for deploying your chatbot as a web app.
* Logging: Implement logging to keep track of interactions for future analysis.
![WhatsApp Image 2024-10-11 at 02 41 28_121714f2](https://github.com/user-attachments/assets/313790da-f0dc-409a-a070-9ac467ecb1f3)


## 5. Troubleshooting
* API Key Errors: Ensure your API keys are correct and that you have sufficient permissions for the services.
* Dependency Conflicts: Use a virtual environment (e.g., venv or conda) to avoid package conflicts.
* Memory Issues: If your chatbot doesn’t remember context, check the memory implementation.
* FAISS Errors: Ensure the FAISS index path is correctly set and that you’ve indexed your documents.
