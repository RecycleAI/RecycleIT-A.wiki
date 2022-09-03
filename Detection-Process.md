### YOLO labeling format

Most annotation platforms support export at YOLO labeling format, providing one annotations text file per image. Each text file contains one bounding-box (BBox) annotation for each of the objects in the image. The annotations are normalized to the image size and lie within the range of 0 to 1. They are represented in the following format:

(object-class-ID) (X center) (Y center) (Box width) (Box height)

### YOLOv5 model results on Kaggle dataset

* The dataset used here is the Kaggle dataset which has 4 classes (Aluminium, Glass, PET, HDPE). It consists of over 4700 images of objects which are photographed on various backgrounds. The dataset is annotated as explained in the former part (.txt file).

    https://www.kaggle.com/datasets/arkadiyhacks/drinking-waste-classification
* Data is divided into trainset (3.5k), test set (475), and validation set (718).
* In the preprocessing stage, data has been resized to 416x416 pixels.
* In order to augment the new dataset, the Roboflow website has been used. Augmentation is done in two fashions. First, the images have been rotated 15 degrees and then some of them have been blurred and infused into the dataset. 
* The model then was trained on google colab with these parameters: image size 416, batch 16, epochs 100. 
* The results are as below:
<img src="https://user-images.githubusercontent.com/47525115/188216688-4591885b-84f8-4c08-a608-b880cb789e0a.png" width="950">


* The model was also tested on an object which is specific to Iran and the result is as below: (class 3 => PET)
<img src="https://user-images.githubusercontent.com/47525115/188219163-af6c1834-3b71-43d9-bbf5-902a651e2a7f.jpg" width="350">



### YOLOR model results on Kaggle dataset
The next step is about trying the YOLOR model on the same dataset in order to compare the results with the YOLOv5 model in the local environment.


