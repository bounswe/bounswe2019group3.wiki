## Glossary
* **Learner / Student:** a user whose purpose is to learn from the platform 
   * A learner can be an expert for another language.
   * A learner can contact an expert via writing exercises.
   * A learner can rate/comment an expert during/after communication.
   * A learner can message a user after sending a message request.
* **Expert / Language Expert:** A user whose purpose is to provide expert skill or knowledge in one or more languages
   * An expert can be a learner for another language.
   * An expert can communicate a learner via writing exercises if the learner chooses them.
   * An expert can rate/comment a learner during/after communication.
   * An expert can message a user after sending a message request.
* **Admin:** a user whose purpose is to keep the platform intact
* **The platform:** the product with its whole functionality
* **Web Application:** a software which provides an user interface to browse the content on a Web Browser
* **Android Application:** a software which provides an user interface to browse the content on Android Mobile Operating System without using a Web Browser
* **API**: an Application Programming Interface
* **API Application:** a software which provides necessary data to the user interface applications


## Requirements
### 1. Functional Requirements
#### 1.1 User Requirements
##### 1.1.1 Registration and Login
###### 1.1.1.1 Registration
Guests can register with their e-mail, pick an unique username and password. No social plugin is required.
###### 1.1.1.2 Login
Registered users login by entering their username/e-mail and password. Logged in users can use the platform's features. If username,e-mail or password is not entered correctly an error message will show up. 
##### 1.1.2 Multi-Language Selection
A registered user should be able to choose one or more languages for learning purposes or for experting.
##### 1.1.3 Access to Materials and Exercises
###### 1.1.3.1 Listening 
A learner should be able to listen materials according to his/her level and access the exercises related to the listening materials.
###### 1.1.3.2 Reading
A learner should be able to access the reading materials according to his/her level and do the corresponding exercises.
###### 1.1.3.3 Grammar
A learner should be able to access the grammar topics according to his/her level and do the corresponding exercises.
###### 1.1.3.4 Vocabulary
A learner should be able to access the vocabulary materials according to his/her level and do the corresponding exercises.
###### 1.1.3.5 Writing
A learner should be able to access how to write all types of texts.  
##### 1.1.4 Customized Access to Materials and Exercises
A learner should reach the materials and exercises of a language that are for their current level and also should be able to reach materials and exercises of the lower levels.
##### 1.1.5 Consultance for Writing Exercises
The system should recommend experts to the learner based on the level of the learner. A learner should be able to choose to which expert he/she wants to consult and upload his/her writing exercises to get feedback.
##### 1.1.6 User Profiles 
##### 1.1.7 Annotation for Writing Exercises
Both learners and experts should be able to annotate on the uploaded writing exercises.
##### 1.1.8 New Materials
###### 1.1.8.1 Adding New Materials
Experienced users should be able to upload new learning materials and exercises.
###### 1.1.8.2 Approving New Material
Added new materials should be evaluated by the experts of the corresponding language. Approved materials will be integrated into the system.
##### 1.1.9 Messaging
##### 1.1.10 Search


#### 1.2 System Requirements
##### 1.2.1 Level Determination
###### 1.2.1.1 Level Determination for New Users
###### 1.2.1.2 Level Determination for Users
##### 1.2.2 Automated Grading
##### 1.2.3 Language Expert Recommendation
##### 1.2.4 Progress Statistics
##### 1.2.5 Expert Determination


### 2. Nonfunctional Requirements
#### 2.1 Availability Requirements
* **2.1.1** The platform and the materials should be accessible at any time, from anywhere.

#### 2.2 Portability Requirements
* **2.2.1** The Web application should be usable with the Modern Web Browsers on Mobile, Tablet, and Desktop devices. 
* **2.2.2** The Android Application should be usable with the latest version of the Android Mobile Operating System.
* **2.2.3** The API Application should be deployable on a remote and manually configurable remote server. Using Amazon EC2 or DigitalOcean for this purpose is strongly recommended.
#### 2.3 Performance Requirements
#### 2.4 Security Requirements
#### 2.5 Privacy Requirements
* The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.
#### 2.6 Standards
* W3C Web Annotation Data Model should be used for Annotation.
* The implementation of this system should follow the standards introduced by the World Wide Web Consortium (W3C). 
* Any related software standards should be followed.

