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
            
            "flashcardId": 4,
            "userid": 3,
            "rating": 3
}
```
