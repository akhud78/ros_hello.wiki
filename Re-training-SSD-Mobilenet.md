## Links
- [Re-training SSD-Mobilenet](https://github.com/dusty-nv/jetson-inference/blob/master/docs/pytorch-ssd.md)
## Setup
```
$ cd jetson-inference/python/training/detection/ssd
$ wget https://nvidia.box.com/shared/static/djf5w54rjvpqocsiztzaandq1m3avr7c.pth \
  -O models/mobilenet-v1-ssd-mp-0_675.pth
$ pip3 install -v -r requirements.txt
```
This will download the base model to ssd/models and install some required Python packages. The base model was already pre-trained on a different dataset (PASCAL VOC) so that we don't need to train SSD-Mobilenet from scratch, which would take much longer. Instead we'll use transfer learning to fine-tune it to detect new object classes of our choosing.

## Downloading the Data
- [Open Images dataset](https://storage.googleapis.com/openimages/web/visualizer/index.html?set=train&type=detection&c=%2Fm%2F0fp6w)
  - [class list](https://github.com/dusty-nv/pytorch-ssd/blob/master/open_images_classes.txt)
- The classes that we'll be using are
  - Bottle
  - Drink
  - Human arm
  - Human body
  - Human hand
  - Human head
  - Mobile phone
### Limiting the Amount of Data
```
$ python3 open_images_downloader.py --stats-only --class-names \
  "Bottle,Drink,Human arm,Human body,Human hand,Human head,Mobile phone"
...
2020-08-21 11:00:28 - Requested 7 classes, found 7 classes
2020-08-21 11:00:28 - Read annotation file data/train-annotations-bbox.csv
2020-08-21 11:00:40 - Available train images:  96952
2020-08-21 11:00:40 - Available train boxes:   692155
```
```
$ python3 open_images_downloader.py --max-images=5000 --class-names \
"Bottle,Drink,Human arm,Human body,Human hand,Human head,Mobile phone"
...
-------------------------------------
 'train' set statistics
-------------------------------------
  Image count:  3923
  Bounding box count:  26537
  Bounding box distribution: 
    Human arm:  7525/26537 = 0.28
    Human head:  6726/26537 = 0.25
    Human body:  6147/26537 = 0.23
    Human hand:  2745/26537 = 0.10
    Drink:  1733/26537 = 0.07
    Bottle:  1438/26537 = 0.05
    Mobile phone:  223/26537 = 0.01
 

-------------------------------------
 'validation' set statistics
-------------------------------------
  Image count:  265
  Bounding box count:  971
  Bounding box distribution: 
    Human head:  282/971 = 0.29
    Human body:  260/971 = 0.27
    Human arm:  240/971 = 0.25
    Human hand:  155/971 = 0.16
    Drink:  16/971 = 0.02
    Bottle:  11/971 = 0.01
    Mobile phone:  7/971 = 0.01
 

-------------------------------------
 'test' set statistics
-------------------------------------
  Image count:  810
  Bounding box count:  3393
  Bounding box distribution: 
    Human arm:  1028/3393 = 0.30
    Human head:  958/3393 = 0.28
    Human body:  745/3393 = 0.22
    Human hand:  563/3393 = 0.17
    Drink:  46/3393 = 0.01
    Bottle:  39/3393 = 0.01
    Mobile phone:  14/3393 = 0.00

-------------------------------------
 Overall statistics
-------------------------------------
  Image count:  4998
  Bounding box count:  30901

...
2020-08-21 11:02:02 - Starting to download 4998 images.
...
2020-08-21 11:10:23 - Downloaded 4900 images.
2020-08-21 11:10:46 - Task Done.
```
## Training the SSD-Mobilenet Model
```
python3 train_ssd.py --model-dir=models/driver --batch-size=8 --num-epochs=30
2020-08-21 11:12:30 - Epoch: 0, Step: 10/491, Avg Loss: 13.4088, Avg Regression Loss 5.3025, Avg Classification Loss: 8.1063
...
2020-08-21 11:14:08 - Saved model models/driver/mb1-ssd-Epoch-0-Loss-5.266138988382676.pth
...

```
## Converting the Model to ONNX
```
python3 onnx_export.py --model-dir=models/driver
...
found best checkpoint with loss 4.098517 (models/driver/mb1-ssd-Epoch-26-Loss-4.098516989837993.pth)
...
model exported to:  models/driver/ssd-mobilenet.onnx
```
## Processing Images with TensorRT
To run these commands, the working directory of your terminal should still be located in: `jetson-inference/python/training/detection/ssd/`

```
mkdir -p test_driver/c1
detectnet --model=models/driver/ssd-mobilenet.onnx --labels=models/driver/labels.txt \
          --input-blob=input_0 --output-cvg=scores --output-bbox=boxes \
          "~/seine/images/driver/c1/*.jpg" test_driver/c1
```
## Running the Live Camera Program

