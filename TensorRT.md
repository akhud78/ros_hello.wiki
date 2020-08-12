## Documentation
- [TensorRT 7.1.3 Developer Guide](https://docs.nvidia.com/deeplearning/tensorrt/developer-guide/index.html)
- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt) - Programmable Inference Accelerator
- https://elinux.org/TensorRT
- [How to Install JetPack](https://docs.nvidia.com/jetson/jetpack/install-jetpack/index.html)
## Version
### TensorRT and CUDA
```
$ dpkg -l | grep TensorRT
ii  graphsurgeon-tf  7.1.3-1+cuda10.2  amd64  GraphSurgeon for TensorRT package
ii  libnvinfer-bin   7.1.3-1+cuda10.2  amd64  TensorRT binaries
```
### cuDNN
```
$ cat /usr/include/cudnn_version.h | grep CUDNN_MAJOR -A 2
#define CUDNN_MAJOR 8
```
## ONNX
- [ONNX](https://onnx.ai/get-started.html) home
    - [ONNX Tutorials](https://github.com/onnx/tutorials#onnx-tutorials) github
- [ONNX Runtime integration with NVIDIA TensorRT in preview](https://azure.microsoft.com/en-us/blog/onnx-runtime-integration-with-nvidia-tensorrt-in-preview/)
- [Converting the Model to ONNX](https://github.com/dusty-nv/jetson-inference/blob/master/docs/pytorch-cat-dog.md#converting-the-model-to-onnx) jetson-inference
- [Blobs, Layers, and Nets: anatomy of a Caffe model](https://caffe.berkeleyvision.org/tutorial/net_layer_blob.html) (n, k, h, w)