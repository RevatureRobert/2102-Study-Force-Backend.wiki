# **[GET]** /users

Retrieves all users with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
| sort | The field by which users will be sorted | [id \| registration \| email \| authority \| active \| lastlogin] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /users
* /users?page=2&offset=10
* /users?page=0&sort=”registration“&order=”desc”
* /users?page=13&offset=50&sort=”email”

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



# **[GET]** /users/{id}

Retrieves a user with specified user id

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/16
* /users/202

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



# **[GET]** /users/email

Gets a user with with specified email

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Required URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| email | The email of the user being requested | |

### *Example Requests:*
* /users/email?email=jdoe@fake.com
* /users/email?email=cool@website.gov

### *Example Response:*
```json
{
    "userId": 1,
    "email": "cool@website.gov",
    "name": "Cool Guy",
    "authority": "SUPER_ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": false,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
}
```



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
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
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
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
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



# **[GET]** /users/me

Retrieves a user based on their access token.

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/me

### *Example Response:*
```json
{
    "userId": 22,
    "email": "cool@gmail.gov",
    "name": "Cool Guy",
    "authority": "SUPER_ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
}
```



# **[POST]** /users/bulk

Bulk creates new users from a list of emails.

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/bulk

#### *Example Request Body:
```json
[
    {"email" : "email1@website.com"}, 
    {"email" : "bpinkerton@dadde5.com"},
    {"email" : "popcorn@website.com"}
]
```
### *Example Response:*

Status: Succeeded
Message: Import Job Completed Successfully. Some users were skipped.



# **[PUT]** /users/name

Updates a user's name

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/name

#### *Example Request Body:
```json
{
    "userId" : 13, 
    "name" : "Jacob Collier"
}
```
### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "USER",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```



# **[PUT]** /users/authority

Updates a user's authority

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/authority

#### *Example Request Body:
```json
{
    "userId" : 13, 
    "authority" : "ADMIN"
}
```
### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```



# **[PUT]** /users/active

Updates a user's active status

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/active

#### *Example Request Body:
```json
{
    "userId" : 13, 
    "active" : false
}
```
### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "ADMIN",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": false,
    "subscribedFlashcard": false,
    "subscribedStacktrace": false
}
```



# **[PUT]** /users/subscription

Updates a user's subscription information

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/subscription

#### *Example Request Body:
```json
{
    "userId" : 13, 
    "subscribedFlashcards" : true,
    "subscribedStacktrace" : false
}
```
### *Example Response:*
```json
{
    "userId": 13,
    "email": "360noscopesgam3er@gmail.co.uk",
    "name": "Jacob Collier",
    "authority": "USER",
    "registrationTime": "2021-05-04T17:22:09.232+00:00",
    "lastLogin": "2021-05-04T17:22:09.182+00:00",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": false
}
```