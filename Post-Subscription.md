Posts a subscription

### Authority Allowed:

* USER
* ADMIN
* SUPER_ADMIN

### Example Requests:
* /subscriptions
* /subscriptions

### Example Request Body:
```
{
    "id": 0,
    "userId": 1,
    "endpoint": "",
    "key": "",
    "auth": ""
}
```

### Example Response Body:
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