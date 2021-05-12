# **[GET]** /stacktrace/chosen-solution

Posts a new Stacktrace

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| solutionId | The id to be assigned to the stacktrace chosenSolution field |
| stacktraceId| the primary key for the stacktrace table|

### *Example Requests:*
* /stacktrace/chosen-solution?solutionId=1&stacktraceId=3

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
    "chosenSolution": 1,
    "creationTime": "2017-07-24T00:10:11.000+00:00"
}