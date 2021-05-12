Deletes a Subscription to a specific Flashcard

### _Authority Allowed:_
* USER
* ADMIN
* SUPER_ADMIN

### _Example Requests:_
* /subscriptions/stacktraces
* /subscriptions/stacktraces

### _Example Request Body:_
```
{
    "stacktraceId": 3,
    "userId": 1
}
```
### _Example Response Body:_
```
{
    "stacktraceSubscriptionId": {
        "subscription": 1,
        "stacktrace": 3
    },
    "stacktrace": {
        "stacktraceId": 3,
        "title": "Null Pointer Exception",
        "body": "What is a null pointer exception?",
        "creationTime": "2021-05-10T13:17:50.729+00:00",
        "chosenSolution": 0,
        "solutions": []
    },
    "subscription": {
        "id": 1,
        "user": {
            "userId": 1,
            "email": "pgonzalez@revature.net",
            "name": "Patrick",
            "authority": "ADMIN",
            "registrationTime": "1970-01-01T13:44:47.000+00:00",
            "lastLogin": "1970-01-01T13:44:47.000+00:00",
            "active": true,
            "enabled": true,
            "username": "pgonzalez@revature.net",
            "authorities": [
                {
                    "authority": "ADMIN"
                }
            ],
            "subscribedStacktrace": true,
            "subscribedFlashcard": true,
            "credentialsNonExpired": true,
            "accountNonLocked": true,
            "accountNonExpired": true
        },
        "endpoint": "",
        "key": "",
        "auth": ""
    }
}
```