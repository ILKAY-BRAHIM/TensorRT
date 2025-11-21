# TensorRT Plugin Build Changes

This document describes the modifications made to build TensorRT plugins version 10.9.0 with Python 3.12 support.

## Changes Made

### 1. Version Update (10.3.0 → 10.9.0)

Updated TensorRT version to match the runtime library version 10.9.0.34.

#### Modified Files:
- **`TensorRT/include/NvInferVersion.h`**
  - Changed `NV_TENSORRT_MINOR` from `3` to `9`
  - Changed `NV_TENSORRT_BUILD` from `26` to `34`

- **`TensorRT/VERSION`**
  - Changed from `10.3.0.26` to `10.9.0.34`

**Result:** Build now generates `libnvinfer_plugin.so.10.9.0` instead of `libnvinfer_plugin.so.10.3.0`

### 2. Docker Configuration Updates

Updated the Ubuntu 24.04 Dockerfile to use TensorRT 10.9.0.34 with local installation.

#### Modified File:
- **`TensorRT/docker/ubuntu-24.04_deepstream_8.Dockerfile`**

#### Changes:
- **Line 31:** Set `ENV TRT_VERSION=10.9.0.34`
  - Updated to match the new TensorRT version

- **Lines 111-114:** Changed TensorRT installation method
  - **Before:** Downloading from NVIDIA website (commented out lines 97-110)
  - **After:** Using local TensorRT tarball
  ```dockerfile
  COPY docker/TensorRT-10.9.0.34.Linux.x86_64-gnu.cuda-12.8.tar.gz /tmp/
  RUN tar -xf /tmp/TensorRT-10.9.0.34.Linux.x86_64-gnu.cuda-12.8.tar.gz -C /tmp
  RUN cp -a /tmp/TensorRT-10.9.0.34/lib/*.so* /usr/lib/x86_64-linux-gnu
  RUN pip3 install /tmp/TensorRT-10.9.0.34/python/tensorrt-10.9.0.34-cp312-none-linux_x86_64.whl
  ```
  - This avoids download issues and speeds up builds

- **Lines 92-93:** Added Python virtual environment
  ```dockerfile
  RUN python3 -m venv /opt/venv
  ENV PATH="/opt/venv/bin:$PATH"
  ```
  - Isolates Python dependencies for cleaner package management

**Result:** Faster, more reliable Docker builds with proper dependency isolation

### 3. Python 3.12 Compatibility

Added support for Python 3.11+ (including Python 3.12) in the requirements file to fix Docker build errors on Ubuntu 24.04.

#### Modified File:
- **`TensorRT/requirements.txt`**

#### Changes:
- **TensorFlow:** Added `tensorflow[and-cuda]>=2.16.1` for Python ≥3.11
  - Original versions (2.12.0) only supported up to Python 3.10
  - TensorFlow 2.16.1+ is required for Python 3.12 support

- **ONNXRuntime:** Added `onnxruntime>=1.18.0` for Python ≥3.11
  - Previous versions only specified for Python <3.10 and ==3.10

- **PyTorch:** Added `torch>=2.1.0` for Python ≥3.11 (both x86_64 and aarch64)
  - Original CUDA 11.3 versions were for older Python versions
  - PyTorch 2.1.0+ includes Python 3.12 support

- **TorchVision:** Added `torchvision>=0.16.0` for Python ≥3.11
  - Matches the PyTorch version requirements

**Result:** Docker builds now succeed on Ubuntu 24.04 with Python 3.12

## Docker Build Instructions

### Building the Docker Image:

```bash
cd TensorRT/docker
docker build -f ubuntu-24.04_deepstream_8.Dockerfile -t tensorrt-plugins:10.9.0 ..
```

**Prerequisites:**
- Place `TensorRT-10.9.0.34.Linux.x86_64-gnu.cuda-12.8.tar.gz` in `TensorRT/docker/` directory
- Place `cmake-3.14.4-Linux-x86_64.sh` in `TensorRT/docker/` directory

### Running the Container:

```bash
docker run --gpus all -it --rm -v $(pwd):/workspace/TensorRT tensorrt-plugins:10.9.0
```

## Build Instructions

### Inside Docker Container:

```bash
cd $TRT_OSSPATH
mkdir -p build && cd build
cmake .. -DTRT_LIB_DIR=$TRT_LIBPATH -DTRT_OUT_DIR=`pwd`/out
make -j$(nproc)
```

**Output:** `build/out/libnvinfer_plugin.so.10.9.0`

### Build Parameters:
- **`TRT_LIB_DIR`**: Directory containing pre-built TensorRT runtime libraries
- **`TRT_OUT_DIR`**: Output directory for compiled plugin libraries

## Environment Requirements

- **TensorRT Runtime:** 10.9.0.34
- **CUDA:** 12.x (compatible with TensorRT 10.9)
- **Python:** 3.7+ (with specific package versions per Python version)
- **CMake:** 3.13 or higher

## Compatibility Matrix

| Python Version | TensorFlow | ONNXRuntime | PyTorch | TorchVision |
|----------------|------------|-------------|---------|-------------|
| < 3.10         | 2.12.0     | 1.8.1       | 1.10.2  | 0.11.3      |
| == 3.10        | 2.12.0     | 1.12.1      | 1.11.0  | 0.12.0      |
| >= 3.11        | >= 2.16.1  | >= 1.18.0   | >= 2.1.0| >= 0.16.0   |

## Notes

- All changes maintain backward compatibility with older Python versions
- Version numbers use environment markers to install correct packages per Python version
- The plugin library version must match the TensorRT runtime library version

