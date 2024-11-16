## Contents
1. [Prerequisites](#Prerequisites)<br/>
2. [Steps to Use Milvus Lite](#StepstoUseMilvusLite)<br/>
3. [Troubleshooting](#Troubleshooting)<br/>
4. [Related Resources](#RelatedResources)

> **Note**: This documentation accurately describes the Milvus Lite setup, collection management, and troubleshooting steps. Descriptions of vector types, embeddings, and connection handling are correct. Periodically verify that code snippets and links, such as [Milvus Lite Documentation](https://milvus.io/docs/milvus_lite.md), correspond to the latest Milvus versions and documentation specifics, as these may be updated.

## 1. Prerequisites

* **Purpose of Milvus Lite**: Milvus Lite is integrated into our academic chatbot to enable fast similarity search on user queries, such as finding relevant articles or resources based on vector embeddings. This ensures users receive accurate responses from a large collection of educational data with minimal latency.
* **About Milvus Lite**: Milvus Lite is the lightweight version of [Milvus](https://github.com/milvus-io/milvus), an open-source vector database that powers AI applications with vector embeddings and similarity search.
* **Requirements**:
  - **Python**: Ensure you have Python installed.
  - **Virtual Environment**: Set up a virtual environment for your project to manage dependencies.


## 2. Steps to Use Milvus Lite
 
* **Start Milvus Lite**: Launch the Milvus Database and connect to it using Python.
* **Create Collection**: Define a schema for your wiki articles and create a collection.
* **Insert Search and Query Data**: Add documents to the collection and retrieve them based on criteria.
* **Close Connection**: Once finished, close the connection.


### 2.1 Setup Milvus Lite

### Using Docker to Install Packages

* **Purpose**: This Dockerfile snippet installs essential Python libraries using **Mamba** and **Pip**.

* **Installed Libraries**:
  - `pymilvus`: For connecting to Milvus.
  - `langchain`: For managing workflows.
  - `streamlit`: For UI support.

### Installation Commands

### Step 1: Installing Dependencies with Mamba
The `mamba` package manager is used to handle dependencies efficiently. Use the following command to install all the necessary packages listed in `requirements.txt` and clean up afterwards:

```bash
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
```
### Step 2: Installing Python Libraries with Pip
Use pip to install additional required Python libraries for the project. Below is the command to install all the necessary libraries:
```bash
RUN pip install pymilvus[model] langchain langchain_community langchain_huggingface langchain_milvus beautifulsoup4 requests nltk langchain_mistralai sentence-transformers scipy
```
# Installed Libraries

This section provides an overview of the libraries installed as part of the project setup, along with their purposes.

### List of Installed Libraries

- **pymilvus[model]**  
  For working with Milvus, a vector database.

- **langchain**  
  For building language model applications.

- **langchain_community**  
  Additional LangChain components.

- **langchain_huggingface**  
  Hugging Face integrations for LangChain.

- **langchain_milvus**  
  Integration between LangChain and Milvus.

- **beautifulsoup4**  
  For web scraping and parsing HTML/XML documents.

- **requests**  
  For handling HTTP requests.

- **nltk**  
  The Natural Language Toolkit for text processing.

- **langchain_mistralai**  
  Integrations for Mistral AI.

- **sentence-transformers**  
  For encoding sentences into embeddings.

- **scipy**  
  For scientific computations.

</details>

### 2.2 Connect using PyMilvus
* **Setting up Milvus Lite Environment**:
  - Creates a directory named `milvus_lite` to store local database files.
  
* **Defining the Connection**:
  - Sets the `MILVUS_URI` to point to a local database file, enabling local storage for Milvus.

* **Connecting to Milvus**:
  - Uses the `initialize_milvus` function, which connects to Milvus with the `pymilvus` `connections.connect` method.
  - Connects via the specified `MILVUS_URI` to interact with the vector database stored in this local file.

* **Purpose of This Setup**:
  - Provides a **lightweight Milvus environment**, ideal for development and testing.
  - Allows users to work with Milvus without needing a full server deployment.


**Screenshots**

<img width="340" alt="2" src="https://github.com/user-attachments/assets/29ea042c-5655-410e-8372-0add6d49d16e">


<img width="418" alt="3 2" src="https://github.com/user-attachments/assets/e00c2ae8-80f3-4f4d-905c-fc902f3fdc88">


### 2.3 Create Collection

* **Collection Creation and Loading**:
  - A collection named `Academic_Webpages` is **loaded** if it already exists; otherwise, it is **created**.

* **Defining the Schema**:
  - The schema includes:
    - **Primary Key**: `doc_id`
    - **Dense and Sparse Vectors**: For embedding data
    - **Text Field**: For storing textual content
  - `CollectionSchema` defines each field’s **data type**, **length**, and **properties** to ensure proper structure for storing academic webpage data.

* **Instantiating the Collection**:
  - A new collection instance is created with **strong consistency** to maintain data reliability.
  - A **confirmation message** is printed once the collection is set up.


**Screenshots**

<img width="239" alt="3 1" src="https://github.com/user-attachments/assets/fa90b58a-9216-4f2f-9e20-9b806b195ef3">

<img width="451" alt="3 4" src="https://github.com/user-attachments/assets/f45b6407-1017-4eba-93a5-d7e1f765534f">

<img width="694" alt="3 5" src="https://github.com/user-attachments/assets/feb8a723-62d7-4fbe-b963-650dbe00d4eb">

### 2.4 Create Index
* **Schema and Collection Creation**:
  - Initializes a schema and a collection named `Academic_Webpages`.
  - Sets a **strong consistency level** to ensure reliable data handling.

* **Index Definition and Application**:
  - **Dense Vector Field**: Configured with a `FLAT` index type.
  - **Sparse Vector Field**: Configured with a `SPARSE_INVERTED_INDEX`.
  - Both indexes use the **IP (Inner Product) metric** for similarity search.

* **Index Confirmation**:
  - A **confirmation message** is displayed once indexes are applied to their respective fields.

* **Persisting Changes**:
  - The collection is **flushed** to save all updates, ensuring data persistence.


**Screenshots**

<img width="646" alt="3 6" src="https://github.com/user-attachments/assets/8ec04af9-d842-4105-a57e-e37a687defc2">

<img width="677" alt="3 7" src="https://github.com/user-attachments/assets/ef7ddf49-5f1d-41b4-b148-77aedbdf1b2d">


### 2.5 Insert Vectors into Collection
* **Initializing Entities List**:
  - Starts with an empty list called `entities` to store vector data.

* **Generating Vectors**:
  - For each item in `text_contents`, **dense** and **sparse vectors** are generated using embedding functions.
  - These vectors are **appended** to the `entities` list.

* **Checking for Existing Data**:
  - Evaluates `collection.num_entities` to determine if the collection already contains data.
  - If the collection is **empty**, the new entities are **inserted**.
  - If data already exists, insertion is **skipped** and a message is printed to indicate no insertion was necessary.


**Screenshots**

<img width="624" alt="3 8" src="https://github.com/user-attachments/assets/d1d35f25-a791-43b5-b9ee-0f4f195f534b">

### 2.6 Load Collection

* **Loading the Collection into Memory**:
  - The `collection.load()` function **loads the specified collection** into memory in Milvus.
  
* **Purpose**:
  - This step is essential for **optimizing search performance**.
  - Ensures data is **readily accessible in memory** for fast and efficient query execution.


#### `collection.load()` Usage

The collection.load() function is used to load a collection into memory for efficient querying in Milvus

```
collection.load()
```

### 2.7 Search using Milvus Hybrid Search
* **Hybrid Search Definition**:
  - The `retriever` function performs a **hybrid search** using Milvus, combining **dense** and **sparse embeddings** for improved retrieval accuracy.

* **Preprocessing and Initialization**:
  - **Preprocesses** `text_contents` and initializes embedding functions:
    - **Dense Embeddings**: Generated with **Hugging Face** models.
    - **Sparse Embeddings**: Generated with **BM25** embeddings.

* **Configuring Search Parameters**:
  - After loading the Milvus collection, configures search parameters:
    - **Dense Vector Field**: `dense_vector` with **IP (Inner Product) metric**.
    - **Sparse Vector Field**: `sparse_vector` with **IP (Inner Product) metric**.

* **Instantiating the Hybrid Retriever**:
  - The `MilvusCollectionHybridSearchRetriever` is instantiated with:
    - Specified fields, embeddings, search parameters, and a **weighted ranking scheme**.
  - Combines dense and sparse results to return the **configured hybrid retriever**.


**Screenshot**

<img width="700" alt="3 9" src="https://github.com/user-attachments/assets/84d53bf2-c921-43f6-90c9-6ac880f18670">

### 2.8 Close Connection
* **Disconnecting from Milvus Server**:
  - This code snippet demonstrates how to **disconnect** from a Milvus server using `pymilvus`.

* **Importing the Connections Module**:
  - Imports the `connections` module from `pymilvus`, which manages connections to Milvus instances.

* **Disconnecting the Active Connection**:
  - Uses `connections.disconnect("default")` to disconnect the active connection labeled **"default"**.
  - This safely **closes the session** with the Milvus server, releasing resources and ending communication.

```
from pymilvus import connections


# Close the connection
connections.disconnect("default")

```
### 3. Troubleshooting

* **Connection Error**:
  - If you encounter a `ConnectionError`, ensure that:
    - The **URI** is correct.
    - **Milvus Lite** is running.

* **Vector Type Mismatch Error**:
  - This error occurs when vector types differ between the query and the collection schema.
  - Solution: Ensure that the vector type in your query matches the collection schema (e.g., both should be `VECTOR_FLOAT` or `VECTOR_SPARSE_FLOAT`).

  ![error](https://github.com/user-attachments/assets/f2653cc6-18a1-451a-8224-81910a51934a)


  *The above error shows when there is a mismatch of vector types while inserting documents into the collection.*

* **Embedding Errors**:
  - If embeddings are not generated correctly for inputs like "Hi," consider:
    - **Validating** the query input.
    - Using a **fallback response** for unsupported inputs.


## 4. Related Resources

* **[Milvus Lite Documentation](https://milvus.io/docs/milvus_lite.md)**: Milvus Lite Guide
* **[PyMilvus Repository](https://github.com/milvus-io/pymilvus)**: PyMilvus on GitHub



