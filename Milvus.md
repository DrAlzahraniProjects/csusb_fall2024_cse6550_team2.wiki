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
  <summary><strong>Using Docker to Install Packages</strong></summary>
  <div align="justify">
    This Dockerfile snippet installs essential Python libraries using Mamba and Pip. It includes `pymilvus` for connecting to Milvus, `langchain` for managing workflows, and `streamlit` for UI support.
  </div>
</details>

  
  **Screenshot**
  
  <img width="622" alt="1" src="https://github.com/user-attachments/assets/631c6c9c-62b4-442f-82f2-9abe692580db">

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
