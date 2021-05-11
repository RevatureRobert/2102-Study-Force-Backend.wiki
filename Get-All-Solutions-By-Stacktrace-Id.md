# **[GET]** /stacktrace/solution/{stacktraceId}

Retrieves all solutions by the given Stacktrace ID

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
* /stacktrace/solution/{stacktraceId}
* /stacktrace/solution/{stacktraceId}?page=1&offset=10

### *Example Response Body:*
```json
{
    "content": [
        {
            "solutionId": 9,
            "stackTraceId": 1,
            "userId": 2,
            "userName": "Elmblad",
            "body": "woah",
            "adminSelected": false,
            "creationTime": null,
            "totalVote": 0
        },
        {
            "solutionId": 3,
            "stackTraceId": 1,
            "userId": 2,
            "userName": "Elmblad",
            "body": "Try turning your computer off and on",
            "adminSelected": false,
            "creationTime": null,
            "totalVote": -1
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
    "totalElements": 2,
    "last": true,
    "totalPages": 1,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "first": true,
    "numberOfElements": 2,
    "empty": false
}
```