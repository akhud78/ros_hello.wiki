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
  - Human arm
  - Human eye
  - Human hand
  - Human head
  - Human nose
### Limiting the Amount of Data
```
$ python3 open_images_downloader.py --stats-only --class-names \
  "Human arm,Human eye,Human hand,Human head,Human nose"
...
2020-08-21 12:30:25 - Requested 5 classes, found 5 classes
2020-08-21 12:30:25 - Read annotation file data/train-annotations-bbox.csv
2020-08-21 12:30:37 - Available train images:  63710
2020-08-21 12:30:37 - Available train boxes:   559831
```
```
$ python3 open_images_downloader.py --max-images=5000 --class-names \
"Human arm,Human eye,Human hand,Human head,Human nose"
...
-------------------------------------
 'train' set statistics
-------------------------------------
  Image count:  3701
  Bounding box count:  32068
  Bounding box distribution: 
    Human arm:  11297/32068 = 0.35
    Human head:  9695/32068 = 0.30
    Human eye:  4128/32068 = 0.13
    Human hand:  4073/32068 = 0.13
    Human nose:  2875/32068 = 0.09
...
2020-08-21 12:32:57 - Starting to download 4999 images.
...
2020-08-21 12:44:41 - Downloaded 4900 images.
2020-08-21 12:45:19 - Task Done.
```
## Training the SSD-Mobilenet Model
```
python3 train_ssd.py --model-dir=models/human --batch-size=12 --num-epochs=30 # GPU: GTX-1070
2020-08-21 12:47:38 - Epoch: 0, Step: 10/309, Avg Loss: 12.8023, Avg Regression Loss 5.6208, ...
...
2020-08-21 12:49:14 - Saved model models/human/mb1-ssd-Epoch-0-Loss-5.953541505627516.pth
...
2020-08-21 13:35:12 - Saved model models/human/mb1-ssd-Epoch-29-Loss-4.839355590866833.pth
2020-08-21 13:35:12 - Task done, exiting program.
```
## Converting the Model to ONNX
```
python3 onnx_export.py --model-dir=models/human
...
found best checkpoint with loss 4.839356 
  (models/human/mb1-ssd-Epoch-29-Loss-4.839355590866833.pth)
...
model exported to:  models/human/ssd-mobilenet.onnx

```
## Processing Images with TensorRT
To run these commands, the working directory of your terminal should still be located in: `jetson-inference/python/training/detection/ssd/`

```
mkdir -p test_human/c1
detectnet --model=models/human/ssd-mobilenet.onnx \
  --labels=models/human/labels.txt \
  --input-blob=input_0 --output-cvg=scores --output-bbox=boxes \
  "~/seine/images/driver/c1/*.jpg" test_human/c1
```
## Running the Live Camera Program
```
detectnet --model=models/human/ssd-mobilenet.onnx \
  --labels=models/human/labels.txt \
  --input-blob=input_0 --output-cvg=scores --output-bbox=boxes \
  csi://0
```
## Misc
### ssd-human-v2
```
python3 open_images_downloader.py --max-images=10000 --class-names \
"Human arm,Human eye,Human hand,Human head,Human nose,Human face"
...
python3 train_ssd.py --model-dir=models/human --batch-size=12 --num-epochs=30 # GPU: GTX-1070
```

### ssd-human-v3
```
python3 open_images_downloader.py --max-images=15000 --class-names \
"Human arm,Human eye,Human hand,Human head,Human nose,Human hair"
...
python3 train_ssd.py --model-dir=models/human --batch-size=12 --num-epochs=30
```
### ssd-drink-v1
```
python3 open_images_downloader.py --max-images=5000 --class-names "Drink"
...
python3 train_ssd.py --model-dir=models/drink --batch-size=12 --num-epochs=30
```