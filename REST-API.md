### User signup

POST `/api/signup` 

* email - string, required
* password - string, required

response: user object with api_token



### User login

POST `/api/login` 

* email - string, required
* password - string, required

response: user object with api_token



### Create lesson

POST `/api/lessons`

* api_token - string, required
* name - string, required
* visibility - string, required, 'public' or 'private'

response: lesson object



### Fetch lesson

POST `/api/lessons/{lesson_id}`

* api_token - string, required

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

### Fetch exercise

### Fetch exercises of lesson

### Update exercise

### Delete exercise

### Fetch random exercise of lesson

### Increase number of good answers of user

### Increase number of bad answers of user