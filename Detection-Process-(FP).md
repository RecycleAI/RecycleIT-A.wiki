### YOLO labeling format

Most annotation platforms support export at YOLO labeling format, providing one annotations text file per image. Each text file contains one bounding-box (BBox) annotation for each of the objects in the image. The annotations are normalized to the image size and lie within the range of 0 to 1. They are represented in the following format:

(object-class-ID) (X center) (Y center) (Box width) (Box height)

### YOLOv5 model results for Kaggle dataset

* The dataset used here is the Kaggle dataset which has 4 classes (Aluminium, Glass, PET, HDPE). It consists of over 4700 images of objects which are taken in various backgrounds.
* Data is then divided into trainset (3.5k), test set(475), and validation set(718).
* In preprocessing stage, data has been resized to 416x416 pixels.
* In order to augment the new dataset, the Roboflow website has been used. Augmentation is done in two fashions. First, the images have been rotated 15 degrees and then some of has been blurred and infused into the dataset. 
* The model then was trained on google colab with these parameters: img 416, batch 16, epochs 100.
* The results are as below:
<img ![](https://jqkhyy6zmz1-496ff2e9c6d22116-6006-colab.googleusercontent.com/data/plugin/images/individualImage?ts=1662116123.5015924&blob_key=WyIiLCJ0cmFpbi95b2xvdjVzX3Jlc3VsdHMiLCJGMV9jdXJ2ZSIsOTksMl0)>


