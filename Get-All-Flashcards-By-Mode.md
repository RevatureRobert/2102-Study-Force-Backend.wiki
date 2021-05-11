# **[GET]** /flashcards

Retrieves flashcards by mode
### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| difficulty | The number of the page to be retrieved | Easy, medium, or hard |
| topic | The topic of the questions |
| resolved status | The status of an answer |


### *Example Requests:*
* /flashcards?difficulty/?difficulty=difficultyscore
* /flashcards?topics/?topic=topicname&page=pageNumber
* /flashcards?resolved/?resolved=isResolved

### *Example Response Body:*
```json

```