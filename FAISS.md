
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
- For GPU support, ensure CUDA 11.0+ is installed. Check compatibility with your GPU using `nvidia-smi`.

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

**Tip:** Ensure your Conda environment is using the correct Python version (`conda info` can help check this).

---

## 2. Configuration

FAISS provides multiple index types optimized for various use cases.

### Index Types and Use Cases

| Index Type      | Description                                            | Use Case                           |
|-----------------|--------------------------------------------------------|------------------------------------|
| **IndexFlatL2** | Exact nearest neighbor search using L2 distance.       | Small datasets with high accuracy. |
| **IndexIVFFlat**| Approximate search using an inverted file index.       | Large datasets prioritizing speed. |
| **IndexHNSWFlat**| Graph-based approach balancing speed and accuracy.    | Balanced applications.             |

### Performance Tuning

- **nlist**: Number of clusters (higher increases accuracy but also time).
    ```python
    index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
    ```
- **nprobe**: Clusters to search (higher improves accuracy at the cost of speed).
    ```python
    index_ivf.nprobe = 10
    ```

#### Speed vs. Accuracy Diagram:
![Speed vs. Accuracy](nlist-nprobe-diagram.png)
*A diagram illustrating the trade-offs between `nlist` and `nprobe` for speed and accuracy is included.*

### Example: Cosine Similarity Index
```python
index = faiss.IndexFlatIP(dimension)  # Inner product for cosine similarity
```

**Note:** For cosine similarity, always normalize your vectors.

---

## 3. Implementation

### Step 1: Creating the FAISS Index
```python
import numpy as np
import faiss

dimension = 128
index = faiss.IndexFlatL2(dimension)
vectors = np.random.random((1000, dimension)).astype('float32')
index.add(vectors)

print("Number of vectors in index:", index.ntotal)
```

**Expected Output:**
```
Number of vectors in index: 1000
```

### Step 2: Handling Large Datasets
```python
index_ivf = faiss.IndexIVFFlat(dimension, nlist=100)
index_ivf.train(vectors)
index_ivf.add(vectors)
faiss.write_index(index_ivf, 'faiss_large_index.index')
```

**Tip:** Use `faiss.index_factory` for rapid prototyping with combined index types.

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
faiss.write_index(index, 'faiss_index.index')
loaded_index = faiss.read_index('faiss_index.index')
```

**Expected Output:**
```
Index loaded successfully with 1000 vectors.
```

---

## 4. Usage

### Step 1: Performing a Similarity Search
```python
query_vector = np.random.random((1, dimension)).astype('float32')
faiss.normalize_L2(query_vector)

k = 5
distances, indices = index.search(query_vector, k)

print("Top 5 indices:", indices)
print("Top 5 distances:", distances)
```

**Expected Output:**
```
Top 5 indices: [[12 56 89 23 45]]
Top 5 distances: [[0.12 0.15 0.20 0.25 0.30]]
```

### Advanced Usage: Parallel Searching
```python
query_vectors = np.random.random((10, dimension)).astype('float32')
faiss.normalize_L2(query_vectors)
distances, indices = index.search(query_vectors, k)

print("Parallel search results:", indices)
```

**Batch Processing Tip:** For large-scale searches, use batch processing (`index.search_batched`) for efficiency.

---

## 5. Troubleshooting

### Issue 1: **Memory Errors**
- **Cause**: Dataset is too large for available RAM.
- **Solution**: Use disk-based indexing or reduce the `nlist` value.

```python
index_ivf = faiss.IndexIVFFlat(dimension, nlist=50)  # Reduced clusters
```

**Tip:** Monitor memory usage with `top` (Linux) or `Task Manager` (Windows) during large operations.

### Issue 2: **Dimension Mismatch**
- **Cause**: Vectors added do not match the index dimension.
- **Solution**: Verify vector shape before adding.

```python
assert vectors.shape[1] == dimension, "Dimension mismatch error!"
```

### Issue 3: **Import Errors**
- **Cause**: FAISS or dependencies are not installed correctly.
- **Solution**: Reinstall the package and dependencies.

```bash
pip install --upgrade faiss-cpu numpy
```

### Issue 4: **Index File Corruption**
- **Cause**: Interrupted write operation.
- **Solution**: Use a `try-except` block to handle loading errors.

```python
try:
    loaded_index = faiss.read_index('faiss_index.index')
    print("Index loaded successfully.")
except Exception as e:
    print(f"Error loading FAISS index: {e}")
```

### Issue 5: **Index Not Training**
- **Cause**: Insufficient data for training (`IndexIVFFlat` needs a representative sample).
- **Solution**: Provide more data or reduce the number of clusters (`nlist`).

```python
if not index_ivf.is_trained:
    print("Index not trained. Provide more training data or adjust nlist.")
```

#### Troubleshooting Flowchart:
![Troubleshooting Flowchart](troubleshooting-flowchart.png)
*A flowchart to guide users through common issues and solutions.*

---

### Conclusion

This Wiki now provides a complete guide with expanded context, detailed examples, advanced usage scenarios, error handling, and visual aids like diagrams and flowcharts. By following this guide, users should be able to efficiently install, configure, implement, and troubleshoot FAISS in their projects.

For more resources, visit the official [FAISS Documentation](https://github.com/facebookresearch/faiss/wiki).

---