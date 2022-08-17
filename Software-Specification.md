# 1. Introduction
This document defines the specification of the **RecycleIT** software. This software is a part of a larger project to increase the efficiency and accuracy of the recycling process. In the future, we need to replace human workers with robots. This software is the first step for the development of recycling robots.

# 2. Purpose
The project has the following goals:<br/>
2.1. We want to reduce the costs of the recycling process.<br/>
2.2. We need to increase the accuracy of the recycling process by having a reliable automated process.<br/>
2.3. We need a fast classification process due to the high load of recycled material daily.<br/>

# 3. Features
The following features are essential in the software:<br/>
3.1. The software should be able to separate various materials such as glass, Aluminum cans, and plastic.<br/>
3.1.1. We need to classify different colors of glass and plastic.<br/>
3.1.2. We need to distinguish different types of plastic.<br/>
3.1.3. We need to define a threshold for category of "others".<br/>
3.2. The operational accuracy of the classification process should not be lower than 98% for PET classification and 95% for others .<br/>
3.3. We need to classify objects at least with the rate of 10 Hz.<br/>
3.4. We need to separate other unexpected objects.<br/>

# 4. Limitations and restrictions
The project has the following limitations:<br/>
4.1. We only have 12 weeks to have the first prototype.<br/>
4.2. Initially we have up to 100 pictures for each class. <br/>
4.3. We have a moderate resolution CCD. <br/>
4.4. There is no need to classify bottle caps. <br/>
4.5. According to software, an Nvidia Jeston Nano 2GB RAM is just available for this project. <br/>