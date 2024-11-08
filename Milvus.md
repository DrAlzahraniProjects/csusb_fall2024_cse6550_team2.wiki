## Contents
1. [Prerequisites](#Prerequisites)<br/>
2. [Steps to Use Milvus Lite](#StepstoUseMilvusLite)<br/>
3. [Troubleshooting](#Troubleshooting)<br/>
4. [Related Resources](#RelatedResources)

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

<details>
<summary><strong>Using Docker to install packages</strong></summary>
  <div align="justify">
    This Dockerfile snippet shows the installation of Python libraries using Mamba and Pip. Specifically, it installs pymilvus, which is a Python SDK for connecting to and interacting with Milvus, a vector database often used for similarity searches. The installation line includes additional libraries, like langchain and streamlit, to support the user's application, which appears to use Milvus for vector storage and retrieval in a LangChain-based setup.
  </div>
  
  **Screenshot**
  
  <img width="622" alt="1" src="https://github.com/user-attachments/assets/631c6c9c-62b4-442f-82f2-9abe692580db">

</details>

### 2.2 Connect using PyMilvus
<div align="justify">
In these images, the code is setting up a local Milvus Lite environment by creating a directory named milvus_lite and defining the MILVUS_URI to point to a local database file. The initialize_milvus function connects to Milvus using pymilvus's connections.connect method, with the URI specified by MILVUS_URI, enabling interaction with the vector database stored in this local file. This setup allows the user to run Milvus in a lightweight manner, suitable for development and testing, without needing a full server deployment.
</div><br>


**Screenshots**

<img width="340" alt="2" src="https://github.com/user-attachments/assets/29ea042c-5655-410e-8372-0add6d49d16e">


<img width="418" alt="3 2" src="https://github.com/user-attachments/assets/e00c2ae8-80f3-4f4d-905c-fc902f3fdc88">


### 2.3 Create Collection

<div align="justify">
In this code, a collection named Academic_Webpages is either loaded if it already exists or created if it does not. The schema for this collection is defined with several fields, including a primary key (doc_id), dense and sparse vectors, and a text field. The CollectionSchema specifies each field's data type, length, and other properties, ensuring appropriate structure for storing academic webpage data. After setting up the schema, a new collection instance is created with a strong consistency level, and a confirmation message is printed.
</div><br>

**Screenshots**

<img width="239" alt="3 1" src="https://github.com/user-attachments/assets/fa90b58a-9216-4f2f-9e20-9b806b195ef3">

<img width="451" alt="3 4" src="https://github.com/user-attachments/assets/f45b6407-1017-4eba-93a5-d7e1f765534f">

<img width="694" alt="3 5" src="https://github.com/user-attachments/assets/feb8a723-62d7-4fbe-b963-650dbe00d4eb">

### 2.4 Create Index
<div align="justify">
The code snippet first creates a schema and collection named Academic_Webpages with a strong consistency level. It then defines and applies indexes for both dense and sparse vector fields, with dense_index configured as a FLAT index type and sparse_index as a SPARSE_INVERTED_INDEX, both using the IP (Inner Product) metric. After applying the indexes to their respective fields, a message confirms the index creation. Finally, the collection is flushed to persist the changes, ensuring all updates are saved.
</div><br>

**Screenshots**

<img width="646" alt="3 6" src="https://github.com/user-attachments/assets/8ec04af9-d842-4105-a57e-e37a687defc2">

<img width="677" alt="3 7" src="https://github.com/user-attachments/assets/ef7ddf49-5f1d-41b4-b148-77aedbdf1b2d">


### 2.5 Insert Vectors into Collection
<div align="justify">
This code snippet inserts vectors into a Milvus collection by first initializing an empty list called entities. For each text in text_contents, it generates dense and sparse vectors using embedding functions and appends them to the entities list. Before inserting, it checks if the collection already contains data by evaluating collection.num_entities; if the collection is empty, it inserts the new entities. If the collection already has data, it skips the insertion and prints a message indicating no insertion was necessary.
</div><br>

**Screenshots**

<img width="624" alt="3 8" src="https://github.com/user-attachments/assets/d1d35f25-a791-43b5-b9ee-0f4f195f534b">

### 2.6 Load Collection

<div align="justify">
The collection.load() function loads the specified collection into memory in Milvus, making it ready for efficient query execution. This step is essential for optimizing search performance, as it ensures that the data is readily accessible in memory for fast retrieval.
</div><br>

#### `collection.load()` Usage

The collection.load() function is used to load a collection into memory for efficient querying in Milvus

```
collection.load()
```

### 2.7 Search using Milvus Hybrid Search
<div align="justify">
The retriever function defines a hybrid search using Milvus by combining dense and sparse embeddings for enhanced retrieval. It first preprocesses text_contents and initializes the dense and sparse embedding functions using Hugging Face and BM25 embeddings, respectively. After loading the Milvus collection, it configures search parameters for both dense (dense_vector) and sparse (sparse_vector) fields with the IP (Inner Product) metric type. The MilvusCollectionHybridSearchRetriever is instantiated with specified fields, embeddings, search parameters, and a weighted ranking scheme to combine the dense and sparse results, returning the configured hybrid retriever.
</div><br>

**Screenshot**

<img width="700" alt="3 9" src="https://github.com/user-attachments/assets/84d53bf2-c921-43f6-90c9-6ac880f18670">

### 2.8 Close Connection
<div align="justify">

The code snippet demonstrates how to disconnect from a Milvus server using pymilvus. First, the connections module from pymilvus is imported, which manages connections to Milvus instances. The connections.disconnect("default") function call then disconnects the active connection labeled "default," effectively closing the session with the Milvus server to release resources and end communication safely.

</div><br>

```
from pymilvus import connections


# Close the connection
connections.disconnect("default")

```
### 3. Troubleshooting

* If you encounter ConnectionError, ensure your URI is correct and Milvus Lite is running
* Vector Type Mismatch Error: “If you encounter an error like vector type must be the same, ensure that the vector type of your query matches the collection schema (e.g., both should be VECTOR_FLOAT or VECTOR_SPARSE_FLOAT).”

![error](https://github.com/user-attachments/assets/f2653cc6-18a1-451a-8224-81910a51934a)

Above error shows when there is a mismatch of vector types while inserting documents in the collection.

* Embedding Errors: “If embeddings are not generated properly for inputs like ‘Hi,’ consider validating the query input or using a fallback response.”

### 4. Related Resources
* **MilvusLite**: https://milvus.io/docs/milvus_lite.md
* **PyMilvus**: https://github.com/milvus-io/pymilvus
