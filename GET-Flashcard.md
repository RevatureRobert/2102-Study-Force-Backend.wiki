# **[GET]** /flashcards

Retrieves all users with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Optional URL parameter(s):*
| Name | Description | Additional Information |
| ---- | ----------- | ---------------------- |
| page | The number of the page to be retrieved | [page >= 0] Defaults to 0 if none provided |

### *Example Requests:*
* /flashcards?page=0
* /flashcards?page=1

### *Example Response Body:*
```json
{
  "content": [
    {
      "flashcardId": 96,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 95,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 94,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 93,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 92,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 91,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 90,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 89,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 88,
      "creatorId": 39,
      "topicName": "Hello12345",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    },
    {
      "flashcardId": 87,
      "creatorId": 39,
      "topicName": "string123",
      "question": "rando string1111345678912",
      "difficulty": 1,
      "resolved": false
    }
  ],
  "pageable": {
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "offset": 0,
    "pageSize": 10,
    "pageNumber": 0,
    "unpaged": false,
    "paged": true
  },
  "totalElements": 56,
  "totalPages": 6,
  "last": false,
  "size": 10,
  "number": 0,
  "sort": {
    "sorted": true,
    "unsorted": false,
    "empty": false
  },
  "numberOfElements": 10,
  "first": true,
  "empty": false
}
```