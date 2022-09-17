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

- *JSON*

List of items in raw JSON format stored in one JSON file. Use to export both the data and the annotations for a dataset. It's Label Studio Common Format

- *JSON-MIN*

List of items where only "from_name", "to_name" values from the raw JSON format are exported. Use to export only the annotations for a dataset.

- *CSV*

Results are stored as comma-separated values with the column names specified by the values of the "from_name" and "to_name" fields.

- *TSV*

Results are stored in tab-separated tabular file with column names specified by "from_name" "to_name" values

- *COCO* (image segmentation, object detection)

Popular machine learning format used by the COCO dataset for object detection and image segmentation tasks with polygons and rectangles.

- *Pascal VOC XML* (image segmentation, object detection)

Popular XML format used for object detection and polygon image segmentation tasks.

- *YOLO format* (image segmentation, object detection)

Popular TXT format is created for each image file. Each txt file contains annotations for the corresponding image file, that is object class, object coordinates, height & width.

- *Brush labels to NumPy* (image segmentation)

Export your brush labels as NumPy 2d arrays. Each label outputs as one image.

- *Brush labels to PNG* (image segmentation)

Export your brush labels as PNG images. Each label outputs as one image.


***

Apart from this method, we prioritize automatic labeling, because as it is blindingly clear for large datasets the above method is time-consuming and expensive, so it is advisable to establish and develop methods for the automatic sorting of data.

# Automatic labeling

***

The most difficult challenge in the waste management is complex, and not unified guidelines regarding segregation rules.
However, in recent years machine learning (ML) based systems that can support or fully cover sorting processes were implemented, accelerating this procedure as a result. In this project, one of the state-of-the-art deep learning (DL) model is implemented to assign proper class based on the photo and the garbage is moved to the appropriate bottom container.

There are different detection models, but our aim is to find an extremely precise model with 98% accuracy for Pet and 95% for other groups and in this regard, without a doubt, Yolov5 families stand out from detection models.

![yolo1](https://user-images.githubusercontent.com/110971938/188289630-09d95028-79e6-4a9e-9996-d37baa493d53.png)

Here is a plot to make a clear comparison between Yolov5 and EfficientDet in terms of speed and accuracy

![yolo3](https://user-images.githubusercontent.com/110971938/188289625-bffd4ffd-9d8e-4f1d-bb2f-21c912975a3d.png)


***
## Dataset
1. Images per class. ≥1.5k images per class

2. Instances per class. ≥10k instances (labeled objects) per class total

3. Image variety. Must be representative of deployed environment. For real-world use cases we recommend images from different times of day, different seasons, different weather, different lighting, different angles, different sources (scraped online, collected locally, different cameras) etc.

4. Label consistency. All instances of all classes in all images must be labelled. Partial labeling will not work.

5. Label accuracy. Labels must closely enclose each object. No space should exist between an object and it's bounding box. No objects should be missing a label.

6. Background images. Background images are images with no objects that are added to a dataset to reduce False Positives (FP). We recommend about 0-10% background images to help reduce FPs (COCO has 1000 background images for reference, 1% of the total).

How Automatic Labeling works?



The automatic labeling system would work properly if seeing too much different data. To do that, first, we collect over 4700 images from the Drinking Waste Classification of the Kaggle site with four classes (Alu Can, Glass, HDPE, and PET). In the second step, some augmentation applies to data to improve detection. After 100 epochs on 3500 training images which take about 240 minutes, we achieve the following results on 718 validation data: :

![tabel1](https://user-images.githubusercontent.com/110971938/189517126-ea8b99f5-46bf-4ad5-8e78-922f216fc067.png)

The above result obtains from pre-train weights of yolov5 models on the coco dataset with 28. Additionally, in the same condition, we use the weights of deep plastic (https://github.com/gautamtata/DeepPlastic )with one class and mAP=0.856 are used for transfer learning as well. As you can see in just 63 minutes we achieve a similar result.

![tabel2](https://user-images.githubusercontent.com/110971938/189517175-a4f2b0fe-5b3b-43c3-ac10-642da4086b8d.png)


Although the above results are eye-catching enough, the model still needs to be improved to distinguish better all types of our data in various positions. Therefore, the following work specifically focuses on higher accuracy on a larger dataset.
