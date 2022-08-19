_**Recycling is vital for a sustainable and clean environment. We use just 481.6 billion plastic bottles every year and only about 9% of them are recycled.**_
_**In this project, we’ll look at how computer vision can be used to identify different types of plastics, glass, and metal from Household waste.**_
_**Initially we should look at dataset and label them.**_

1. The dataset spans three main classes: glass, plastic, and metal
2. Subclasses should be specified according to the type and color of each main class
##
*Note*: plastics have 7 types: PET, HDPE, PVC, LDPE, PP, PS, and Others.

![image](https://user-images.githubusercontent.com/110971938/184704316-107bd820-0b07-41b4-90c4-0fdad4cdd1e9.png)

**How to label data ?**

1. We need to have deformed and broken objects in our dataset in addition to dirty ones
2. Images should be taken from different angles 
3. The pictures should be taken by placing the object on a dark background
3. We should remove additional brightness    
4. To enhance the dataset, using Augmentation is a must 
5. It should be considered that all the data have the same size
6. To avoid confusing object with background, we create a tight bounding box for every object 

_**Automatic labeling vs Data annotation tool (https://labelstud.io/)**_

Label Studio is one of the most flexible data annotation tools. Here we annotate a bottle with this labeling system:

![pet2n](https://user-images.githubusercontent.com/110971938/185565431-9f240819-8233-44ab-99ec-59b99ac5dcf1.png)
![petn](https://user-images.githubusercontent.com/110971938/185566894-e42eb9ae-0150-4dc1-bec0-3bfe5903abfe.png)



To know how to use this labeling system, take a look at this guide:
https://www.youtube.com/watch?v=UUP_omOSKuc

The problem this method may have is squandering time as well as energy. Thus, using automatic labeling is preferable.   

