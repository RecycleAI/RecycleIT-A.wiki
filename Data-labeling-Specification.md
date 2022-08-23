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
_**Manual labeling system**_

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


_**Automatic labeling**_

Apart from this method, we prioritize automatic labeling, because as it is blindingly clear for large datasets the above method squanders time as well as energy.

