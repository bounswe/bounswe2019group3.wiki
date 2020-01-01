# CmpE451 Fall 2019 Group3 - FINAL MILESTONE 

## 1) Final Project Assessment
### 1.1) Introduction
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bulingo is a language learning platform. Since language is a tool for communication, Bulingo is also social. In Bulingo each user has a profile where other users can read about the users, also the comments done about them and their rating. Bulingo lets users practise with exercises for their levels, send writings to each other and evaluate the writings from different users to practice both reading and writing and provide a chat platform because we know that the best way to learn a language is to use it in the real life. Bulingo is also like a social platform where users can post comments about other users and rate them.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are lots of language learning platforms in the market but in the most of them you are alone. Just complete the exercises and level up. We believe that this is not the right approach to learn a language. We believe the best way to learn a language properly is to communicate and Bulingo is a great app to learn a language with communication.
<br>
### 1.2) Work done so far
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In our first milestone we had completed the login, sign-up, and log-out features of our web and mobile applications, and the language level determination feature to correctly identify how well the user knows a certain language. We also had completed the outlines of the profile page for both web and android application.
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For this milestone, firstly, we fixed our problems from the first milestone. We improved the UI in web and android. We also added the meanings of level ratings for users to understand. Then, moving forward, we finalized our work with profile page. Now, users can comment -and rate- on other people’s profile pages on both web and Android app. Profile pages now can be edited in both web and mobile in the user’s own profile page, which includes uploading new avatars and bio texts to database. We added user search functionality to find other users for chatting or viewing/commenting their page. In addition to these, we implemented chat functionality where you can view your chat history and message other users for both web and android. We implemented outline of the exercise page -with static content- on mobile. Additionally, exercise search and other exercise related endpoints are already available on the backend.
<br>
### 1.3) Road ahead
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;We will continue to our implementations following our requirements to add more features to our application. Our first concern right now is adding exercise functionality to web and mobile, which is the base of a learning platform. We plan to add level specific reading, writing, listening, grammar, vocabulary exercises and evaluate them to be effective on user’s level. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;We will also implement searching mechanism for exercises to find the desired content, filtered by type, language and level. We also plan to start working on the annotation feature after the exercises are done in both web and mobile.<br> 

## 2) List and status of deliverables
Note: See project plan for more.

| Name  | Delivery Date| Delivered| 
|:---:| :------: | :---: | 
| (Backend) Search API: User Search   | 23.10.19 | DONE |
| (Backend)Search API: Exercise Search   | 23.10.19 | DONE |
| (Backend) Updating User Profile | 01.11.19 | DONE  | 
| (Backend) Creating User Comment | 07.11.19| DONE  |
| (Backend) Exercise API: Get language level for choosen exercise type  | 15.11.19 | DONE  | 
| (Backend) Exercise API: Get questions for an exercise  | 15.11.19 | DONE  | 
| (Backend) Exercise API: Post answers | 15.11.19 | DONE  |
| (Frontend) Writing | 28.10.19| DONE  |
| (Frontend) Navbar | 01.11.19 | DONE  |
| (Frontend) Chat | 08.11.19| DONE  |
| (Frontend) Setting: Change Bio | 12.11.19 | DONE  |
| (Frontend) Setting: Change Avatar | 12.11.19 | DONE  |
| (Frontend) Profile Page: Comment | 12.11.19 | DONE  |
| (Frontend) Search: User Search | 19.11.19 | DONE  |
| (Frontend) Search: Exercise Search | 19.11.19 | DONE  |
| (Mobile) Chat: Chat screen | 01.11.19 | DONE  |
| (Mobile) Chat: Get messages | 31.10.19 | DONE  |
| (Mobile) Chat: Send messages | 06.11.19 | DONE  |
| (Mobile) Chat: Chat history screen | 07.11.19 | DONE  |
| (Mobile) Search: Design search screen | 14.11.19 | DONE  |
| (Mobile) Search: Implement user seach | 19.11.19| DONE  |
| (Mobile) Comment: Send comment to other user | 21.11.19 | DONE  |
| (Mobile) Profile Update: Designing profile page to adding setting button | 22.11.19 | DONE  |
| (Mobile) Profile Update: Implementing permission request activity from device | 26.11.19 | DONE  |
| (Mobile) Profile Update: Change bio | 22.11.19 | DONE  |
| (Mobile) Profile Update: Change avatar | 25.11.19 | DONE  |
| (Mobile) Exercise: Designing Exercise selection screen | 25.11.19 | DONE  |
| (Mobile) Exercise: Implementing exercises pages | 27.11.19 | DONE  |
| (Mobile) Recommendation: Implementing user recommendation for sending writing| 17.12.19 | DONE  |
| (Mobile) Writing: Designing writing screens for both sending and receiving essays| 19.12.19 | DONE  |
| (Mobile) Writing: Implementing writing screen | 23.12.19 | DONE  |
| (Mobile) Annotation: Implementing annotation | 23.12.19 | DONE  |

