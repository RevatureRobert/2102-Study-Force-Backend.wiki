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
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 25 if non provided |
| sort | The field by which users will be sorted | [id \| registration \| email \| authority \| active \| lastlogin] Defaults to id if none provided |
| order | The order in which sorted users will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /users
* /users?page=2&offset=10
* /users?page=0&sort=”registration“&order=”desc”
* /users?page=13&offset=50&sort=”email”

### *Example Response Body:*
```json
[
  {
    "id": 0,
    "topicName": "string"
  }
]
```