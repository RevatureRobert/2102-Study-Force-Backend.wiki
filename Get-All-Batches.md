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
TODO
```