# **[PUT]** /users/active

Updates a user's active status

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/active

#### *Example Request Body:*
```json
{
    "userId" : 13, 
    "active" : false
}
```

### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": false,
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```
