### User signup

POST `/api/signup` 

Parameters:

* email
* password

Response:

User object with api_token



### User login

POST `/api/login` 

Parameters:

* email
* password

Response:

User object with api_token



### Create lesson


### Create exercise

POST `/lessons/{lesson_id}/exercises`

Parameters:

* name
* visibility
