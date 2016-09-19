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

### Unsubscribe lesson

### Fetch subscribed lessons

### Update lesson

### Delete lesson

### Create exercise

### Fetch exercise

### Fetch exercises of lesson

### Update exercise

### Delete exercise

### Fetch random exercise of lesson

### Increase number of good answers of user

### Increase number of bad answers of user