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
