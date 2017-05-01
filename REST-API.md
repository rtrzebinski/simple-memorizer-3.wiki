Whenever object or collection is returned, it will be JSON encoded.

[User register](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#user-register)

[User login](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#user-login)

[Send password reset email](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#send-password-reset-email)

[Store lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#store-lesson)

[Fetch owned lessons](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-owned-lessons)

[Subscribe lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#subscribe-lesson)

[Unsubscribe lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#unsubscribe-lesson)

[Fetch subscribed lessons](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-subscribed-lessons)

[Fetch lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-lesson)

[Update lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#update-lesson)

[Delete lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#delete-lesson)

[Store exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#store-exercise)

[Fetch exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-exercise)

[Fetch exercises of lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-exercises-of-lesson)

[Update exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#update-exercise)

[Delete exercise](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#delete-exercise)

[Fetch random exercise of lesson](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#fetch-random-exercise-of-lesson)

[Handle good answer](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#handle-good-answer)

[Handle bad answer](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API#handle-bad-answer)



### User register

POST `/api/register` 

* email - string, required
* password - string, required

response codes:

200 OK - user object with api_token

```
{
   "data":{
      "id":524,
      "email":"590787f962362@example.com",
      "phone":null,
      "referral_code":"",
      "referral_balance":"0.00",
      "credit_balance":0,
      "last_billing_date":null,
      "next_billing_date":"2017-05-01",
      "first_week":true,
      "paused_subscription":null,
      "paused_subscription_date":null,
      "billing_cycle":null,
      "segments":[

      ],
      "api_token":"590787f962f84"
   }
}
```

422 invalid input



### User login

POST `/api/login` 

* email - string, required
* password - string, required

response codes:

200 OK - user object with api_token

401 incorrect credentials

422 invalid input



### Send password reset email

POST `/api/password/email` 

* email - string, required

response codes:

200 OK

422 invalid input

450 email address does not belong to any user



### Store lesson

POST `/api/lessons`

* api_token - string, required
* name - string, required
* visibility - string, required, 'public' or 'private'

response codes:

200 OK - lesson object

401 unauthorized

422 invalid input



### Fetch owned lessons

GET `/api/lessons/owned`

* api_token - string, required

response codes:

200 OK - lessons collection

401 unauthorized




### Subscribe lesson

POST `/api/lessons/{lesson_id}/user`

* api_token - string, required

response codes:

200 OK

401 unauthorized

403 forbidden

404 lesson not found



### Unsubscribe lesson

DELETE `/api/lessons/{lesson_id}/user`

* api_token - string, required

response codes:

200 OK

401 unauthorized

403 forbidden

404 lesson not found



### Fetch subscribed lessons

GET `/api/lessons/subscribed`

* api_token - string, required

response codes:

200 OK - lessons collection

401 unauthorized



### Fetch lesson

POST `/api/lessons/{lesson_id}`

* api_token - string, required

response codes:

200 OK - lesson object

401 unauthorized

403 forbidden

404 lesson not found



### Update lesson

PATCH `/api/lessons/{lesson_id}`

* api_token - string, required
* name - string, optional
* visibility - string, optional, 'public' or 'private'

response codes:

200 OK - lesson object

401 unauthorized

403 forbidden

404 lesson not found

422 invalid input



### Delete lesson

DELETE `/lessons/{lesson_id}`

* api_token - string, required

response codes: 

200 OK

401 unauthorized

403 forbidden

404 lesson not found



### Store exercise

POST `/api/lessons/{lesson_id}/exercises`

* api_token - string, required
* question - string, required
* answer - string, required

response codes:

200 OK - exercise object

401 unauthorized

403 forbidden

404 lesson not found

422 invalid input



### Fetch exercise

GET `/api/exercises/{exercise_id}`

* api_token - string, required

response codes:

200 OK - exercise object

401 unauthorized

403 forbidden

404 exercise not found



### Fetch exercises of lesson

GET `/api/lessons/{lesson_id}/exercises`

* api_token - string, required

response codes:

200 OK - exercises collection

401 unauthorized

403 forbidden

404 lesson not found



### Update exercise

PATCH `/api/exercises/{exercise_id}`

* api_token - string, required
* question - string, optional
* answer - string, optional

response codes:

200 OK - exercise object

401 unauthorized

403 forbidden

404 exercise not found

422 invalid input



### Delete exercise

DELETE `/api/exercises/{exercise_id}`

* api_token - string, required

response codes:

200 OK

401 unauthorized

403 forbidden

404 exercise not found



### Fetch random exercise of lesson

GET `/api/lessons/{lesson_id}/exercises/random`

* api_token - string, required

response codes:

200 OK - exercise object

401 unauthorized

403 forbidden

404 lesson not found

450 not enough exercises in lesson to fetch random exercise



### Handle good answer

POST `/api/exercises/{exercise_id}/handle-good-answer`

* api_token - string, required

response codes:

200 OK

401 unauthorized

403 forbidden

404 exercise not found



### Handle bad answer

POST `/api/exercises/{exercise_id}/handle-bad-answer`

* api_token - string, required

response codes:

200 OK

401 unauthorized

403 forbidden

404 exercise not found