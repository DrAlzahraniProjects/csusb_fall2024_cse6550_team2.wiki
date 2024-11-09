---

# FAISS GitHub Wiki

## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)
6. [FAQ](#FAQ)
7. [Contributing](#Contributing)

---

## 1. Installation

### Prerequisites:
- Python 3.6 or higher is required (Tested on Python 3.6 to 3.11).
- For GPU support, ensure CUDA 11.0+ is installed. Verify compatibility with your GPU by running `nvidia-smi`.

### Step 1: Create a Virtual Environment (Recommended)
```bash
python -m venv faiss-env
source faiss-env/bin/activate  # On Windows, use `faiss-env\Scripts\activate`
```

### Step 2: Install FAISS

- **For CPU version**:
    ```bash
    pip install faiss-cpu
    ```

- **For GPU version**:
    ```bash
    pip install faiss-gpu
    ```

**Expected Output:**
You should see a message like `Successfully installed faiss-cpu` or `faiss-gpu`.

### Step 3: Alternative Installation via Conda
```bash
conda install -c pytorch faiss-cpu
```

**Tip:** Ensure your Conda environment is using the correct Python version. Run `conda info` to check your environment's details.

### Common Installation Issues:
- **Error**: `Permission denied` when installing dependencies.
  **Solution**: Use `sudo` (Linux/Mac) or ensure your virtual environment has the necessary permissions.
  
- **Error**: `CUDA not found` when installing the GPU version.
  **Solution**: Verify CUDA 11.0+ installation and ensure your GPU driver supports the selected version.

---

## 2. Configuration

FAISS offers a variety of index types to optimize different use cases. Understanding the trade-offs between speed, accuracy, and memory usage will help you select the best index for your project.

### Index Types and Use Cases

| Index Type      | Description                                            | Use Case                           |
|-----------------|--------------------------------------------------------|------------------------------------|
| **IndexFlatL2** | Exact nearest neighbor search using L2 distance.       | Best for small datasets requiring high accuracy. |
| **IndexIVFFlat**| Approximate search using an inverted file index.       | Suitable for large datasets where speed is prioritized. |
| **IndexHNSWFlat**| Graph-based search balancing speed and accuracy.      | Ideal for datasets needing both performance and precision. |
| **IndexIVFPQ**  | Compressed index using product quantization.           | Efficient for memory-constrained environments. |

### Performance Tuning

- **nlist**: The number of clusters. Higher values improve accuracy but increase processing time.
    ```python
    index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
    ```

- **nprobe**: The number of clusters to search. Higher values improve accuracy at the cost of speed.
    ```python
    index_ivf.nprobe = 10
    ```

#### Speed vs. Accuracy Trade-Off Diagram:
![Speed vs. Accuracy](nlist-nprobe-diagram.png)
*A diagram illustrating the trade-offs between nlist and nprobe for speed and accuracy.*

### Example: Cosine Similarity Index
```python
index = faiss.IndexFlatIP(dimension)  # Inner product for cosine similarity
```
**Note**: For cosine similarity, always normalize your vectors prior to indexing.

### Advanced Configuration Tips:
- Consider using `IndexIVFPQ` for scenarios with extremely large datasets and limited memory.
- Use `IndexHNSWFlat` when you need a balance between query time and accuracy for medium-sized datasets.

---

## 3. Implementation

### Step 1: Creating the FAISS Index
```python
import numpy as np
import faiss

# Generate random vectors with a specified dimension
dimension = 128
index = faiss.IndexFlatL2(dimension)
vectors = np.random.random((1000, dimension)).astype('float32')

# Add the vectors to the FAISS index
index.add(vectors)

print("Number of vectors in index:", index.ntotal)
```

**Expected Output:**
Number of vectors in index: 1000

### Step 2: Handling Large Datasets
For very large datasets, use disk-based indices:
```python
# Create an IVF index and train it with the data
index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
index_ivf.train(vectors)

# Add vectors to the trained index
index_ivf.add(vectors)

# Save the index to a file
faiss.write_index(index_ivf, 'faiss_large_index.index')
```

**Tip**: Use `faiss.index_factory` for rapid prototyping with a combination of index types.

### Step 3: Error Handling During Index Loading
```python
try:
    loaded_index = faiss.read_index('faiss_index.index')
    print("Index loaded successfully.")
except faiss.IOError as e:
    print(f"Failed to load index: {e}. Please check the file path or index integrity.")
```

### Step 4: Saving and Loading the Index
```python
# Save the index to a file
faiss.write_index(index, 'faiss_index.index')

# Load the index from the file
loaded_index = faiss.read_index('faiss_index.index')

print("Index loaded successfully with", loaded_index.ntotal, "vectors.")
```

---

## 4. Usage

### Step 1: Performing a Similarity Search
```python
query_vector = np.random.random((1, dimension)).astype('float32')

# Normalize the query vector for cosine similarity
faiss.normalize_L2(query_vector)

# Perform the search
k = 5
distances, indices = index.search(query_vector, k)

# Output the top 5 results
print("Top 5 indices:", indices)
print("Top 5 distances:", distances)
```

**Expected Output:**
Top 5 indices: [[12 56 89 23 45]]  
Top 5 distances: [[0.12 0.15 0.20 0.25 0.30]]

### Advanced Usage: Parallel Searching
```python
# Perform parallel searches with multiple query vectors
query_vectors = np.random.random((10, dimension)).astype('float32')
faiss.normalize_L2(query_vectors)

# Perform the search for multiple queries
distances, indices = index.search(query_vectors, k)

# Output parallel search results
print("Parallel search results:", indices)
```

**Tip for Batch Processing**: Use `index.search_batched` for large-scale searches.

---

## 5. Troubleshooting

### Common Issues:
- **Memory Errors**: Use disk-based indexing or reduce the `nlist` value to optimize memory usage.
- **Dimension Mismatch**: Ensure that the vector dimension matches the index configuration.
- **Import Errors**: Ensure FAISS and its dependencies are properly installed.
- **Index File Corruption**: Use try-except blocks to handle index file loading errors.

#### Troubleshooting Flowchart:
![Troubleshooting Flowchart](troubleshooting-flowchart.png)
*A visual guide to help you through common issues.*

---

## 6. FAQ

- **How do I handle very large datasets with FAISS?**  
  Consider using disk-based indices like `IndexIVFD` or `IndexIVFPQ` when memory is limited.

- **How do I improve search performance on large datasets?**  
  Use more advanced indexing strategies