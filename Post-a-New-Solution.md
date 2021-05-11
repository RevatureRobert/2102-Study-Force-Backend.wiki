# **[POST]** /stacktrace/solution

Posts a new solutions

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request Body:*
```json
{
        "solutionId": 0,
        "stackTraceId": 1,
        "userId": 1,
        "userName": null,
        "body": "Some Body",
        "adminSelected": false,
        "creationTime": "2017-07-23"
}
```

### *Example Response Body:*
```json
{
    "solutionId": 11,
    "stackTraceId": 1,
    "userId": 1,
    "userName": "Elmblad",
    "body": "Something New",
    "adminSelected": false,
    "creationTime": "2017-07-22",
    "totalVote": 0
}
```