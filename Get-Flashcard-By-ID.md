# **[GET]** /flashcards/{id}

Gets a flashcard with specified id

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
* /flashcards/1
* /flashcards/44

### *Example Response Body:*
```json
{
    "content": [
        {
            {
	"flashcardId": 1,
	"creatorId": "dan@gmail.com",
	"topic": "Daniel",
	"question": "USER",
	"questionDifficultyTotal": "2021-05-04T14:59:24.239+00:00",
	"questionDifficultyAverage": "2021-04-30T16:00:01.000+00:00"
}
}
]
}
```