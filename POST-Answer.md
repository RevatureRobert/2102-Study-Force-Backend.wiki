# **[POST]** /answers

Create a answer.

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /answers

#### *Example Request Body:*
```json
{
  "userId": 0,
  "flashcardId": 0,
  "answer": "string"
}
```

### *Example Response:*
```json
{
  "answerId": 0,
  "creator": {
    "userId": 0,
    "email": "string",
    "firstName": "string",
    "authority": "USER",
    "registrationTime": "2021-05-11T21:26:12.366Z",
    "lastLogin": "2021-05-11T21:26:12.366Z",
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
      "registrationTime": "2021-05-11T21:26:12.366Z",
      "lastLogin": "2021-05-11T21:26:12.366Z",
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
    "createdTime": "2021-05-11T21:26:12.366Z",
    "resolutionTime": "2021-05-11T21:26:12.366Z",
    "resolved": true
  },
  "answerText": "string",
  "answerScore": 0,
  "selectedAnswer": true,
  "trainerSelected": true,
  "creationTime": "2021-05-11T21:26:12.366Z",
  "resolutionTime": "2021-05-11T21:26:12.366Z"
}
```