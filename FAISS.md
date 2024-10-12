# Table of Content
1. [Installation](#Installation)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>

## 1. Installation
Install FAISS via pip to use it in your Python project. Run the following command in your terminal:
##
       pip install faiss-cpu

![WhatsApp Image 2024-10-11 at 01 19 19_3cad3fb4](https://github.com/user-attachments/assets/d39389fe-eabf-45ba-9d50-cec560085d86)

## 2. Configuration
FAISS is highly configurable. Depending on the use case, different types of indexes and configurations can be chosen.

Index Types
* IndexFlatL2: For exact nearest neighbor search using L2 (Euclidean) distance.
* IndexIVFFlat: For large datasets that need approximate nearest neighbor search.
* IndexHNSWFlat: For hierarchical graph-based search, providing a balance between speed and accuracy.

### Directory Setup for FAISS Indexes
Define a directory where FAISS indexes will be saved:
##
       import os
       # Define the directory path where the index will be saved
       directory_path = "faiss_indexes"

       # Create the directory if it does not exist
       if not os.path.exists(directory_path):
       os.makedirs(directory_path)

       # Define the full path for the index file
       index_path = os.path.join(directory_path, "faissindex.index")
       print("completed.")

## 3. Implementation
Add and implement data 
Before utilizing FAISS, you must first create an index and populate it with data. The following example demonstrates how to create a FAISS index using randomly generated data:
##
       import numpy as np
       import faiss

       # Define the dimensionality of the vectors
       dimension = 128  # Example dimensionality

       # Create a FAISS index with cosine similarity
       index = faiss.IndexFlatIP(dimension)

       # Normalize vectors to use cosine similarity (since cosine similarity = dot product of normalized vectors)
       num_vectors = 1000
       vectors = np.random.random((num_vectors, dimension)).astype('float32')
       faiss.normalize_L2(vectors)  # Normalize vectors for cosine similarity

       # Add the vectors to the index
        index.add(vectors)

       print("FAISS index for cosine similarity created and data added.")

![WhatsApp Image 2024-10-11 at 01 43 33_74270f31](https://github.com/user-attachments/assets/846c081b-3298-4906-b6d9-f26271f0307f)

### **Loading the FAISS Index**
You can save the FAISS index you created to a file and later retrieve it when needed. Below are the steps to accomplish this:
##
     import numpy as np
     import faiss
     import os

     # Define the dimensionality of the vectors
     dimension = 128  # Example dimensionality

     # Create a FAISS index with cosine similarity (using inner product)
     index = faiss.IndexFlatIP(dimension)

     # Generate random data, normalize it for cosine similarity, and add to the index num_vectors = 1000
     vectors = np.random.random((num_vectors, dimension)).astype('float32')
     faiss.normalize_L2(vectors)  # Normalize the vectors for cosine similarity index.add(vectors)

     print("FAISS index for cosine similarity created and data added.")

     # Define the directory path where the index will be saved
     directory_path = "faiss_indexes_cosine"

     # Create the directory if it does not exist
     if not os.path.exists(directory_path):
     os.makedirs(directory_path)

     # Define the full path for the index file
     index_path = os.path.join(directory_path, "my_faiss_cosine_index.index")

     # Save the FAISS index to the file
     faiss.write_index(index, index_path)
     print(f"FAISS cosine similarity index saved to {index_path}.")

     # Load the FAISS index from the file
     loaded_index = faiss.read_index(index_path)
     print(f"FAISS cosine similarity index loaded from {index_path}.")
![WhatsApp Image 2024-10-11 at 01 43 56_ccf4655f](https://github.com/user-attachments/assets/2e27738a-2a1b-4bf0-bc12-0b806c06d9b4)

## 4. Usage
### **Similarity Search**
The theme of the code is similarity search using FAISS. It demonstrates how to create an index for efficient retrieval of similar vectors based on cosine similarity (calculated through inner products) and showcases the steps to normalize the data, add it to the index, and perform a search for the most similar vectors to a given query.
##
     import numpy as np
     import faiss

     # Define the dimensionality of the vectors
     dimension = 128  # Example dimensionality

     # Create a FAISS index with cosine similarity (inner product)
     index = faiss.IndexFlatIP(dimension)

      # Generate random data, normalize it for cosine similarity, and add it to the index
       num_vectors = 1000
       vectors = np.random.random((num_vectors, dimension)).astype('float32')
       faiss.normalize_L2(vectors)  # Normalize the vectors for cosine similarity
       index.add(vectors)
       print("FAISS index for cosine similarity created and data added.")

      # Define query data for the search, and normalize the query vector
      query_vector = np.random.random((1, dimension)).astype('float32')
      faiss.normalize_L2(query_vector)  # Normalize the query vector for cosine similarity

       # Search for the top 5 most similar vectors
       k = 5
       distances, indices = index.search(query_vector, k)

       # Display search results
       print("Top 5 results (indices):", indices)
       print("Top 5 distances (similarities):", distances)

![WhatsApp Image 2024-10-11 at 01 44 18_bfb146b7](https://github.com/user-attachments/assets/d1797cd0-465c-46d8-9334-10af8bebb674)

## 5. Troubleshooting
* Directory Not Found
If you encounter errors like "No such file or directory," ensure the directory for the index path exists before saving:
##
     if not os.path.exists(directory_path):
        os.makedirs(directory_path)

![image](https://github.com/user-attachments/assets/165d100e-96e1-4e41-ab7f-629a581b660d)

* Dimension Mismatch
Ensure the dimensionality of the vectors matches the index configuration. For example, if you create an index with dimension = 128, make sure the vectors being added have 128 dimensions.

* Import Errors
Verify all required libraries are installed (faiss, numpy). If you encounter import errors, you can install the libraries with:
##
     pip install faiss-cpu numpy

![WhatsApp Image 2024-10-12 at 01 20 17_6ed25336](https://github.com/user-attachments/assets/5bc3c3f2-0c23-4c54-b358-41e3a8a79036)
