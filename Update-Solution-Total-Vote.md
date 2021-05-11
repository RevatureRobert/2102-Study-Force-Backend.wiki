# **[PUT]** /stacktrace/solution/admin-selected/{solutionId}

Tallies the total votes on a solution

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN


### *Example Response Body:*
```json
{
    "solutionId": 6,
    "stackTraceId": 10,
    "userId": 2,
    "userName": "Elmblad",
    "body": "snnbfjds",
    "adminSelected": true,
    "creationTime": null,
    "totalVote": 0
}
```