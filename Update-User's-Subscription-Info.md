# **[PUT]** /users/subscription

Updates a user's subscription information

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/subscription

#### *Example Request Body:*
```json
{
    "userId" : 13, 
    "subscribedFlashcards" : true,
    "subscribedStacktrace" : false
}
```
### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "USER",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": false
}
```