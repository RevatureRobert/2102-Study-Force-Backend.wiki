# **[PUT]** /batches/deactivateBatch/{batchId}

Deactivates a batch. (Deactivates all users in the batch then deletes the batch)

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /batches/deactivateBatch/13
* /batches/deactivateBatch/224

### *Example Response:*
```json
{
    "batchId": 1,
    "name": "2102 Java Enterprise",
    "instructors": [
        {
            "userId": 1,
            "email": "admin@gmail.com",
            "name": "Robert",
            "authority": "ADMIN",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": true,
            "username": "admin@gmail.com",
            "enabled": true,
            "authorities": [
                "ADMIN"
            ],
            "accountNonExpired": true,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": true,
            "credentialsNonExpired": true
        }
    ],
    "users": [
        {
            "userId": 5,
            "email": "c@gmail.com",
            "name": "Steven",
            "authority": "USER",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": true,
            "username": "c@gmail.com",
            "enabled": false,
            "authorities": [
                "USER"
            ],
            "accountNonExpired": false,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": false,
            "credentialsNonExpired": false
        },
        {
            "userId": 3,
            "email": "a@gmail.com",
            "name": "Daniel",
            "authority": "USER",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": false,
            "username": "a@gmail.com",
            "enabled": true,
            "authorities": [
                "USER"
            ],
            "accountNonExpired": false,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": false,
            "credentialsNonExpired": false
        }
    ],
    "creationTime": "2021-05-11T15:08:25.929+00:00"
}
```
