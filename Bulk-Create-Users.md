# **[POST]** /users/bulk

Bulk creates new users from a list of emails.

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /users/bulk

#### *Example Request Body:*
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
