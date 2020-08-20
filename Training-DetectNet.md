# DIGITS
## Links
- [Deep Learning for Object Detection with DIGITS](https://developer.nvidia.com/blog/deep-learning-object-detection-digits/)
- [Locating Objects with DetectNet](https://github.com/dusty-nv/jetson-inference/blob/20200714/docs/detectnet-training.md) - dusty
- [How to train a two class Detectnet Neural Network on DIGITS](https://www.deeplearning-blog.com/2020/01/31/how-to-train-a-two-class-detectnet-neural-network-on-digits)
- [Training a Fish Detector with NVIDIA DetectNet](https://jkjung-avt.github.io/detectnet-training/) JK Jung's blog
## Running DIGITS
- https://github.com/NVIDIA/DIGITS
- [Getting Started With The DIGITS Container](https://docs.nvidia.com/deeplearning/digits/digits-container-getting-started/index.html)
=> [rel_18.04](https://docs.nvidia.com/deeplearning/digits/digits-release-notes/rel_18.04.html#rel_18.04)
```
$ DROOT='/mnt/EXT' # or `/mnt/IOTA`
$ cd $DROOT/DATA/egohands_kitti_formatted # dataset directory
$ docker run --runtime=nvidia --rm --name digits -d -p 5000:5000 \
  -v /etc/group:/etc/group:ro -v /etc/passwd:/etc/passwd:ro \
  -u $(id -u):$(id -g) -e HOME=$HOME -e USER=$USER \
  -v $DROOT/digits/jobs:/workspace/jobs \
  -v $DROOT/DATA/models:/opt/models \
  -v $(pwd):/mnt \
  nvcr.io/nvidia/digits:18.04
```
- To start using DIGITS, open up your web browser and navigate to http://localhost:5000/
- To stop DIGITS container  
```
$ docker stop digits
```
## Prepare Egohands Dataset 
- [Hand Detection Tutorial](https://github.com/jkjung-avt/hand-detection-tutorial) - See `Setup` and `Training` only

The prepare_egohands.py script downloads the 'egohands' dataset and convert its annotations to KITTI format. When finished, the following files should be present in the folder. Note there are totally 4,800 jpg images in the 'egohands' dataset.
```
$ python3 prepare_egohands.py
```
- Split the jpg images into 'train' (4,300) and 'val' (500) sets
```
avk@zwork:/mnt/EXT/DATA/egohands_kitti_formatted$ tree -d
.
├── train
│   ├── images
│   └── labels
└── val
    ├── images
    └── labels
```
- DetectNet label txt files example (yes, use `car` not `hand` and i don't know why)
```
car 0 0 0 488 581 735 720 0 0 0 0 0 0 0 0
```

## Training with DIGITS 
### Importing Dataset

- [Importing the Detection Dataset into DIGITS](https://github.com/dusty-nv/jetson-inference/blob/20200714/docs/detectnet-training.md#importing-the-detection-dataset-into-digits)
- New Object Detection Dataset
```
Training image folder: /mnt/train/images
Training label folder: /mnt/train/labels
Validation image folder: /mnt/val/images
Validation label folder: /mnt/val/labels
Pad image (Width x Height): 1280 x 720
Custom classes: dontcare, car
Group Name: Detection
Dataset Name: Egohands
```
### Creating DetectNet Model 
- [Creating DetectNet Model with DIGITS](https://github.com/dusty-nv/jetson-inference/blob/20200714/docs/detectnet-training.md#creating-detectnet-model-with-digits)
- New Object Detection Model
```
Select Dataset: Egohands
Training epochs: 100
Subtract Mean: none
Solver Type: Adam
Base learning rate: 0.0001
Select Show advanced learning options
Policy: Exponential Decay
Gamma: 0.95
Batch size: 2 # GTX-1070 with 8GB memory
Batch Accumulation: 5
Group Name: Detection
Model Name: Egohands
```
- Download [detectnet_network.prototxt](https://raw.githubusercontent.com/NVIDIA/caffe/caffe-0.15/examples/kitti/detectnet_network.prototxt) 
- Modify image width and height correctly (1280x720) in the prototxt file  
- In `Custom Network` copy/paste the contents of prototxt file
- Download [KITTI weights](https://disq.us/url?url=https%3A%2F%2Fdrive.google.com%2Ffile%2Fd%2F1D3kSf2TPbR_QRi9dOriPsBerfEgXIcG0%2Fview%3Fusp%3Dsharing%3ALk2MBWwoo0NXFdRvSU01eamiQ7o&cuid=4880657) to `$DROOT/DATA/models`
- Then specify the path to your `KITTI weights` under the Pretrained Model field
  - Pretrained model: `/opt/models/20170811-171849-bace_epoch_30.0/snapshot_iter_11970.caffemodel`
### Testing
- [Testing DetectNet Model Inference in DIGITS](https://github.com/dusty-nv/jetson-inference/blob/20200714/docs/detectnet-training.md#testing-detectnet-model-inference-in-digits)
- Download [jk-son-hands.jpg](https://github.com/jkjung-avt/hand-detection-tutorial/blob/master/data/jk-son-hands.jpg) for `Test One` image
