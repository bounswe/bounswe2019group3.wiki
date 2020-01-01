# Run the complete project with Docker Compose
## 1. System Manual
### 1.1 Requirements
- Docker
- Docker Compose

### 1.2 Setup
1. Clone the project from Github Repository.
2. Change directory to the project folder (bounswe2019group3/project)

### 1.3 Run the project
1. Run the project using the following command:
```
docker-compose up
```
2. Database Setup - Initialize the database from the dump using one of the following commands:
- SQL: ```docker exec -it bulingo_database bash -c "psql -U postgres bulingo < /home/db_dump.sql"```

- TAR: ```docker exec -it bulingo_database bash -c "pg_restore -d bulingo /home/db_dump.tar -c -U postgres"```

3. Access the applications using the following URLs:
- frontend: http://localhost/
- backend: http://localhost/api
- android: http://localhost/android/app.apk

# Frontend
User Manual
Web Application
## 1. System Manual
To use our web application, go to http://18.184.207.248/
## 2. User Manual
### 2.1 Login
The first page you encounter is the login page, If you are a registered user sign in with your username and password that you specify during the sign up process.  
If you are a guest user you can go to Sign Up page by clicking the blue Sign Up label next to the LOGIN button or see a list of the exercises as a guest by clicking the Exercise button on the navigation bar.

### 2.2 Exercises List For Guest User
In the exercises page for a guest user first you can select the language and the see a list of all exercises for that language, to access these exercises you must create an account.  
### 2.3 Sign Up 
You can sign from the sign up page. It is accessible from the login page, when you click on the "sign up" text it redirects you to the sign up page. To sign up you have to provide a unique username, an email and password.
### 2.4 Profile
After you register and log in, you can see your profile page. From the profile page most of the functionalities of the application are available. From the profile page you can see your language progress in the radar chart (right side of the page), the comments done to you (middle section) and your profile picture and biography (right side of the page).  From the navigation bar you can access to exercises(only the exercises in your level is accessible here), send exercise page to create and submit your own exercises, exam page to take level determination exam, my writing page to see and annotate the writings you sent to other people and the writings other people sent to you, messages page to see you personal messages, search page that you can search exercises related to a keyword or users, and the settings page where you can customize your biography.

### 2.4 Settings
In the settings page you can change your biography, profile picture and specify your preferences about accepting the writings from other users or not. By clicking the CHANGE button, you can submit your changes.

### 2.5 Level Determination Exam
Firstly you must choose the language of the level determination test with a similar process to choose exercise language selection stated above(2.2). After the selection there are multiple choice questions, and after choosing the correct answer for all the questions you should click to the submit button for evaluation. Your score will appear on the top of the page.

### 2.6 Exercises
After completing the level determination exam, you can see the exercises in your own level and work on your skills. To do so click on the exercises in the navigation bar and select the language you want to proceed. In the list of the available exercises you can click on the exercise title to go to exercise. Completing the exercise is like the level determination exam but now you can see the correct answers after completing and submitting.  
 
### 2.7 Send Exercises
You can send exercises from send exercises page, here you should specify title, tags, language, level and exercise type of the exercise you are going to add. After that you should fill the body parts and the choices, pick the true answer from the choices and submit after compeleting all the questions and answers.
 
### 2.8 Display Writings
In my writings page you can see the writings you sent, and the writings assigned to you. 

### 2.9 Display and Annotate a Writing
To go to a writing, click on the title from the list in the page My Writings, its accessible from the navigation bar. After going in the writing page you can read and annotate the writing, 

#### 2.9.2 Image Annotation
To annotate a text you can write your annotation to the text box and select the text you want to annotate. You can delete the yellow annotations by clicking on them once. After editing, send you annotations by pressing submit. 

#### 2.9.1 Text Annotation
To annotate an image, click and drag until the box covers the area you want to annotate. Release the mouse and write you annotation to the textbox. When you are ready, submit by clicking on the submit button. You can see the existing annotation by clicking on them.
	
### 2.10 Send Writing
To send writing, you can write you essay in the textbox, if you would like to upload a file, you should select upload essay option from the drop-down menu. After you select the language, the recommended users will appear and you can select by looking at their rating and language level.

### 2.11 Messages
To see and answer your messages go to messages page from navbar in the left you can see the list of the people you are chatting with and by clicking on the boxes on the left you can see the message history and send a message on the right

### 2.12 Search
To search a user or an exercise click on the search button on the navigation bar. First select if you want to search a user or exercise, then write your keyword for the search. For exercise you can further specify language, language level, and exercise type. Click on the search button to search to proceed.

### 2.13 Comment, Rate, Initiate Message to Another User
To make a comment and rate a user you should search them from user search and by clicking on the username from a list of users you can go to their profile. Here you can make a comment and rate the user and send a message. After sending a message you get redirected to the messages page.
 

# Backend
## 1. System Manual

### 1.1 Requirements
* NodeJS 10
* NPM
* PostgreSQL

### 1.2 Setup
1. Clone the project from Github Repository.
2. Change directory to the backend folder (bounswe2019group3/project/backend)
3. Install dependencies using the following command: ```npm install```
4. Start PostgreSQL database server
5. Database Setup - Initialize the database from the dump using one of the following commands:
- SQL:```psql -U postgres bulingo < db_dump.sql```
- TAR ```pg_restore -d bulingo db_dump.tar -c -U postgres```

### 1.3 Run the project
1. Run the following command to start the backend server: ```npm start```
2. Access the backend server on http://localhost:3000

# Android
## 1. System Manual

### 1.1 Requirements
* Android Studio
* Android SDK Tools
* JDK
* Android 6.0 and above (API Level 23)

### 1.2 Setup
1. Clone the project from Github Repository.
2. Open the source code in Android Studio.
3. Install a virtual device on Android Studio or connect an Android phone.

### 1.3 Run the project
1. Select a virtual device or connected Android phone in Android Studio.
2. Build and run the project on the selected device.

## 2. User Manual 
### 2.1 Requirements
* Android 6.0+
* Internet Connection
* User permissions

### 2.2 Usage
1. Setup APK file on your Android device.
2. Open the app.
3. Register or login with your existing account.
4. Never stop learning!