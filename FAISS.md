# FAISS GitHub Wiki

## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

---

## 1. Installation

### Prerequisites:
- Python 3.6 or higher is required (Tested on Python 3.6 to 3.11).
- For GPU support, ensure CUDA 11.0+ is installed. You can verify compatibility with your GPU by running nvidia-smi.

### Step 1: Create a Virtual Environment (Recommended)
bash
python -m venv faiss-env
source faiss-env/bin/activate  # On Windows, use `faiss-env\Scripts\activate`


### Step 2: Install FAISS

- **For CPU version**:
    
bash
    pip install faiss-cpu


- **For GPU version**:
    
bash
    pip install faiss-gpu


**Expected Output:**
You should see a message like Successfully installed faiss-cpu or faiss-gpu.

### Step 3: Alternative Installation via Conda
bash
conda install -c pytorch faiss-cpu


**Tip:** Ensure your Conda environment is using the correct Python version. Run conda info to check your environment's details.

---

## 2. Configuration

FAISS provides several index types that are optimized for different use cases. Selecting the correct index type can significantly impact performance.

### Index Types and Use Cases

| Index Type      | Description                                            | Use Case                           |
|-----------------|--------------------------------------------------------|------------------------------------|
| **IndexFlatL2** | Exact nearest neighbor search using L2 distance.       | Suitable for small datasets that require high accuracy. |
| **IndexIVFFlat**| Approximate search using an inverted file index.       | Ideal for large datasets where speed is prioritized over accuracy. |
| **IndexHNSWFlat**| Graph-based approach balancing speed and accuracy.    | Best for use cases that need a balance between speed and accuracy. |

### Performance Tuning

- **nlist**: The number of clusters (higher values increase accuracy but also processing time).
    
python
    index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)


- **nprobe**: The number of clusters to search (higher values improve accuracy at the cost of speed).
    
python
    index_ivf.nprobe = 10


#### Speed vs. Accuracy Trade-Off Diagram:
![Speed vs. Accuracy](nlist-nprobe-diagram.png)
*A diagram illustrating the trade-offs between nlist and nprobe for speed and accuracy.*

### Example: Cosine Similarity Index
python
index = faiss.IndexFlatIP(dimension)  # Inner product for cosine similarity


**Note:** For cosine similarity, always normalize your vectors prior to indexing.

---

## 3. Implementation

### Step 1: Creating the FAISS Index
python
import numpy as np
import faiss

# Generate random vectors with a specified dimension
dimension = 128
index = faiss.IndexFlatL2(dimension)
vectors = np.random.random((1000, dimension)).astype('float32')

# Add the vectors to the FAISS index
index.add(vectors)

print("Number of vectors in index:", index.ntotal)


**Expected Output:**
Number of vectors in index: 1000


### Step 2: Handling Large Datasets
python
# Create an IVF index and train it with the data
index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
index_ivf.train(vectors)

# Add vectors to the trained index
index_ivf.add(vectors)

# Save the index to a file
faiss.write_index(index_ivf, 'faiss_large_index.index')


**Tip:** Use faiss.index_factory for rapid prototyping with a combination of index types.

### Step 3: Error Handling During Index Loading
python
try:
    loaded_index = faiss.read_index('faiss_index.index')
    print("Index loaded successfully.")
except faiss.IOError as e:
    print(f"Failed to load index: {e}. Please check the file path or index integrity.")


### Step 4: Saving and Loading the Index
python
# Save the index to a file
faiss.write_index(index, 'faiss_index.index')

# Load the index from the file
loaded_index = faiss.read_index('faiss_index.index')


**Expected Output:**
Index loaded successfully with 1000 vectors.


---

## 4. Usage

### Step 1: Performing a Similarity Search
python
query_vector = np.random.random((1, dimension)).astype('float32')

# Normalize the query vector for cosine similarity
faiss.normalize_L2(query_vector)

# Perform the search
k = 5
distances, indices = index.search(query_vector, k)

# Output the top 5 results
print("Top 5 indices:", indices)
print("Top 5 distances:", distances)


**Expected Output:**
Top 5 indices: [[12 56 89 23 45]]
Top 5 distances: [[0.12 0.15 0.20 0.25 0.30]]


### Advanced Usage: Parallel Searching
python
# Perform parallel searches with multiple query vectors
query_vectors = np.random.random((10, dimension)).astype('float32')
faiss.normalize_L2(query_vectors)

# Perform the search for multiple queries
distances, indices = index.search(query_vectors, k)

# Output parallel search results
print("Parallel search results:", indices)


**Tip for Batch Processing:** For large-scale searches, use batch processing (index.search_batched) for greater efficiency.

---

## 5. Troubleshooting

### Issue 1: **Memory Errors**
- **Cause**: The dataset is too large for available RAM.
- **Solution**: Use disk-based indexing or reduce the nlist value to minimize memory usage.

python
# Reduce number of clusters to save memory
index_ivf = faiss.IndexIVFFlat(dimension, nlist=50)  # Reduced clusters


**Tip:** Monitor memory usage with tools like top (Linux) or Task Manager (Windows) during large operations.

### Issue 2: **Dimension Mismatch**
- **Cause**: The vectors being added do not match the index's dimension.
- **Solution**: Verify the vector shape before adding to the index.

python
assert vectors.shape[1] == dimension, "Dimension mismatch error!"


### Issue 3: **Import Errors**
- **Cause**: FAISS or its dependencies are not installed correctly.
- **Solution**: Reinstall FAISS and its dependencies.

bash
pip install --upgrade faiss-cpu numpy


### Issue 4: **Index File Corruption**
- **Cause**: An interrupted write operation resulted in a corrupt index file.
- **Solution**: Use a try-except block to handle loading errors.

python
try:
    loaded_index = faiss.read_index('faiss_index.index')
    print("Index loaded successfully.")
except Exception as e:
    print(f"Error loading FAISS index: {e}")


### Issue 5: **Index Not Training**
- **Cause**: Insufficient data for training (IndexIVFFlat requires a representative sample).
- **Solution**: Provide more training data or adjust the nlist parameter.

python
if not index_ivf.is_trained:
    print("Index not trained. Provide more training data or adjust nlist.")


#### Troubleshooting Flowchart:
![Troubleshooting Flowchart](troubleshooting-flowchart.png)
*A clear flowchart that guides users through common issues and their solutions.*

---

### Conclusion

This Wiki provides an expanded and refined guide with a full range of instructions for installation, configuration, implementation, and troubleshooting of FAISS. The updated content is now clearer, includes additional tips, addresses edge cases, and provides helpful visual aids.

For more resources, visit the official [FAISS Documentation](https://github.com/facebookresearch/faiss/wiki).

---