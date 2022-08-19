# 1 Introduction
This document defines the specification of the **RecycleIT** software. This software is a part of a larger project to increase the efficiency and accuracy of the recycling process. In the future, we need to replace human workers with robots. This software is the first step for the development of recycling robots.

# 2 Purpose
The project has the following goals:<br/>
- 2.1 We want to reduce the costs of the recycling process.
- 2.2 We need to increase the accuracy of the recycling process by having a reliable automated process.
- 2.3 We need a fast classification process due to the high load of recycled material daily.
  - 2.3.1 We are looking for a real-time classifier.

# 3 Features
The following features are essential in the software:<br/>
### Classification
- 3.1 The software should be able to separate various materials such as glass, Aluminum cans, and plastic.
  - 3.1.1 We need to classify different colors of glass and plastic.
  - 3.1.2 We need to distinguish different types of plastic.
  - 3.1.3 We need to separate other unexpected objects.
  - 3.1.4 We need to define a threshold for the category of "others".
### Dataset labeling
- 3.2 Due to the fact that our project is supervised learning, it is necessary to label all the data and check its correctness with statistical metrics.
- 3.3 Time limitation and too much data lead to finding an effective automatic method to label data that should be not only fast but also accurate.
### Accuracy
- 3.4 According to the business owner's request, the operational accuracy of the classification process should not be lower than 98% for PET classification and 95% for others.
### Performance
- 3.5 We need to classify objects at least with the rate of 10 Hz.
### Computer vision
- 3.6 Resolution and size of images should be checked by a precise tool and make any changes if they contradict with the rest of the dataset.
- 3.7 Histogram of the image can provide us with better distinguishing and categorizing data. Therefore, it should be checked in advance.
- 3.8 To improve performance and accuracy, an image Enhancer needs to operate on the histogram of the image to control contrast and brightness.

# 4. Limitations and restrictions
The project has the following limitations:<br/>
4.1 We only have 12 weeks to have the first prototype.<br/>
4.2 Initially we have up to 100 pictures for each class. <br/>
4.3 We have a moderate resolution CCD. <br/>
4.4 There is no need to classify bottle caps. <br/>
4.5 According to software, an Nvidia Jeston Nano 2GB RAM is just available for this project. <br/>