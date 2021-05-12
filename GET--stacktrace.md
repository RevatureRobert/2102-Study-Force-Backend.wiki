# **[GET]** /stacktrace

Retrieves all Stacktraces 

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| pageSize| The number of elements per page | [5 \| 10 \| 20] Defaults to 5 if non provided |

### *Example Requests:*
* /stacktrace/solution/?page=0&pageSize=5

### *Example Response Body:*
```json
{
    "content": [
        {
            "stacktraceId": 15,
            "userId": 5,
            "userName": "joey",
            "title": "Error.stackTraceLimit = Infinity;",
            "body": "gr",
            "technologyId": 4,
            "technologyName": "Java",
            "chosenSolution": 33,
            "creationTime": "2021-05-10T15:52:53.653+00:00"
        },
        {
            "stacktraceId": 12,
            "userId": 5,
            "userName": "joey",
            "title": "Error stacktrace with angular 2 and webpack 2",
            "body": "my problem: i can see valid ts source-map files (see \"2\" on pic), but when i got exception i see only references to compiled bundle (see \"1\" on pic) in stacktrace. question: ",
            "technologyId": 7,
            "technologyName": "Angular",
            "chosenSolution": 0,
            "creationTime": "2021-05-10T14:42:39.058+00:00"
        },
        {
            "stacktraceId": 7,
            "userId": 5,
            "userName": "joey",
            "title": "Error.stackTraceLimit = Infinity;",
            "body": "17   5 I'm using the decorator to change the $exceptionHandler behavior, sending logs to the server. My problem with this is that the stackatrace of the exceptions seems useless, showing only part of the stack. For example:",
            "technologyId": 7,
            "technologyName": "Angular",
            "chosenSolution": 0,
            "creationTime": "2021-05-10T14:24:59.072+00:00"
        },
        {
            "stacktraceId": 4,
            "userId": 2,
            "userName": "joey",
            "title": "How do I make a slide show?",
            "body": "We have a big presentation on Thursday. Any advice for me would be appreciated!",
            "technologyId": 6,
            "technologyName": "PowerPoint",
            "chosenSolution": 22,
            "creationTime": "2021-05-10T13:27:43.947+00:00"
        },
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
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "offset": 0,
        "pageNumber": 0,
        "pageSize": 5,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 1,
    "last": true,
    "totalElements": 5,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 5,
    "first": true,
    "empty": false
}
```