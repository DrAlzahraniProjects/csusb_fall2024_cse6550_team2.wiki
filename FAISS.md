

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
- **Python**: 3.6 or higher (Tested on Python 3.6 to 3.11).
- **CUDA**: 11.0+ for GPU support. Verify compatibility by running `nvidia-smi` (Linux) or checking your GPU model's compatibility online.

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

**Expected Output**:  
You should see a message like `Successfully installed faiss-cpu` or `faiss-gpu`.

### Step 3: Alternative Installation via Conda
```bash
conda install -c pytorch faiss-cpu
```

**Tip**: Ensure your Conda environment uses the correct Python version. Run `conda info` to check the details.

### Common Installation Issues:
- **Permission denied**: Use `sudo` (Linux/Mac) or ensure your virtual environment has the necessary permissions.
- **CUDA not found**: Ensure CUDA 11.0+ is installed and that your GPU driver supports the selected version.
- **ImportError**: Check for conflicting versions of `faiss` or `torch`.

---

## 2. Configuration

### Index Types and Use Cases
FAISS offers various index types optimized for different use cases based on speed, accuracy, and memory usage. Choose the best one for your project based on your needs.

| Index Type        | Description                                           | Use Case                                           |
|-------------------|-------------------------------------------------------|----------------------------------------------------|
| **IndexFlatL2**   | Exact nearest neighbor search using L2 distance.      | Small datasets requiring high accuracy.            |
| **IndexIVFFlat**  | Approximate search using an inverted file index.      | Large datasets, prioritizing speed over accuracy.  |
| **IndexHNSWFlat** | Graph-based search balancing speed and accuracy.     | Ideal for datasets needing both speed and precision.|
| **IndexIVFPQ**    | Compressed index using product quantization.          | Suitable for memory-constrained environments.      |

### Performance Tuning
- **nlist**: Number of clusters. Higher values improve accuracy but add processing time.
    ```python
    index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
    ```

- **nprobe**: Number of clusters to search. Higher values improve accuracy but reduce speed.
    ```python
    index_ivf.nprobe = 10
    ```

#### Speed vs. Accuracy Trade-Off:
![Speed vs. Accuracy](nlist-nprobe-diagram.png)  
*A diagram illustrating the trade-offs between `nlist` and `nprobe`. Increasing `nlist` improves accuracy but adds processing time, while increasing `nprobe` enhances precision at the cost of speed.*

### Example: Cosine Similarity Index
For cosine similarity (using inner product):
```python
index = faiss.IndexFlatIP(dimension)  # Inner product for cosine similarity
```
**Important**: Always normalize vectors before using cosine similarity:
```python
faiss.normalize_L2(query_vector)
```

### Advanced Configuration Tips:
- **Massive Datasets**: Use `IndexIVFPQ` or `IndexIVFD` for efficient memory usage.
- **Real-Time Applications**: Fine-tune `IndexHNSWFlat` for both high precision and speed. Adjust the `efConstruction` parameter for further optimization.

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

# Add vectors to the FAISS index
index.add(vectors)

print("Number of vectors in index:", index.ntotal)
```

**Expected Output**:  
```
Number of vectors in index: 1000
```

### Step 2: Handling Large Datasets
For large datasets, use disk-based indices to avoid memory overflow:
```python
# Create an IVF index and train it with the data
index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
index_ivf.train(vectors)

# Add vectors to the trained index
index_ivf.add(vectors)

# Save the index to a file
faiss.write_index(index_ivf, 'faiss_large_index.index')
```

**Tip**: Use `faiss.index_factory` to quickly create indices using multiple strategies.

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

**Expected Output**:
```
Top 5 indices: [[12 56 89 23 45]]  
Top 5 distances: [[0.12 0.15 0.20 0.25 0.30]]
```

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

**Tip for Batch Processing**: Use `index.search_batched` for large-scale searches with many queries.

---

## 5. Troubleshooting

### Common Issues:
- **Memory Errors**: Consider using disk-based indices or reduce the `nlist` value to optimize memory usage.
- **Dimension Mismatch**: Ensure the vector dimension matches the index configuration. Double-check the `dimension` parameter in `IndexFlatL2` or other index types.
- **Import Errors**: Verify that FAISS and its dependencies (NumPy, CUDA) are installed correctly.
- **Index File Corruption**: Use try-except blocks to handle index file loading errors.

#### Troubleshooting Flowchart:
![Troubleshooting Flowchart](troubleshooting-flowchart.png)  
*A visual guide to troubleshoot common FAISS issues. If you encounter memory issues, consider switching to a disk-based index or verifying your CUDA version.*

---

## 6. FAQ

- **How do I handle very large datasets with FAISS?**  
  Use disk-based indices like `IndexIVFD` or `IndexIVFPQ` to efficiently handle large datasets when memory is limited. Break datasets into smaller chunks if necessary.

- **How do I improve search performance on large datasets?**  
  Use indexing strategies like `IndexHNSWFlat` or `IndexIVFPQ` for faster searches. Fine-tune the `nlist` and `nprobe` parameters for a balance between performance and accuracy.

- **What should I do if FAISS is not recognizing my GPU?**  
  Ensure CUDA 11.0+ is properly installed and that your GPU driver supports the version. Use `nvidia-smi` to check if your GPU is available.

- **How can I optimize FAISS for real-time applications?**  
  Use `IndexHNSWFlat` for faster results with minimal accuracy trade-offs. Fine-tune parameters like `efConstruction` to optimize performance for real-time applications.

---

## 7. Contributing

We welcome contributions to the FAISS project! To get started, please follow these guidelines:

- **Reporting Issues**: If you encounter any bugs or issues, please open an issue in the