**Details about deliverables - Android**

Search : User can search for other users. They can search for exercises according to choosen language, type and level.<br>
Recommendation : User based recommendation when user wants to send writing.<br>
Comment : User can comments on other user’s bio.<br>
Chat: User can send and receive messages from/to other users.<br>
Profile Update : Users can update their own profile pages by changing their avatar and bio. <br>
Exercises: User can do listening, reading, grammar and vocabulary exercises.<br>
Annotation : User can annotate writing exercises that sent to her/him.<br>



<br>
<br>

## 3) A summary of coding work done by each team member
| Team Member | Contributions | 
|---| :------: |
|Burak İlkay Akgün| I am working in frontend with Neval and Hilal.After milestone 1, I changed profile page's components that are comments and informations parts, from static to dynamic. I designed and implemented navbar component to our site's all page and also reorganised logout mechanism.I implemented message page with Neval and I implemented message sending functionalities to another user.I provided the live messaging by sending request to our db each 2 second .I made some arrangement on time showing, I used moment js format to show time more understandable. I implemented search functionalities to the search page with Hilal and I implemented search result page that show the result of search and provide some functionalities to user like going to searched user's profile.I implement the send comment to the other user functionality in the other user profile page.Finally, I edited the project plan according to the feedback. |
|Samet Demir| I am a member of the Backend team. Also, I am responsible for the communication between the backend and other teams (mobile & frontend). After Milestone 1, I first designed the Chat API that includes all the messaging functionality. I implemented one of the Chat endpoints (general chat history). Then, I designed the Exercise API that includes exercise-related functionalities, the Search API, the user profile update endpoint, and create comment endpoint. I implemented the Search API including the exercise search and user search. Moreover, I implemented the user profile update endpoint, which includes file uploading. In the meantime, I created issues for the backend tasks, followed how we, members of the backend team, are doing about tasks and reviewed the work from other members of the backend team. |
|Yağmur Kahyaoğlu| As the android team we implemented update profile, user search, chat history, chat, exercise selection and adding comment features with Ebru and Bartu. I implemented the backend connections and worked on the styling for search and exercise selection related endpoints. We implemented the backend connections and styling for chat history, chat and adding comments with Ebru and Bartu. I also added a swipe to refresh feature to the chat history page. I updated the requirements according to the feedback after the first milestone with Berkay. |
|Bartu Ören| I am working in the Android sub-team. For this milestone, I worked on profile pages’ layouts for adding comments, profile page edit screen layout, uploading image from your gallery with Glide. I also worked on Java part to implement profile page button functionalities and sending new profile images to database with Yağmur and Ebru. I also worked on chat feature, for both layout and java part of the job. We used RecylerView for both Chat and Chat History pages and implemented database connections for chat with Yağmur and Ebru. |
|Sabri Bayrakdar| I am a member of backend team.For the second milestone, I implemented exercise APIs. I created exercise, exercisechoice, exercisequestion and comment models.I created initial exercise seeder files which are completed by Berkay.I created exercise API documentation.I got help from Samet at some points, because I had technical problems about my personal computer.|
|Ebru Zorlu| I am working in the Android team. For this milestone, I worked on new functionalities of profile page such as sending comment to a user, editing avatar and bio with Yağmur and Bartu. We implement user search functionality. We also worked on chat feature by implementing chat and chat history pages and database connections.I also worked on permission requests that asks the user to allow access to the phone while chosing photo on the profile update page. |
|Neval Tüllük| I am working in frontend team with Hilal and İlkay. After Milestone 1, I changed profile page's components that are comments and informations parts and design of exam page according to Milestone feedbacks. I worked on send message, receive message part with Ilkay on messsage page, also I designed whole page. Additionally, I implemented User profile page with send message and send comment functionalities. I designed the table after search on Search page.|
|Berke Can Gürer| |
|Berkay Özerbay|  I am working in backend team. For this milestone, I implemented the endpoint for creating user comments.I and Yağmur also edited the requirements page according to Cihat's review. Moreover, I also created questions their choices and answers in the exercise seeds(demo-exercise-*.js files).|
|Hilal Mente| I am working in frontend team. After Milestone 1, I helped Neval while designing exam page according to Instructor's feedback. For Milestone 2, I implemented Search Page with İlkay. Additionally, I implemented Settings page. |

