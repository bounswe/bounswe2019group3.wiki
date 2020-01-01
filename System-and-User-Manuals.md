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