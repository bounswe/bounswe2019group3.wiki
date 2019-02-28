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
Users can register with their e-mail, pick an unique username and password or can continue as guest. No social plugin is required.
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
###### 1.1.6.1 Username
Users should be able to use their username that picked while registering or be able to change existing username.
###### 1.1.6.2 Progress in the languages
Users' progress in the languages should be able to seen by themselves or other users. 
###### 1.1.6.3 Rating
Experts' rating in terms of average response time, appreciation by users should be able to seen other users.
###### 1.1.6.4 Avatar 
Users should be able to change their own avatars.
###### 1.1.6.5 Bio
Users should be able to add some information about their biography.
##### 1.1.7 Annotation for Writing Exercises
Both learners and experts should be able to annotate on the uploaded writing exercises.
##### 1.1.8 New Materials
###### 1.1.8.1 Adding New Materials
Experienced users should be able to upload new learning materials and exercises.
###### 1.1.8.2 Approving New Material
Added new materials should be evaluated by the experts of the corresponding language. Approved materials will be integrated into the system.
##### 1.1.9 Messaging
###### 1.1.9.1 Sending chat request to experts or other users
Users should be able to  send chat request to other users or experts of the language that user want to learn.
###### 1.1.9.2 Accepting the received chat request
Users should be able to accept the chat request that received from other users. 
##### 1.1.10 Search
###### 1.1.10.1 Advanced searching
Users should be able to do advanced search to filter the content by topic, difficulty, scope and tag.
###### 1.1.10.2 Basic searching
Users should be able to do basic search by using keywords.


#### 1.2 System Requirements
##### 1.2.1 Level Determination
###### 1.2.1.1 Level Determination for New Users
System should provide a test to new users to determine their level of knowledge about language. 
###### 1.2.1.2 Level Determination for Users
System should provide a test to users after completing certain amount exercises or any arbitrary time that is choosen by user to determine their new level of knowledge about language. 
##### 1.2.2 Automated Grading
System should automatically grade exercises(except writing) and should be capable of highlighting the correct answer if the provided one by the user is wrong.
##### 1.2.3 Language Expert Recommendation
System should provide recommendation to learners about experts.
##### 1.2.4 Progress Statistics
System should provide statistics about completed/uncompleted exercises, achievement.
##### 1.2.5 Expert Determination
System should provide a proficiency test to users that want to become an expert on any language.


### 2. Nonfunctional Requirements
#### 2.1 Availability Requirements
The platform and the materials should be accessible at any time, from anywhere.
#### 2.2 Portability Requirements
##### 2.2.1 Web application
The Web application should be usable with the Modern Web Browsers on Mobile, Tablet, and Desktop devices. 
##### 2.2.2 Android
The Android Application should be usable with the latest version of the Android Mobile Operating System.
##### 2.2.3 API 
The API Application should be deployable on a remote and manually configurable remote server. Using Amazon EC2 or DigitalOcean for this purpose is strongly recommended.
#### 2.3 Performance Requirements
System should response to any request in 5 seconds at most.
#### 2.4 Security Requirements
##### 2.4.1 Encryption
System should encrypt the traffic by using HTTPS.
##### 2.4.2 Password
System should force the users to pick at least six characters long password.
#### 2.5 Privacy Requirements
The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.
#### 2.6 Standards
* W3C Web Annotation Data Model should be used for Annotation.
* The implementation of this system should follow the standards introduced by the World Wide Web Consortium (W3C). 
* Any related software standards should be followed.

