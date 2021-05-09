# **[GET]** /users/me

Retrieves a user based on their access token.

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/me

### *Example Response:*
```json
{
    "userId": 22,
    "email": "cool@gmail.gov",
    "name": "Cool Guy",
    "authority": "SUPER_ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
}
```