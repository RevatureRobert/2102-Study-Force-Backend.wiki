# **[GET]** /users/email

Gets a user with with specified email

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Required URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| email | The email of the user being requested | |

### *Example Requests:*
* /users/email?email=jdoe@fake.com
* /users/email?email=cool@website.gov

### *Example Response:*
```json
{
    "userId": 1,
    "email": "cool@website.gov",
    "name": "Cool Guy",
    "authority": "SUPER_ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": false,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
}
```