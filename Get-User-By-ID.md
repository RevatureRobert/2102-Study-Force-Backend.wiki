# **[GET]** /users/{id}

Retrieves a user with specified user id

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/16
* /users/202

### *Example Response Body:*
```json
{
    "userId": 1,
    "email": "dan@gmail.com",
    "name": "Daniel",
    "authority": "USER",
    "registrationTime": "2021-05-04T14:59:24.239+00:00",
    "lastLogin": "2021-04-30T16:00:01.000+00:00",
    "active": true,
    "subscribedStacktrace": true,
    "subscribedFlashcard": true
}
```