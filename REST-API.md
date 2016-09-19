### User signup

POST `/api/signup` 

Parameters:

* email - string, required
* password - string, required

Response:

User object with api_token



### User login

POST `/api/login` 

Parameters:

* email - string, required
* password - string, required

Response:

User object with api_token



### Create lesson

POST `/api/lessons`

Parameters:

* api_token - string, required
* name - string, required
* visibility - string, required, 'public' or 'private'

Response: lesson object

