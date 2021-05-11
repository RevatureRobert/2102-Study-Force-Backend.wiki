# **[PUT]** /flashcards/quiz

Updates a quiz

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request Body:*
```json
    {
        "Flashcards": [{
                            "flashcardId": 4,
                       }{
                            "flashcardId": 51,
                       }
                      ]
     }