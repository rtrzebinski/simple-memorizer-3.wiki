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

POST `/api/lessons`

Parameters:

* name - string, required
* visibility - string, required, 'public' or 'private'




