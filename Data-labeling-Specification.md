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

1. We need to have deformed and broken objects in our dataset in addition to dirty ones
2. Images should be taken from different angles 
3. The pictures should be taken by placing the object on a dark background
3. We should remove additional brightness    
4. To enhance the dataset, using Augmentation is a must 
5. It should be considered that all the data have the same size
6. To avoid confusing object with background, we create a tight bounding box for every object 
***
_**Automatic labeling vs Data annotation tool (https://labelstud.io/)**_

Label Studio is one of the most flexible data annotation tools. Let's see how we can label our own dataset:
1. Install label studio (https://labelstud.io/guide/install.html)
As you can see in this site there is a variety of methods according to your software and preferences.


Note:[Server requirements](https://labelstud.io/guide/install.html#Server-requirements): Use a minimum of 8GB RAM, but 16GB RAM is recommended.


2. Start Label Studio with label-studio command. 
3. Sign up with an email address and password that you create.
4. Click Create to create a project and start labeling data.

![create project](https://user-images.githubusercontent.com/110971938/185667929-51a687f8-3d99-4630-a397-bdb327b304d0.png)

5. Click Data Import and upload the data files that you want to use. If you want to use data from a local directory, cloud storage 

![2 import](https://user-images.githubusercontent.com/110971938/185668729-93164194-c7c6-4fa0-b4e9-06b0172faa1c.png)


7. Click Labeling Setup and choose a template and customize the label names for your use case.

![temple](https://user-images.githubusercontent.com/110971938/185669606-3c38862b-97ae-43d6-b4ac-dbb70d198f4f.png)


8. Click Save to save your project.
##
Here we annotate a bottle with this labeling system:

![pet2n](https://user-images.githubusercontent.com/110971938/185668817-f23c6425-39e6-47ec-86a6-f971f1dd4f6d.png)
![petn](https://user-images.githubusercontent.com/110971938/185668839-42e8b003-47ff-49f8-9f61-fd166f25ac0b.png)


To know how to use this labeling system, take a look at this guide:
https://www.youtube.com/watch?v=UUP_omOSKuc

The problem this method may have is squandering time as well as energy. Thus, using automatic labeling is preferable.   

