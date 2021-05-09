# **[GET]** /users/search

Retrieves all users with name or email like the search string

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Required URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| search | The string being searched for | |

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 25 if non provided |
| sort | The field by which users will be sorted | [id \| registration \| email \| authority \| active \| lastlogin] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /users/search?search="bob"&page=1&offset=25&sort=”lastlogin”
* /users/search?search="@yahoo.com"

### *Example Response*
```json
{
    "content": [
        {
            "userId": 1,
            "email": "tboy@yahoo.com",
            "name": "Tony Stark",
            "authority": "USER",
            "registrationTime": "2021-05-04T14:59:24.239+00:00",
            "lastLogin": "2021-04-30T16:00:01.000+00:00",
            "active": true,
            "subscribedStacktrace": true,
            "subscribedFlashcard": true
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
        "pageSize": 25,
        "unpaged": false,
        "paged": true
    },
    "last": true,
    "totalElements": 1,
    "totalPages": 1,
    "size": 25,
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