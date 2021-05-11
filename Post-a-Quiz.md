# **[POST]** /flashcards/quiz

Creates a new quiz

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request Body:*
```json
    {
        "UserId": 1,
        "QuizName": "Questions to practice Java",
        "Flashcards": [{
                            "flashcardId": 3,
                       }{
                            "flashcardId": 51,
                       }
                      ]
     }