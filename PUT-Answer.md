# **[PUT]** /answers/{id}

Mark answer as correct

### *Authority Allowed*
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /answers/0
* /answers/1

### *Example Response:*
```json
{
  "answerId": 0,
  "creator": {
    "userId": 0,
    "email": "string",
    "firstName": "string",
    "authority": "USER",
    "registrationTime": "2021-05-11T21:25:24.719Z",
    "lastLogin": "2021-05-11T21:25:24.719Z",
    "active": true,
    "subscribedFlashcard": true,
    "subscribedStacktrace": true
  },
  "flashcard": {
    "id": 0,
    "creator": {
      "userId": 0,
      "email": "string",
      "firstName": "string",
      "authority": "USER",
      "registrationTime": "2021-05-11T21:25:24.720Z",
      "lastLogin": "2021-05-11T21:25:24.720Z",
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
    "createdTime": "2021-05-11T21:25:24.720Z",
    "resolutionTime": "2021-05-11T21:25:24.720Z",
    "resolved": true
  },
  "answerText": "string",
  "answerScore": 0,
  "selectedAnswer": true,
  "trainerSelected": true,
  "creationTime": "2021-05-11T21:25:24.720Z",
  "resolutionTime": "2021-05-11T21:25:24.720Z"
}
```