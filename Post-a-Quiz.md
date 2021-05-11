# **[POST]** /flashcards/quiz

Retrieves all users with pagination

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request Body:*
```json
{
    "content": [
        {
            "UserId": 1,
            "QuizName": "Questions to practice Java"
            "Flashcards": [{
                                "flashcardId": 3,
                           }{
                                "flashcardId": 51,
                           }
        }
    ],