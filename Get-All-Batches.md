# **[GET]** /batches

Retrieves all batches with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
| sort | The field by which users will be sorted | [id \| time \| name] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /batches
* /batches?page=2&offset=10
* /batches?page=0&sort=”name“&order=”desc”
* /batches?page=13&offset=50&sort=”time”

### *Example Response Body:*
```json
{
    "content": [
        {
            "batchId": 1,
            "name": "21034 Enterprise2",
            "instructors": [
                {
                    "userId": 1,
                    "email": "admin@gmail.com",
                    "name": "Robert",
                    "authority": "ADMIN",
                    "registrationTime": "2021-05-06T12:32:20.110+00:00",
                    "lastLogin": "2021-05-06T12:32:20.110+00:00",
                    "active": true,
                    "username": "admin@gmail.com",
                    "enabled": true,
                    "authorities": [
                        "ADMIN"
                    ],
                    "accountNonExpired": true,
                    "subscribedFlashcard": true,
                    "subscribedStacktrace": true,
                    "accountNonLocked": true,
                    "credentialsNonExpired": true
                }
            ],
            "users": [
                {
                    "userId": 7,
                    "email": "e@gmail.com",
                    "name": "Anakin",
                    "authority": "USER",
                    "registrationTime": "2021-05-06T12:32:20.110+00:00",
                    "lastLogin": "2021-05-06T12:32:20.110+00:00",
                    "active": true,
                    "username": "e@gmail.com",
                    "enabled": true,
                    "authorities": [
                        "USER"
                    ],
                    "accountNonExpired": true,
                    "subscribedFlashcard": true,
                    "subscribedStacktrace": true,
                    "accountNonLocked": true,
                    "credentialsNonExpired": true
                },
                {
                    "userId": 5,
                    "email": "c@gmail.com",
                    "name": "Steven",
                    "authority": "USER",
                    "registrationTime": "2021-05-06T12:32:20.110+00:00",
                    "lastLogin": "2021-05-06T12:32:20.110+00:00",
                    "active": true,
                    "username": "c@gmail.com",
                    "enabled": true,
                    "authorities": [
                        "USER"
                    ],
                    "accountNonExpired": true,
                    "subscribedFlashcard": true,
                    "subscribedStacktrace": true,
                    "accountNonLocked": true,
                    "credentialsNonExpired": true
                },
                {
                    "userId": 3,
                    "email": "a@gmail.com",
                    "name": "Daniel",
                    "authority": "USER",
                    "registrationTime": "2021-05-06T12:32:20.110+00:00",
                    "lastLogin": "2021-05-06T12:32:20.110+00:00",
                    "active": true,
                    "username": "a@gmail.com",
                    "enabled": true,
                    "authorities": [
                        "USER"
                    ],
                    "accountNonExpired": true,
                    "subscribedFlashcard": true,
                    "subscribedStacktrace": true,
                    "accountNonLocked": true,
                    "credentialsNonExpired": true
                }
            ],
            "creationTime": "2021-05-11T15:08:25.929+00:00"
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
        "pageSize": 10,
        "unpaged": false,
        "paged": true
    },
    "totalElements": 1,
    "totalPages": 1,
    "last": true,
    "size": 10,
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