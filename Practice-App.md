# Practice App
## 1. Source Code and Deployed System:
### 1.1. Deployed system (AWS): [TBA]()
### 1.2. Source code (tested, reviewed) (Git): [practice-app](https://github.com/bounswe/bounswe2019group3/tree/master/practice-app)

## 2. Documentation
### 2.1. Brief description of software
This software has single word-based search engine concept. It has translation feature and according to this translation word it operates image search, lyrics&songs search and finding synonyms features. Software has a basic application interface.  
### 2.2. System requirements
### 2.3. User manual
For Backend :
* for linux or mac os:
```
./mvnw spring-boot:run
```

* for windows:
```
mvnw.cmd spring-boot:run
```

#### API

##### Endpoints:
* "/translate": Translation Feature
* "/lyrics_song_search": Lyrics & Song Search Feature
* "/image_search": Image Search Feature
* "/synonyms_search": Synonyms Search Feature

For Frontend :
In the project directory, you can run:

##### `npm start`

Runs the app in the development mode.<br>
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br>
You will also see any lint errors in the console.

##### `npm test`

Launches the test runner in the interactive watch mode.<br>
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

##### `npm run build`

Builds the app for production to the `build` folder.<br>
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br>
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

##### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (Webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.


### 2.4. Design of product
#### Class Diagram
![](https://github.com/bounswe/bounswe2019group3/blob/master/API%20diagrams/API-Class%20Diagram.png)
#### Sequence Diagrams
##### Translation
![](https://github.com/bounswe/bounswe2019group3/blob/master/API%20diagrams/API-translation.png)
##### Lyrics Song Search
![](https://github.com/bounswe/bounswe2019group3/blob/master/API%20diagrams/API-lyrics%20song%20search.png)
##### Synonyms Search
![](https://github.com/bounswe/bounswe2019group3/blob/master/API%20diagrams/API-Synonyms%20Search.png)