# **[GET]** /flashcards/by-user/{userId}

Get All Flashcards By user id

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /flashcards/by-user/0
* /flashcards/by-user/1

### *Example Response:*
```json
{
  "totalElements": 0,
  "totalPages": 0,
  "size": 0,
  "content": [
    {
      "flashcardId": 0,
      "creatorId": 0,
      "topicName": "string",
      "question": "string",
      "difficulty": 0,
      "resolved": true
    }
  ],
  "number": 0,
  "sort": {
    "sorted": true,
    "unsorted": true,
    "empty": true
  },
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "sorted": true,
      "unsorted": true,
      "empty": true
    },
    "unpaged": true,
    "pageSize": 0,
    "pageNumber": 0,
    "paged": true
  },
  "first": true,
  "last": true,
  "empty": true
}
```