# /users

## **[GET]** /users

Gets all users with pagination

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
| sort | The field by which users will be sorted | [id \| registration \| email \| authority \| active \| lastlogin] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /user
* /user?page=2&offset=10
* /user?page=0&sort=”registration“&order=”desc”
* /user?page=13&offset=50&sort=”email”

### *Example Response Body:*
```json
{
    "content": [
        {
            "userId": 1,
            "email": "dan@gmail.com",
            "name": "Daniel",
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

## **[GET]** /users/{id}

Gets a user with specified user id

### *Example Requests:*
* /user/16
* /user/202

### *Example Response Body:*
```json
{
    "userId": 1,
    "email": "dan@gmail.com",
    "name": "Daniel",
    "authority": "USER",
    "registrationTime": "2021-05-04T14:59:24.239+00:00",
    "lastLogin": "2021-04-30T16:00:01.000+00:00",
    "active": true,
    "subscribedStacktrace": true,
    "subscribedFlashcard": true
}
```

## **[GET]** /users/email

Gets a user with with specified email


### *Example Requests:*
* /user/email?email=jdoe@fake.com
* /user/email?email=cool@website.gov
