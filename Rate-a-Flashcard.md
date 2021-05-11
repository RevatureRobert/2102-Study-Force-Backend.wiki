# **[POST]** /flashcards/rate

Rates a flashcard by difficulty

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request:*
(ratings should be from 1-3, easy medium and hard)
```json
{
            
            "flashcardId": 4,
            "userid": 3,
            "rating": 3
}
```
### *Example Response:*
```json
{
            
            "difficultyTotal": 14,
            "difficultyAverage": 2.45,
}
```
