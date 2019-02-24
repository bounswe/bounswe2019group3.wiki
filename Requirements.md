# Requirements
IEEE Software Requirements Specification Template is used. Reference: [https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc](https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc)
## Table of Contents 
[Revision History](https://github.com/bounswe/bounswe2019group3/wiki/Requirements/_history)

[**1. Introduction**](#1-Introduction)

[1.1 Purpose](#11-Purpose)

[1.2 Document Conventions](#12-Document-Conventions)

[1.3 Intended Audience and Reading Suggestions](#13-Intended-Audience-and-Reading-Suggestions)

[1.4 Product Scope](#14-Product-Scope)

[1.5 References](#15-References)



[**2. Overall Description**](#2-Overall-Description)

[2.1 Product Perspective](#21-Product-Perspective)

[2.2 Product Functions](#22-Product-Functions)

[2.3 User Classes and Characteristics](#23-User-Classes-and-Characteristics)

[2.4 Operating Environment](#24-Operating-Environment)

[2.5 Design and Implementation Constraints](#25-Design-and-Implementation-Constraints)

[2.6 User Documentation](#26-User-Documentation)

[2.7 Assumptions and Dependencies](#27-Assumptions-and-Dependencies)


[**3. External Interface Requirements**](#3-External-Interface-Requirements)

[3.1 User Interfaces](#31-User-Interfaces)

[3.2 Hardware Interfaces](#32-Hardware-Interfaces)

[3.3 Software Interfaces](#33-Software-Interfaces)

[3.4 Communications Interfaces](#34-Communications-Interfaces)


[**4. System Features**](#4-System-Features)

[4.1 Multi-language learning](#41-Multi-language-learning)

[4.2 Registration](#42-Registration)

[4.3 Level determination](#43-Level-determination)

[4.4 Access to listening, reading, grammar, vocabulary, and writing materials](#44-access-to-listening-reading-grammar-vocabulary-and-writing-materials)

[4.5 Customized access to the materials according to the level](#45-customized-access-to-the-materials-according-to-the-level)

[4.6 Access to lower-level content](#46-access-to-lower-level-content)

[4.7 Automated grading and showing correct answers](#47-automated-grading-and-showing-correct-answers)

[4.8 Consult language experts for writing exercises](#48-consult-language-experts-for-writing-exercises)

[4.9 Language expert recommendation system](#49-language-expert-recommendation-system)

[4.10 User profiles consisting of rates and comments given by learners and experts](#410-user-profiles-consisting-of-rates-and-comments-given-by-learners-and-experts)

[4.11 Annotation for writing exercises](#411-annotation-for-writing-exercises)

[4.12 Messaging between users](#412-messaging-between-users)

[4.13 Status of learning progress](#413-status-of-learning-progress)

[4.14 Adding new learning materials suggested by the users](#414-adding-new-learning-materials-suggested-by-the-users)

[4.15 Expert approval for newly added materials](#415-expert-approval-for-newly-added-materials)

[4.16 Basic search through keywords](#416-basic-search-through-keywords)

[4.17 Advanced search facility to search content with respect to the type, topic, difficulty, and scope](#417-advanced-search-facility-to-search-content-with-respect-to-the-type-topic-difficulty-and-scope)

[4.18 Expert determination](#418-expert-determination)


[**5. Other Nonfunctional Requirements**](#5-Other-Nonfunctional-Requirements)

[5.1 Performance Requirements](#51-Performance-Requirements)

[5.2 Safety Requirements](#52-Safety-Requirements)

[5.3 Security Requirements](#53-Security-Requirements)

[5.4 Software Quality Attributes](#54-Software-Quality-Attributes)


[Glossary](#Glossary)

## Contents

### 1. Introduction
#### 1.1 Purpose 
The purpose of this document is to present a detailed description of the software called "Language Learning Platform". It will explain the purpose and features of the software, the interfaces of the software, what the software will do and the constraints under which it must operate.

#### 1.2 Document Conventions
* "Language Learning Platform" is used to define the whole project. If the project is given a different name in the future, "Language Learning Platform" and the given name will be used interchangeably in this document.

#### 1.3 Intended Audience and Reading Suggestions
The intended audience of this document is the customer and the engineering team of the project. See the product specification given by the customer: [[1.5.1]](#151-Description-of-the-project-by-the-customer)

#### 1.4 Product Scope
The main objective of this project is providing an environment for language learners and experts to collaborate in a single platform. The platform serves learning materials and exercises for many languages including Turkish, English, Chinese and so on. The users that want to experience the progress of learning a new language may register to this platform and access materials at any time, from anywhere.

#### 1.5 References
##### 1.5.1 Description of the project by the customer
[https://github.com/bounswe/bounswe2019group3/blob/master/CMPE352_Spring20182019_LanguageLearningPlatform.pdf](https://github.com/bounswe/bounswe2019group3/blob/master/CMPE352_Spring20182019_LanguageLearningPlatform.pdf)
##### 1.5.2 GitHub Repository of the Project
[https://github.com/bounswe/bounswe2019group3](https://github.com/bounswe/bounswe2019group3)
##### 1.5.3 The World Wide Web Consortium – Standards
The World Wide Web Consortium – Standards, Accessed: February 2019.

### 2. Overall Description
#### 2.1 Product Perspective 
The product of this project is a new and self-contained product. The product consist of the following three software components:
* an Application Programming Interface (API), which provides necessary data to the applications
* a Web Application, which gets the data to function from the API
* a native Android Mobile Application, which gets the data to function from the API

#### 2.2 Product Functions
* Multi-language learning (i.e. multiple languages can be actively learned at the same time)
* Registration
* Level determination (e.g A1 or B2)
* Materials consisting of exercises and examples about listening, reading, grammar, vocabulary, and writing
* Customized access to the materials according to the level
* Ability to access to lower-level content
* Automated grading and showing correct answers if the provided one is wrong
* Ability to consult language experts for writing exercises
* Language expert recommendation system
* User profiles consisting of rates and comments given by learners and experts
* Annotation for writing exercises
* Messaging between users with message request system
* Status of learning progress including statistics about the ratio of completed exercises, average grade, and achievements
* Adding new learning materials suggested by the users
* Expert approval for newly added materials (i.e. the system waits until expert approval to integrate the new material into the system)
* Basic search through keywords
* Advanced search facility to search content with respect to the type, topic, difficulty, and scope
* Expert determination and assignment


#### 2.3 User Classes and Characteristics
##### 2.3.1 Learner / Student / User
A user whose purpose is to learn from the platform 
* A learner can be an expert for another language.
* A learner can contact an expert via writing exercises.
* A learner can rate/comment an expert during/after communication.
* A learner can message a user after sending a message request.

##### 2.3.2 Expert / Language Expert
A user whose purpose is to provide expert skill or knowledge in one or more languages
* An expert can be a learner for another language.
* An expert can communicate a learner via writing exercises if the learner chooses them.
* An expert can rate/comment a learner during/after communication.
* An expert can message a user after sending a message request.

##### 2.3.3 Admin
A user whose purpose is to keep the platform intact

#### 2.4 Operating Environment
##### 2.4.1 Operating Environment for API
The application should be deployable on a remote and manually configurable remote server. Using Amazon EC2 or DigitalOcean for this purpose is strongly recommended.

##### 2.4.2 Operating Environment for Web Application
The application should be usable with the Modern Web Browsers on Mobile, Tablet, and Desktop devices. 

##### 2.4.3 Operating Environment for Android Mobile Application
The application should be usable with the latest version of the Android Mobile Operating System.

#### 2.5 Design and Implementation Constraints
* The implementation of this system should follow the standards introduced by the World Wide Web Consortium (W3C) [[1.5.3]](#153-the-world-wide-web-consortium--standards). In addition to the rules defined by the standards body of W3C, any related software standards should be followed.

#### 2.6 User Documentation
#### 2.7 Assumptions and Dependencies 
* Open source software with appropriate use permissions may be used, as long as it is properly attributed and documented.

### 3. External Interface Requirements
#### 3.1 User Interfaces 
#### 3.2 Hardware Interfaces 
#### 3.3 Software Interfaces
#### 3.4 Communications Interfaces 

### 4. System Features
#### 4.1 Multi-language learning
#### 4.2 Registration
#### 4.3 Level determination 
#### 4.4 Access to listening, reading, grammar, vocabulary, and writing materials
#### 4.5 Customized access to the materials according to the level
#### 4.6 Access to lower-level content
#### 4.7 Automated grading and showing correct answers
#### 4.8 Consult language experts for writing exercises
#### 4.9 Language expert recommendation system
#### 4.10 User profiles consisting of rates and comments given by learners and experts
#### 4.11 Annotation for writing exercises
#### 4.12 Messaging between users
#### 4.13 Status of learning progress
#### 4.14 Adding new learning materials suggested by the users
#### 4.15 Expert approval for newly added materials 
#### 4.16 Basic search through keywords
#### 4.17 Advanced search facility to search content with respect to the type, topic, difficulty, and scope
#### 4.18 Expert determination

### 5. Other Nonfunctional Requirements
#### 5.1 Performance Requirements
#### 5.2 Safety Requirements 
#### 5.3 Security Requirements
* The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.
#### 5.4 Software Quality Attributes 

### Glossary