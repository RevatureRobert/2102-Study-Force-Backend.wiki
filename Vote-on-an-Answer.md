# **[POST]** /flashcards/vote

Allows user to downvote or upvote on a flashcard answer

### *Authority Allowed*
* USER
* ADMIN
* SUPER_ADMIN

### *Example Request:*
Value should be an integer, -1 for downvote and 1 for upvote.
```json
{
            "answerId": 1,
            "userId": 2,
            "value": -1
}
```
