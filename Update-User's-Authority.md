# **[PUT]** /users/authority

Updates a user's authority

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/authority

#### *Example Request Body:*
```json
{
    "userId" : 13, 
    "authority" : "ADMIN"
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
    "active": true,
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```