# **[PUT]** /users/name

Updates a user's name

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/name

#### *Example Request Body:*
```json
{
    "userId" : 13, 
    "name" : "Jacob Collier"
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
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```