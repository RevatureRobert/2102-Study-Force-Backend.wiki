Retrieves a subscription with the specified user id

### Authority Allowed:
* USER
* ADMIN
* SUPER_ADMIN

### Example Requests:
* /subscriptions/flashcards?flashcard-id=2&user-id=1
* /subscriptions/flashcards?flashcard-id=5&user-id=13

### Example Response Body:
```
{
    "flashcardSubscriptionId": {
        "subscription": 1,
        "flashcard": 2
    },
    "flashcard": {
        "id": 2,
        "creator": {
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
        "topic": {
            "id": 1,
            "topicName": "What are the 5 sublanguages of SQL?"
        },
        "question": "What are the 5 sublanguages of SQL",
        "questionDifficultyTotal": 0,
        "questionDifficultyAverage": 0,
        "createdTime": "2021-05-10T19:38:26.215+00:00",
        "resolutionTime": null,
        "resolved": false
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