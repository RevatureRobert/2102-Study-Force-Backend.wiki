# **[POST]** /flashcards

Create a topic.

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /flashcards

#### *Example Request Body:*
```json
{
  "flashcardId": 0,
  "creator": {
    "userId": 0,
    "email": "string",
    "firstName": "string",
    "authority": "USER",
    "registrationTime": "2021-05-11T21:37:40.621Z",
    "lastLogin": "2021-05-11T21:37:40.621Z",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
  },
  "topic": {
    "id": 0,
    "topicName": "string"
  },
  "question": "string",
  "questionDifficultyTotal": 0,
  "questionDifficultyAverage": 0,
  "createdTime": "2021-05-11T21:37:40.621Z",
  "resolutionTime": "2021-05-11T21:37:40.621Z",
  "resolved": true
}
```

### *Example Response:*
```json
{
  "id": 0,
  "topicName": "string"
}
```