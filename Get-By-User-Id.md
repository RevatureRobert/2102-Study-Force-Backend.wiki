Retrieves a page of  with the specified user id

### Authority Allowed:
* USER
* ADMIN
* SUPER_ADMIN

### Example Requests:
* /notifications/12
* /notifications/1

### Example Response Body:
```
{
    "content": [
        {
            "id": 6,
            "message": "Hello",
            "read": false,
            "timeToLive": "2021-05-15T13:55:23.143+00:00",
            "createdTime": "2021-05-12T13:55:23.213+00:00",
            "featureArea": "FLASHCARD",
            "userId": 1,
            "referenceId": 2
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "offset": 0,
        "pageSize": 10,
        "pageNumber": 0,
        "unpaged": false,
        "paged": true
    },
    "totalPages": 1,
    "totalElements": 1,
    "last": true,
    "size": 10,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 1,
    "first": true,
    "empty": false
}
```