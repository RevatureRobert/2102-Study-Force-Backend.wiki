Updates a notification

### _Authority Allowed_:

None, Notifications are updated by the System

### _Example Requests_:

* /notifications

### _Example Request Body:_
```
{
    "id": 0,
    "message": "Hello World!",
    "read": "false",
    "timeToLive": "2021-05-15T13:55:23.143+00:00",
    "createdTime": "2021-05-12T13:55:23.213+00:00",
    "featureArea": "FLASHCARD",
    "userId": 1,
    "referenceId":2
}
```
### _Example Response Body_:

No Response Body