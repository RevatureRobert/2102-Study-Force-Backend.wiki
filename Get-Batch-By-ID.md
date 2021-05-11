# **[GET]** /batches/{id}

Retrieves a batch with specified batch id

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /batches/16
* /batches/202

### *Example Response Body:*
```json
{
    "batchId": 1,
    "name": "21034 Enterprise2",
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
            "userId": 7,
            "email": "e@gmail.com",
            "name": "Anakin",
            "authority": "USER",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": true,
            "username": "e@gmail.com",
            "enabled": true,
            "authorities": [
                "USER"
            ],
            "accountNonExpired": true,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": true,
            "credentialsNonExpired": true
        },
        {
            "userId": 5,
            "email": "c@gmail.com",
            "name": "Steven",
            "authority": "USER",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": true,
            "username": "c@gmail.com",
            "enabled": true,
            "authorities": [
                "USER"
            ],
            "accountNonExpired": true,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": true,
            "credentialsNonExpired": true
        },
        {
            "userId": 3,
            "email": "a@gmail.com",
            "name": "Daniel",
            "authority": "USER",
            "registrationTime": "2021-05-06T12:32:20.110+00:00",
            "lastLogin": "2021-05-06T12:32:20.110+00:00",
            "active": true,
            "username": "a@gmail.com",
            "enabled": true,
            "authorities": [
                "USER"
            ],
            "accountNonExpired": true,
            "subscribedFlashcard": true,
            "subscribedStacktrace": true,
            "accountNonLocked": true,
            "credentialsNonExpired": true
        }
    ],
    "creationTime": "2021-05-11T15:08:25.929+00:00"
}
```