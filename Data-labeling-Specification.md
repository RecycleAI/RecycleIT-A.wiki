_**Recycling is vital for a sustainable and clean environment. We use just 481.6 billion plastic bottles every year and only about 9% of them are recycled.**_
_**In this project, we’ll look at how computer vision can be used to identify different types of plastics, glass, and metal from Household waste.**_
_**Initially we should look at the dataset and label them.**_

1. The dataset spans three main classes: glass, plastic, and metal
2. Subclasses should be specified according to the type and color of each main class
##
*Note*: plastics have 7 types: PET, HDPE, PVC, LDPE, PP, PS, and Others.

![image](https://user-images.githubusercontent.com/110971938/184704316-107bd820-0b07-41b4-90c4-0fdad4cdd1e9.png)

***
_**How to label data ?**_

Before diving into the labeling system, we should take a look at the dataset and its requirements:

1. We need to have deformed and broken objects in our dataset in addition to dirty ones.
2. Images should be taken from different angles in case they have been deformed or broken.
3. We should regulate brightness and contrast.    
4. To enhance the dataset, using the Augmentation method is a must. 
5. It should be considered that all the data have the same size and resolution.
6. The pictures should be taken by placing the object on a dark background.
7. To avoid confusing objects with bright background, we can use one or some of the following methods: 
- 7.1. Create a tight bounding box for every object 
- 7.2. Omit background
- 7.3. Mask object
- 7.4. Edge Detection
8. The initial form of data is an image, but it should be converted to other required formats concerning the detection method.
9. We should collect a balanced and diverse dataset for each category.
***

There are two common methods for labeling:
- Manual
- Automatic
##
# Manual labeling system

Here we utilize Label Studio (https://labelstud.io/) which is one of the most flexible data annotation tools for labeling and exploring multiple types of data. we enjoy performing different types of labeling with many data formats.

Let's see how we can label our dataset:
1. Install label studio (https://labelstud.io/guide/install.html)
2. Start Label Studio with the label-studio command. 
3. Sign up with an email address and password that you create.
4. Click to create a project and start labeling data.

![create project](https://user-images.githubusercontent.com/110971938/185685055-1ef95159-ac89-49f0-9568-b727d7c278aa.png)

5. Click Data Import and upload the data files that you want to use. 

![2 import](https://user-images.githubusercontent.com/110971938/185684917-b19af026-2f04-4c7f-a0cf-88b17de17383.png)

6. Click Labeling Setup and choose a template and customize the label names for your use case.


![label](https://user-images.githubusercontent.com/110971938/185680341-248c9cb8-0edf-4134-9fe9-cc31c6e31cdb.png)

There are different options for annotation recommended on this site including Semantic Segmentation with Polygon, masking, bounding boxes, and so on. 

8. Click Save to save your project.

![save](https://user-images.githubusercontent.com/110971938/185680447-1364dd22-3c22-40cb-83dd-452cde854feb.png)

According to the above picture, some of the icons are not available. It means that we should consider our project and requirements and then choose the appropriate labeling method. 
##

Here we annotate a bottle with Polygon annotation:

![12](https://user-images.githubusercontent.com/110971938/186266494-3b17c64f-ba25-4715-92f4-5cde969b0adf.png)

To know how to use this labeling system, take a look at this guide:
https://www.youtube.com/watch?v=UUP_omOSKuc

Finally, we take a quick look at some formats in the Label Studio:

>- *COCO* (image segmentation, object detection)  [x_min, y_min, width, height]

Popular machine learning format used by the COCO dataset for object detection and image segmentation tasks with polygons and rectangles.

>- *Pascal VOC XML* (image segmentation, object detection) [x_min, y_min, x_max, y_max]

Popular XML format used for object detection and polygon image segmentation tasks.

>- *YOLO format* (image segmentation, object detection) [x_center, y_center, width, height]

Popular TXT format is created for each image file. Each txt file contains annotations for the corresponding image file, that is object class, object coordinates, height & width.

>- *Brush labels to NumPy* (image segmentation)

Export your brush labels as NumPy 2d arrays. Each label outputs as one image.


***

Apart from this method, we prioritize automatic labeling, because as it is blindingly clear for large datasets the above method is time-consuming and expensive, so it is advisable to establish and develop methods for the automatic sorting of data.

# Automatic labeling

***

The most difficult challenge in the waste management is complex, and not unified guidelines regarding segregation rules.
However, in recent years machine learning (ML) based systems that can support or fully cover sorting processes were implemented, accelerating this procedure as a result.  In this project, one of the state-of-the-art deep learning (DL) models are implemented to assign proper class based on the photo, and the garbage is moved to the appropriate bottom container.

There are different detection models, but our aim is to find an extremely precise model with 98% accuracy for Pet and 95% for other groups and in this regard, without a doubt, Yolov5 families stand out from other detection models.

![yolo1](https://user-images.githubusercontent.com/110971938/188289630-09d95028-79e6-4a9e-9996-d37baa493d53.png)

Here is a plot to make a clear comparison between Yolov5 and EfficientDet in terms of speed and accuracy

![yolo3](https://user-images.githubusercontent.com/110971938/188289625-bffd4ffd-9d8e-4f1d-bb2f-21c912975a3d.png)


### How Automatic Labeling works?
Anyone who has worked with object detection knows that the labeling/annotation process is the hardest part. It is not difficult because it's complex like training a model, but because the process is very tedious and time-consuming.
Considering this annoying bottleneck, We’ve created a simple (yet effective) [auto annotation tool with hub ](...) as well as detect.py yolov5 [auto annotation tool with detect.py ](...)to make this process easier. Although it doesn’t completely replace the manual annotation process, it help us to save a lot of time.

The auto annotation tool is based on the idea of a [semi-supervised architecture](https://machinelearningmastery.com/what-is-semi-supervised-learning/), where a model trained with a small amount of labeled data is used to produce the new labels for the rest of the dataset. As simple as that, the library uses an initial and simplified object detection model to generate the Txt files with the image annotations (considering the Yolo format(class_id, x_centre,  y_centre,  width,  height)). This process can be illustrated by the following image:

![autolabel](https://user-images.githubusercontent.com/110971938/201921505-4d23d41f-d520-4921-812a-9be54a038ffb.png)


The process of checking the label and box for each image is done on [roboflow](https://roboflow.com/) site. 

**Train on initial dataset**

The first dataset contains 4817 images from the Drinking Waste Classification of the Kaggle site with four classes (Alu Can, Glass, HDPE, and PET). In the training process, yolov5 [augmentations](https://github.com/RecycleAI/RecycleIT-A/wiki/Dataset-Preparation/_edit) are applied to data to increase data and improve detection. After 52 epochs on 3854 training images and 1% background images(80% of data), we achieve the following results on 963 validation data:

![22](https://user-images.githubusercontent.com/110971938/198742765-475003b5-380e-479a-ae35-cf09dedd7e0b.png)

![results-yolov5](https://user-images.githubusercontent.com/110971938/197622831-bbd93624-dcac-48f9-8939-56b4d0d49375.png)

The above result obtains from pre-train weights of yolov5 models on the coco dataset with 28 classes. 


***


Another experiment has also been conducted on this dataset under the same condition except for weights of
[deep plastic](https://github.com/gautamtata/DeepPlastic) with one class used for transfer learning.

![Screenshot_2022-10-24_00-49-49](https://user-images.githubusercontent.com/110971938/197418869-3e70f0ef-f0d6-4333-9abe-58bb28c7cc89.png)


![results-trash](https://user-images.githubusercontent.com/110971938/197622871-8c338324-1501-417f-ac7b-0f3918801f17.png)

Following that, the weights from the above training are used to detect unseen data collected from the telegram bot.
All the images went through different augmentations, but we do not change color because it is an important item to help identify images.

Some of the results are as follow: 

![Screenshot_2022-11-17_19-25-15](https://user-images.githubusercontent.com/110971938/202494657-53b9b326-fdaf-48af-84a6-6e32a8b7e0f1.png)

**Models Comparison**
- Number of detected images

![Screenshot_2022-11-17_19-32-39](https://user-images.githubusercontent.com/110971938/202496470-6fa92ca4-e738-458f-8a8a-164fb7f896e4.png)

This shows considerable growth in the two last models. 

- Additionally, the below table illustrates the comparison between models in terms of the percentage of IOU measures and correct detection for 7 images selected randomly
  
![Screenshot_2022-11-17_20-09-57](https://user-images.githubusercontent.com/110971938/202504992-e094fbd6-fafe-4414-b1f5-30194d683798.png)




