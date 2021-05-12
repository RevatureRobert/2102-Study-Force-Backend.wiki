# **[GET]** /stacktrace/{stacktraceId}

Retrieves all solutions by the given Stacktrace ID

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /stacktrace{stacktraceId}

### *Example Response Body:*
```json
{
    "stacktraceId": 3,
    "userId": 1,
    "userName": "joey",
    "title": "NullPointerException?? help",
    "body": "how do i help something help?",
    "technologyId": 3,
    "technologyName": "C++",
    "chosenSolution": 21,
    "creationTime": "2017-07-24T00:10:11.000+00:00"
}
```