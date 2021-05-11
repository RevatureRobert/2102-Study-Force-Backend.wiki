# **[POST]** /flashcards/rate

Subscribes user to a flashcard

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Requests:*
(ratings should be from 1-3, easy medium and hard)
```json
{
		“flashcardId” : “1”
		“userId”: “5”,
		“rating”: “2”
}
```
```json
{
		“flashcardId” : “2”
		“userId”: “2”,
		“rating”: “3”
}
```