## 5) Annotation Implementation & W3C Standard Compliance


## 6) API documentation

**(eski)**
Note: API doc is also available online on [http://18.184.207.248/api/docs/](http://18.184.207.248/api/docs/).

<a name="top"></a>
# bounswe2019group3-backend v1.0.0

backend project

- [auth](#auth)
	- [login](#login)
	- [logout](#logout)
	- [signup](#signup)
	
- [chat](#chat)
	- [create new message for username](#create-new-message-for-username)
	- [general chat history](#general-chat-history)
	- [chat history with username](#chat-history-with-username)
	
- [language](#language)
	- [return all exercise of type](#return-all-exercise-of-type)
	- [return the exercise](#return-the-exercise)
	- [evaluate the exercise](#evaluate-the-exercise)
	- [returns available languages](#returns-available-languages)
	- [evaluates level determination exam](#evaluates-level-determination-exam)
	- [returns level determination exam questions](#returns-level-determination-exam-questions)
	
- [search](#search)
	- [search](#search)
	
- [user](#user)
	- [create comment for username](#create-comment-for-username)
	- [returns all users](#returns-all-users)
	- [returns user details](#returns-user-details)
	- [update user details](#update-user-details)
	- [returns user comments](#returns-user-comments)
	- [returns user language level details](#returns-user-language-level-details)
	

# <a name='auth'></a> auth

## <a name='login'></a> login
[Back to top](#top)



```
POST /api/auth/login
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| id | `String` | <p>username or email of the user.</p> |
| password | `String` | <p>password of the user.</p> |


## <a name='logout'></a> logout
[Back to top](#top)



```
POST /api/auth/logout
```



## <a name='signup'></a> signup
[Back to top](#top)



```
POST /api/auth/signup
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| username | `String` |  |
| email | `String` |  |
| password | `String` |  |


# <a name='chat'></a> chat

## <a name='create-new-message-for-username'></a> create new message for username
[Back to top](#top)



```
POST /api/chat/:username
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| body | `Object` |  |
| body.message | `String` | <p>message text</p> |

### Success Response
Success-Response:

```
HTTP/1.1 204 OK
```

## <a name='general-chat-history'></a> general chat history
[Back to top](#top)



```
GET /api/chat/
```


### Success Response
Success-Response:

```
HTTP/1.1 200 OK
{
  "nb_new_messages": 3,
  "history": [
     {
         "username": "user",
         "last_message": "hello world",
         "nb_new_messages": 1,
         "last_message_date": "2013-10-21T13:28:06.419Z"
     },
     {
         "username": "admin",
         "last_message": "welcome to bulingo",
         "nb_new_messages": 2,
         "last_message_date": "2013-10-20T11:10:04.222Z"
     }
  ]
}
```

### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| chat | `Object` | <p>chat</p> |
| chat.nb_new_messages | `Integer` | <p>number of new messages (all)</p> |
| chat.history | `Object[]` | <p>chat history with all users (ordered by date)</p> |
| chat.history.username | `String` | <p>username</p> |
| chat.history.last_message | `String` | <p>last message</p> |
| chat.history.nb_new_messages | `Integer` | <p>number of new messages from that user</p> |
| chat.history.last_message_date | `String` | <p>date of the last message</p> |
## <a name='chat-history-with-username'></a> chat history with username
[Back to top](#top)



```
GET /api/chat/:username
```

### URL Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| username | `String` | <p>opponent user's username</p> |
| skip | `String` | <p>number of messages to skip</p> |
| limit | `String` | <p>number of messages to return</p> |


### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| messages | `Object[]` | <p>list of messages</p> |
| messages.to_username | `String` | <p>message receiver</p> |
| messages.from_username | `String` | <p>message sender</p> |
| messages.message | `String` | <p>message text</p> |
| messages.new | `Boolean` | <p>message is read boolean</p> |
# <a name='language'></a> language

## <a name='return-all-exercise-of-type'></a> return all exercise of type
[Back to top](#top)



```
GET /api/language/:language_abbr/exercise
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| exercise | `Object[]` | <p>exercises</p> |
| exercise.exersice_id | `Integer` | <p>exercise id</p> |
| exercise.title | `String` | <p>exercise title</p> |
| exercise.language_abbr | `String` | <p>exercise language abbreviation</p> |
| exercise.exercise_type | `Stirng` | <p>exercise exercise type</p> |
| exercise.level | `String` | <p>exercise level</p> |
| exercise.tags | `String` | <p>exercise tags</p> |
## <a name='return-the-exercise'></a> return the exercise
[Back to top](#top)



```
GET /api/language/:language_abbr/exercise/:exersice_id/questions
```



### Request body(JSON)
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| question_id | `String` | <p>question id</p> |
| desc | `String` | <p>question description</p> |
| media_url | `String` | <p>media url related to question (optional)</p> |
| media_type | `String` | <p>media type related to question (optional)</p> |
| media_start_time | `String` | <p>media start time related to question (optional)</p> |
| media_end_time | `String` | <p>media end time related to question (optional)</p> |
| choices | `Object[]` | <p>answer choices (optional: not available for writing)</p> |
| choices.id | `String` | <p>choice id</p> |
| choices.desc | `String` | <p>choice description</p> |
## <a name='evaluate-the-exercise'></a> evaluate the exercise
[Back to top](#top)



```
POST /api/language/:language_abbr/exercise/:exersice_id/evaluate
```

### Parameter Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| answers | `Object[]` |  |
| answers.question_id | `Integer` | <p>answer question id</p> |
| answers.choice_id | `Integer` | <p>answer choice id</p> |
| answers.text | `String` | <p>(optional: only available for writing)</p> |


### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| nb_correct_answers | `Integer` | <p>number of correct answers</p> |
| nb_questions | `Integer` | <p>number of questions</p> |
| answers | `Object[]` | <p>media related to question (e.g. listening material) (optional)</p> |
| answers.question_id | `Integer` | <p>question id</p> |
| answers.choice_id | `Integer` | <p>correct choices id</p> |
## <a name='returns-available-languages'></a> returns available languages
[Back to top](#top)



```
GET /api/language/
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| language | `Object[]` | <p>list of languages</p> |
| language.name | `String` | <p>language name</p> |
| language.abbr | `String` | <p>language abbreviation</p> |
## <a name='evaluates-level-determination-exam'></a> evaluates level determination exam
[Back to top](#top)



```
POST /api/language/:language_abbr/exam/evaluate
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| answers | `Object[]` | <p>list of answers</p> |
| answers.question_id | `Integer` | <p>question id</p> |
| answers.choices_id | `Integer` | <p>choices id</p> |


### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| grade | `String` | <p>result of evaluation</p> |
## <a name='returns-level-determination-exam-questions'></a> returns level determination exam questions
[Back to top](#top)



```
GET /api/language/:language_abbr/exam/questions
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| questions | `Object[]` | <p>list of exam questions</p> |
| questions.id | `Integer` | <p>question id</p> |
| questions.desc | `String` | <p>question description</p> |
| questions.choices | `Object[]` | <p>answer choices</p> |
| questions.choices.id | `Integer` | <p>answer choices id</p> |
| questions.choices.desc | `String` | <p>answer choices description</p> |
# <a name='search'></a> search

## <a name='search'></a> search
[Back to top](#top)



```
GET /api/search/
```

### URL Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| text | `String` | <p>text to be searched</p> |
| type | `String` | <p>what type of data to be searched (exercise/user)</p> |
| lang_abbr | `String` | <p>lang_abbr (exercise)</p> |
| level | `String` | <p>level (exercise)</p> |
| exercise_type | `String` | <p>exercise_type (exercise)</p> |


### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| result | `Object[]` | <p>result array</p> |
| result.type | `String` | <p>type of data</p> |
| result.username | `String` | <p>username of the user (optional: only for user type)</p> |
| result.exersice_id | `Integer` | <p>id of the exercise (optional: only for exercise)</p> |
| result.title | `String` | <p>title of the exercise (optional: only for exercise)</p> |
| result.lang_abbr | `String` | <p>language of the exercise (optional: only for exercise)</p> |
| result.exercises_type | `String` | <p>type of the exercise (optional: only for exercise)</p> |
| result.level | `Integer` | <p>level of the exercise (optional: only for exercise)</p> |
| result.tags | `String` | <p>tags of the exercise (optional: only for exercise)</p> |
# <a name='user'></a> user

## <a name='create-comment-for-username'></a> create comment for username
[Back to top](#top)



```
POST /api/user/:username/comments/
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| comment | `Object` |  |
| comment.text | `String` | <p>text</p> |
| comment.rating | `Integer` | <p>rating (1,2,3,4,5)</p> |

### Success Response
Success-Response:

```
HTTP/1.1 204 OK
```

## <a name='returns-all-users'></a> returns all users
[Back to top](#top)



```
GET /api/user/
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| user | `Object` | <p>user object</p> |
| user.username | `String` | <p>username</p> |
## <a name='returns-user-details'></a> returns user details
[Back to top](#top)



```
GET /api/user/:username
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| user | `Object` | <p>user object</p> |
| user.username | `String` | <p>username</p> |
| user.email | `String` | <p>email</p> |
| user.bio | `String` | <p>biography text</p> |
| user.avatar | `String` | <p>avatar url</p> |
| user.rating | `Float` | <p>rating from comments</p> |
## <a name='update-user-details'></a> update user details
[Back to top](#top)



```
POST /api/user/:username
```

### Request body(JSON) Parameters
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| user | `Object` | <p>user object</p> |
| user.bio | `String` | <p>biography text</p> |
| user.avatar | `File` | <p>avatar image file</p> |


## <a name='returns-user-comments'></a> returns user comments
[Back to top](#top)



```
GET /api/user/:username/comments
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| comments | `Object[]` | <p>comments</p> |
| comments.text | `String` | <p>comment text</p> |
| comments.rating | `String` | <p>comment rating</p> |
| comments.comment_by | `String` | <p>author of comment</p> |
| comments.comment_to | `String` | <p>target of comment</p> |
| comments.createdAt | `String` | <p>creation time of comment</p> |
## <a name='returns-user-language-level-details'></a> returns user language level details
[Back to top](#top)



```
GET /api/user/:username/language/level
```



### Success 200
| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| language_levels | `Object[]` | <p>language levels</p> |
| language_levels.lang_abbr | `String` | <p>language abbr</p> |
| language_levels.grade | `String` | <p>language level</p> |



## 7) Requirements


## 8) Design Documents

## 9) User Manual

## 10) System Manual

## 11) Project Plan
<img src="https://github.com/bounswe/bounswe2019group3/blob/master/451-project_plan/ProjectPlan-1.png" />