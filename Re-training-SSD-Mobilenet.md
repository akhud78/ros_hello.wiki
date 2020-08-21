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
  - Coffee cup
  - Drink
  - Human face
  - Human hand
  - Human head
  - Mobile phone
  - Person
  - Tablet computer
### Limiting the Amount of Data
```
$ python3 open_images_downloader.py --stats-only --class-names "Bottle, Coffee cup, Drink, Human face, Human hand, Mobile phone, Tablet computer"
```