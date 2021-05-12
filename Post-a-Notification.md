Retrieves a page of notifications with the specified user id

### _Authority Allowed_
* USER
* ADMIN
* SUPER_ADMIN

### _Example Requests_:

* /notifications

### _Example Request Body:_
```
{
    "id": 0,
    "message": "Hello",
    "read": "false",
    "timeToLive": "null",
    "createdTime": "null",
    "featureArea": "FLASHCARD",
    "userId": 1,
    "referenceId":2
}
```
### _Example Response Body_:

No Response Body