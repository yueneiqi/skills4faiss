# Install Faiss for C++

Build and install Facebook AI Similarity Search (Faiss) library for C++ development on Linux systems.

## Prerequisites

The following dependencies are required:
- C++17 compiler (GCC 5.4+)
- CMake 3.13+
- OpenBLAS (or Intel MKL for better performance)
- OpenMP

### Install Dependencies (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git libopenblas-dev libomp-dev
```

## Installation Steps

### 1. Clone Faiss Repository

```bash
cd /path/to/workspace
git clone https://github.com/facebookresearch/faiss.git
cd faiss
```

### 2. Configure with CMake

**CPU-only build (recommended for most users):**

```bash
cmake -B build \
  -DFAISS_ENABLE_GPU=OFF \
  -DFAISS_ENABLE_PYTHON=OFF \
  -DFAISS_ENABLE_C_API=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DFAISS_OPT_LEVEL=avx2 \
  -DBUILD_TESTING=OFF \
  -DBUILD_SHARED_LIBS=ON \
  .
```

**GPU build (requires CUDA):**

```bash
cmake -B build \
  -DFAISS_ENABLE_GPU=ON \
  -DCUDAToolkit_ROOT=/usr/local/cuda \
  -DFAISS_ENABLE_PYTHON=OFF \
  -DFAISS_ENABLE_C_API=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DFAISS_OPT_LEVEL=avx2 \
  -DBUILD_TESTING=OFF \
  -DBUILD_SHARED_LIBS=ON \
  .
```

### 3. Build Libraries

```bash
# Build all targets
make -C build -j$(nproc) faiss faiss_avx2 faiss_c faiss_c_avx2
```

### 4. Install

**System-wide installation (requires sudo):**

```bash
sudo cmake --install build
```

**Local installation (no sudo required):**

```bash
mkdir -p install
cmake --install build --prefix ./install
```

## Usage

### Compiler Flags

For local installation:

```bash
g++ -std=c++17 -O2 \
  -I/path/to/faiss/install/include \
  -L/path/to/faiss/install/lib \
  your_program.cpp -o your_program \
  -lfaiss -lopenblas -fopenmp \
  -Wl,-rpath,/path/to/faiss/install/lib
```

### CMake Integration

Add to your `CMakeLists.txt`:

```cmake
# For system installation
find_package(faiss REQUIRED)
target_link_libraries(your_target PRIVATE faiss)

# For local installation
set(faiss_DIR "/path/to/faiss/install/share/faiss")
find_package(faiss REQUIRED)
target_link_libraries(your_target PRIVATE faiss)
```

## Verification

Create a test file `test_faiss.cpp`:

```cpp
#include <faiss/IndexFlat.h>
#include <iostream>
#include <vector>
#include <cstdlib>

int main() {
    int d = 64;      // dimension
    int nb = 100;    // database size
    int nq = 5;      // number of queries

    std::vector<float> xb(d * nb);
    std::vector<float> xq(d * nq);

    for (int i = 0; i < d * nb; i++) xb[i] = drand48();
    for (int i = 0; i < d * nq; i++) xq[i] = drand48();

    faiss::IndexFlatL2 index(d);
    index.add(nb, xb.data());

    std::cout << "Index contains " << index.ntotal << " vectors" << std::endl;

    int k = 4;
    std::vector<faiss::idx_t> I(k * nq);
    std::vector<float> D(k * nq);

    index.search(nq, xq.data(), k, D.data(), I.data());

    std::cout << "Faiss C++ installation verified!" << std::endl;
    return 0;
}
```

## CMake Options Reference

| Option | Default | Description |
|--------|---------|-------------|
| `FAISS_ENABLE_GPU` | ON | Build GPU indices (requires CUDA) |
| `FAISS_ENABLE_PYTHON` | ON | Build Python bindings |
| `FAISS_ENABLE_C_API` | OFF | Build C API wrapper |
| `FAISS_OPT_LEVEL` | generic | SIMD optimization: generic, avx2, avx512 |
| `BUILD_SHARED_LIBS` | OFF | Build shared libraries (.so) |
| `BUILD_TESTING` | ON | Build test suite |
| `CMAKE_BUILD_TYPE` | - | Release for optimizations |
| `BLA_VENDOR` | - | BLAS vendor (Intel10_64_dyn for MKL) |

## Installed Files

After installation:

```
install/
├── include/faiss/       # C++ headers
│   ├── Index.h
│   ├── IndexFlat.h
│   ├── IndexIVF*.h
│   ├── IndexHNSW.h
│   └── c_api/           # C API headers
├── lib/
│   ├── libfaiss.so      # Main library
│   ├── libfaiss_avx2.so # AVX2 optimized
│   ├── libfaiss_c.so    # C API
│   └── libfaiss_c_avx2.so
└── share/faiss/         # CMake config
```

## References

- [Faiss GitHub Repository](https://github.com/facebookresearch/faiss)
- [Faiss Wiki - Installing Faiss](https://github.com/facebookresearch/faiss/wiki/Installing-Faiss)
- [INSTALL.md](https://github.com/facebookresearch/faiss/blob/main/INSTALL.md)
