Retrieves a subscription with the specified user id

### _Authority Allowed:_

* USER
* ADMIN
* SUPER_ADMIN

### _Example Requests:_
* /subscriptions/12
* /subscriptions/1

### _Example Response Body:_
```
{
    "id": 1,
    "user": {
        "userId": 1,
        "email": "patrick@revature.net",
        "name": "Patrick",
        "authority": "ADMIN",
        "registrationTime": "1970-01-01T13:44:47.000+00:00",
        "lastLogin": "1970-01-01T13:44:47.000+00:00",
        "enabled": true,
        "active": true,
        "authorities": [
            {
                "authority": "ADMIN"
            }
        ],
        "subscribedFlashcard": true,
        "subscribedStacktrace": true,
        "username": "patrick@revature.net",
        "accountNonLocked": true,
        "accountNonExpired": true,
        "credentialsNonExpired": true
    },
    "endpoint": "",
    "key": "",
    "auth": ""
}
```