# **[GET]** /batches/time/{epochMilliseconds}

Retrieves all batches created after a specified time with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |
| offset | The number of elements per page | [5 \| 10 \| 25 \| 50] Defaults to 10 if non provided |
| sort | The field by which batches will be sorted | [id \| time \| name] Defaults to id if none provided |
| order | The order in which sorted batches will be arranged | [asc \| desc] Defaults to asc if none provided |

### *Example Requests:*
* /batches/time/1619996684739
* /batches/time/1599479135932

### *Example Response*
```json
//todo
```