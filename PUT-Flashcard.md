# **[PUT]** /flashcards

Update a flashcard.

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
    "registrationTime": "2021-05-11T21:39:54.084Z",
    "lastLogin": "2021-05-11T21:39:54.084Z",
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
  "createdTime": "2021-05-11T21:39:54.084Z",
  "resolutionTime": "2021-05-11T21:39:54.084Z",
  "resolved": true
}
```

### *Example Response:*
```json
{
  "id": 0,
  "creator": {
    "userId": 0,
    "email": "string",
    "firstName": "string",
    "authority": "USER",
    "registrationTime": "2021-05-11T21:39:54.039Z",
    "lastLogin": "2021-05-11T21:39:54.039Z",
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
  "createdTime": "2021-05-11T21:39:54.039Z",
  "resolutionTime": "2021-05-11T21:39:54.039Z",
  "resolved": true
}
```