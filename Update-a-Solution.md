# **[PUT]** /stacktrace/solution

Updates a Solution

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request Body:*
```json
{
        "solutionId": 2,
        "stackTraceId": 1,
        "userId": 1,
        "body": "Hello",
        "adminSelected": false,
        "creationTime": "2017-07-23"
}
```

### *Example Response Body:*
```json
{
    "solutionId": 2,
    "stackTraceId": 1,
    "userId": 1,
    "userName": "Elmblad",
    "body": "Hello",
    "adminSelected": false,
    "creationTime": "2017-07-22",
    "totalVote": 0
}
```