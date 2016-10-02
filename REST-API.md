[User register](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#user-register)

[User login](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#user-login)

[Send password reset email](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#send-password-reset-email)

[Create lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#create-lesson)

[Fetch owned lessons](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-owned-lessons)

[Subscribe lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#subscribe-lesson)

[Unsubscribe lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#unsubscribe-lesson)

[Fetch subscribed lessons](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-subscribed-lessons)

[Fetch lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-lesson)

[Update lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#update-lesson)

[Delete lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#delete-lesson)

[Create exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#create-exercise)

[Fetch exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-exercise)

[Fetch exercises of lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-exercises-of-lesson)

[Update exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#update-exercise)

[Delete exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#delete-exercise)

[Fetch random exercise of lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-random-exercise-of-lesson)

[Increase number of good answers of user](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#increase-number-of-good-answers-of-user)

[Increase number of bad answers of user](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#increase-number-of-bad-answers-of-user)

### User register

POST `/api/register` 

* email - string, required
* password - string, required

response: user object with api_token



### User login

POST `/api/login` 

* email - string, required
* password - string, required

response: user object with api_token



### Send password reset email

POST `/api/password/email` 

* email - string, required



### Create lesson

POST `/api/lessons`

* api_token - string, required
* name - string, required
* visibility - string, required, 'public' or 'private'

response: lesson object



### Fetch owned lessons

GET `/api/lessons/owned`

* api_token - string, required

response: lessons collection




### Subscribe lesson

POST `/api/lessons/{lesson_id}/user`

* api_token - string, required



### Unsubscribe lesson

DELETE `/api/lessons/{lesson_id}/user`

* api_token - string, required



### Fetch subscribed lessons

GET `/api/lessons/subscribed`

* api_token - string, required

response: lessons collection



### Fetch lesson

POST `/api/lessons/{lesson_id}`

* api_token - string, required

response: lesson object



### Update lesson

PATCH `/api/lessons/{lesson_id}`

* api_token - string, required
* name - string, optional
* visibility - string, optional, 'public' or 'private'

response: lesson object



### Delete lesson

DELETE `/lessons/{lesson_id}`

* api_token - string, required



### Create exercise

POST `/api/lessons/{lesson_id}/exercises`

* api_token - string, required
* question - string, required
* answer - string, required

response: exercise object



### Fetch exercise

GET `/api/exercises/{exercise_id}`

* api_token - string, required

response: exercise object




### Fetch exercises of lesson

GET `/api/lessons/{lesson_id}/exercises`

* api_token - string, required

response: exercises collection



### Update exercise

PATCH `/api/exercises/{exercise_id}`

* api_token - string, required
* question - string, optional
* answer - string, optional

response: exercise object



### Delete exercise

DELETE `/api/exercises/{exercise_id}`

* api_token - string, required



### Fetch random exercise of lesson

GET `/api/lessons/{lesson_id}/exercises/random`

* api_token - string, required

response: exercise object



### Increase number of good answers of user

POST `/api/exercises/{exercise_id}/increase-number-of-good-answers-of-user`

* api_token - string, required



### Increase number of bad answers of user

POST `/api/exercises/{exercise_id}/increase-number-of-bad-answers-of-user`

* api_token - string, required