# **[POST]** /stacktrace/

Posts a new Stacktrace

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /stacktrace

### *Example Request Body:*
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