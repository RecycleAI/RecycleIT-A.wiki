_**Recycling is vital for a sustainable and clean environment. We use just 481.6 billion plastic bottles every year and only about 9% of them are recycled.**_
_**In this project, we’ll look at how computer vision can be used to identify different types of plastics, glass, and metal from Household waste.**_
_**Initially we should look at dataset and label them.**_

1. The dataset spans three main classes: glass, plastic, and metal
2. Subclasses should be specified according to the type and color of each main class
##
*Note*: plastics have 7 types: PET, HDPE, PVC, LDPE, PP, PS, and Others.

![image](https://user-images.githubusercontent.com/110971938/184704316-107bd820-0b07-41b4-90c4-0fdad4cdd1e9.png)

***
_**How to label data ?**_

1. We need to have deformed and broken objects in our dataset in addition to dirty ones.
2. Images should be taken from different angles in case they have been deformed or broken.
3. The pictures should be taken by placing the object on a dark background.
4. We should regulate brightness and contrast.    
5. To enhance the dataset, using Augmentation method is a must. 
6. It should be considered that all the data have the same size and resolution.
7. To avoid confusing object with background, we can use one or some of following methods: 
- 7.1. Create a tight bounding box for every object 
- 7.2. Omit background
- 7.3. Mask object
- 7.4. Edge Detection
***
_**Automatic labeling vs Data annotation tool (https://labelstud.io/)**_

Label Studio is one of the most flexible data annotation tools. Let's see how we can label our own dataset:
1. Install label studio (https://labelstud.io/guide/install.html)

As you can see in this site there is a variety of methods according to your software and preferences.


Note:[Server requirements](https://labelstud.io/guide/install.html#Server-requirements): Use a minimum of 8GB RAM, but 16GB RAM is recommended.


2. Start Label Studio with label-studio command. 
3. Sign up with an email address and password that you create.
4. Click Create to create a project and start labeling data.

![create project](https://user-images.githubusercontent.com/110971938/185685055-1ef95159-ac89-49f0-9568-b727d7c278aa.png)

5. Click Data Import and upload the data files that you want to use. 

![2 import](https://user-images.githubusercontent.com/110971938/185684917-b19af026-2f04-4c7f-a0cf-88b17de17383.png)

6. Click Labeling Setup and choose a template and customize the label names for your use case.


![label](https://user-images.githubusercontent.com/110971938/185680341-248c9cb8-0edf-4134-9fe9-cc31c6e31cdb.png)


8. Click Save to save your project.

![save](https://user-images.githubusercontent.com/110971938/185680447-1364dd22-3c22-40cb-83dd-452cde854feb.png)

According to the above picture, some of the icons are not available. It means that we should consider our project and requirements and then choose appropriate labeling method.  
##
Here we annotate a bottle with this labeling system:

![pet2n](https://user-images.githubusercontent.com/110971938/185668817-f23c6425-39e6-47ec-86a6-f971f1dd4f6d.png)
![petn](https://user-images.githubusercontent.com/110971938/185668839-42e8b003-47ff-49f8-9f61-fd166f25ac0b.png)


To know how to use this labeling system, take a look at this guide:
https://www.youtube.com/watch?v=UUP_omOSKuc


Apart from this method we should prioritized automatic labeling, because as it is blindingly clear for large dataset the above method squanders time as well as energy.   

