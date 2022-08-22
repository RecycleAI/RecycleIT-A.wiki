# 1 Introduction


## 1.1 Purpose
Software Requirements describes all the functional and non-functional requirements. It contains functionality, interfaces, and, performance requirements of the software. Also, it contains quality attributes and design constraints of the software.

## 1.2 Scope
The scope of this document is as follows:

- **1.2.1** Defines all of the software requirements arising from special characteristic of the project.
- **1.2.2** Will not describe any design or implementation details. These details will be described in the design phase of the project.
- **1.2.3** Will not impose additional constraints on the software.

## 1.3 Definitions


## 1.4 Overview


# 2 Overall description

## 2.1 Non functional Requirements
* Reliability
* Maintainability

## 2.2 Functional Requirements
* Garbage position has to be determined through detection proccess
* Plastic objects has to be classified according to the color

### 2.2.1 Performance Requirements
* Frequency of line is 10 HZ, e.g. time of inference should be less than 100 ms

### 2.2.2 Accuracy
* Accuracy of classification excluding PET needs to be more than 95%
* Accuracy of PET classification needs to be more than 98%

### 2.2.3 Detection Requirements
* Detection Model has to be determined
* Dataset should be transformed to a object detection format
* A source model for transfer learning has to be selected
* An anomaly detector should be modeled
* A threshold should be determined according to our purpose

### 2.2.4 Design constraints
* GPU
* Memory

### 2.2.5 Attributes
* The color of Conveyor belt is gray

### 2.2.6 User interface
* There should be an appropriate user interface for communication between operator and system

### 2.2.7 Dataset Requirements
* A database specific to our country should be collected
* Data should be collected through telegram bot, surveys, webscraping, ...
* Dataset should be cleaned and preproccessed before feeding it to model
- * The brightness should be normalized 
* Dataset should be diverse


## 2.2.8 Labling Requirements
* Labling proccess should be automated


# 3 Appendix
