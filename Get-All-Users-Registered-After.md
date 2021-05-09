# **[GET]** /users/time/{epochMilliseconds}

Retrieves all users registered after a specified time with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 25 if non provided |
| sort | The field by which users will be sorted | [id \| registration \| email \| authority \| active \| lastlogin] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /users/time/1619996684739
* /users/time/1599479135932

### *Example Response*
```json
{
    "content": [
        {
            "userId": 1,
            "email": "dan@gmail.com",
            "name": "Daniel",
            "authority": "USER",
            "registrationTime": "2021-05-04T15:28:06.759+00:00",
            "lastLogin": "2021-04-30T18:00:01.000+00:00",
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
        "paged": true,
        "unpaged": false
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
    "first": true,
    "numberOfElements": 1,
    "empty": false
}
```