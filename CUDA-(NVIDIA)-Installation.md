To date, the Docker image utilizes **CUDA version 11.8.0** and **TensorFlow version 2.10.0**. Therefore, the Nvidia Toolkit that needs to be installed should be equal to or greater than the CUDA version. Additionally, the tested and compatible CuDNN version for this project is 8.8.x, depending on the installed CUDA toolkit version.

For example, If you have installed CUDA Toolkit 12.2, you need to install CuDNN v8.8.1 for CUDA 12.x.

* To check which CUDA version is installed on your computer (if you have ever installed it), execute `nvcc --version` in your terminal.

* You should also verify that if it's installed, it must be included in the PATH. For example, `CUDA_PATH: C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0`.
* Add the path to the bin directory to the PATH: `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\bin`.

## Download Links

* [CUDA Toolkit 12.2' from the official Nvidia Developer website](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local)

* [NVIDIA CuDNN Archive](https://developer.nvidia.com/rdp/cudnn-archive)