# Detection Metrics
**1. Intersection Over Union**

Intersection over Union (IoU) is a metric that quantifies the degree of overlap between two regions.
 IoU metric evaluates the correctness of a prediction. The value ranges from 0 to 1. With the help of IoU threshold value, we can decide whether a prediction is True Positive, False Positive, or False Negative.

IoU is useful through tresholding, that is, we need a threshold (α, say) and using this threshold we can decide if a detection is correct or not.

***

**2. Confusion Matrix**

<img src="https://i1.wp.com/dataaspirant.com/wp-content/uploads/2020/08/12-Confusion-matrix-full-representation.png?ssl= " width="350">

In object detection, the correctness of the prediction (TP, FP, or FN) is decided with the help of IoU threshold. Whereas in image segmentation, it is decided by referencing the Ground Truth pixels. Ground truth meaning known objects.

Object detection predictions based on IoU

<img src=" https://learnopencv.com/wp-content/uploads/2022/08/mean-average-precision-map-birds-prediction-types.jpg" width="450">

Image segmentation predictions based on Ground Truth Mask

<img src="https://learnopencv.com/wp-content/uploads/2022/08/mean-average-precision-map-segmentation-iou.jpg" width="450">

***

**3. Precision**

P  =  TP/(TP + FP) 

***

**4. Recall**

R = TP / (TP + FN) 

***
**5. Average Precision(AP)**

it is the area under the precision-recall curve. APα means that AP precision is evaluated at α IoU theshold. AP is calculated individually for each class. 

<img src="https://learnopencv.com/wp-content/uploads/2022/08/mean-average-precision-map-final-precision-interpolated-graph.png" width="450">

***

**6. mAP**
Mean Average Precision or mAP is the average of AP over all detected classes.

mAP = 1/n * sum(AP), where n is the number of classes.

***

**7. Average recall**

Average recall (AR) is also a numerical metric that can be used to compare detector performance. In essence, AR is the recall averaged over all 
IoU ∈ [0.5, 1.0] and can be computed as two times the area under the recall-IoU curve:

AR = 2∫recall(o)do ,where o is IoU

***

**8. Mean average recall**

Mean average recall is defined as the mean of AR across all K classes.

***

**9. Inference Time**

The inference time is how long is takes for a forward propagation. To get the number of Frames per Second, we divide 1/inference time.

# Detection Models
The state-of-the-art object detection methods can be categorized into two main types: One-stage vs. two-stage object detectors.
n general, deep learning based object detectors extract features from the input image or video frame.

An object detector solves two subsequent tasks:

1. Find an arbitrary number of objects (possibly even zero).

2. Classify every single object and estimate its size with a bounding box.

**1. Two-stage detectors**

* The two-stage architecture involves (1) object region proposal with conventional Computer Vision methods or deep networks, followed by (2) object classification based on features extracted from the proposed region with bounding-box regression.
* Two-stage methods achieve the highest detection accuracy but are typically slower. Because of the many inference steps per image, the performance (frames per second) is not as good as one-stage detectors.
* Various two-stage detectors include region convolutional neural network (RCNN), with evolutions Faster R-CNN or Mask R-CNN. The latest evolution is the granulated RCNN (G-RCNN)

**2. One-stage detectors**
* One-stage object detectors prioritize inference speed and are super fast but not as good at recognizing irregularly shaped objects or a group of small objects.
* The most popular one-stage detectors include the YOLO, SSD, and RetinaNet. The latest real-time detectors are YOLOv4-Scaled (2020) and YOLOR (2021). View the benchmark comparisons below.
* The main advantage of single-stage is that those algorithms are generally faster than multi-stage detectors and structurally simpler.

**3. Comparison above different types of detection algorithms**
Frames per second

<img src="https://miro.medium.com/max/875/1*EQKFp_c6jMYcDZbIwbEOzA.png"  width="460">

Accuracy

<img src="https://miro.medium.com/max/875/1*tOkQQ5g2Tp5xWShaO4VUpQ.jpeg"  width="450">

Models with lowest inference time

<img src="https://viso.ai/wp-content/uploads/2021/02/fastest-object-detection-algorithm.jpg" width="650">

Models with hieghest MAP

<img src="https://viso.ai/wp-content/uploads/2021/02/best-performing-real-time-object-detection-algorithms-2021.jpg" width="650">

Comparison of two-stage and one-stage detection models

https://www.researchgate.net/figure/Performance-comparison-of-various-object-detection-models_fig5_349960212

Memory usage

<img src="https://miro.medium.com/max/875/1*yFgDeWPB68YncH4KrQL2eQ.png" width="650">

GPU time

<img src="https://miro.medium.com/max/875/1*ggo4DyEbTxsGvJENC90u1A.png" width="650">

# Detection Models specifications

## Yolov7
by https://github.com/WongKinYiu
| Model | Test Size | AP<sup>test</sup> | AP<sub>50</sub><sup>test</sup> | AP<sub>75</sub><sup>test</sup> | batch 1 fps | batch 32 average time |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| [**YOLOv7**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7.pt) | 640 | **51.4%** | **69.7%** | **55.9%** | 161 *fps* | 2.8 *ms* |
| [**YOLOv7-X**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7x.pt) | 640 | **53.1%** | **71.2%** | **57.8%** | 114 *fps* | 4.3 *ms* |
|  |  |  |  |  |  |  |
| [**YOLOv7-W6**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-w6.pt) | 1280 | **54.9%** | **72.6%** | **60.1%** | 84 *fps* | 7.6 *ms* |
| [**YOLOv7-E6**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-e6.pt) | 1280 | **56.0%** | **73.5%** | **61.2%** | 56 *fps* | 12.3 *ms* |
| [**YOLOv7-D6**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-d6.pt) | 1280 | **56.6%** | **74.0%** | **61.8%** | 44 *fps* | 15.0 *ms* |
| [**YOLOv7-E6E**](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-e6e.pt) | 1280 | **56.8%** | **74.4%** | **62.1%** | 36 *fps* | 18.7 *ms* |