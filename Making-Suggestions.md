# Suggestions
Suggestions are the core of our website; it is how the users can convey their feedback to the professor. Users are able to make suggestions and have them stored by our database.

## Making Suggestions
Users can make suggestions through the **Make Your Suggestion!** page, where they type and submit their suggestions to the database.

<img width="690" height="232" alt="image" src="https://github.com/user-attachments/assets/b52b2bd8-9658-4513-92a7-b91d25445ddc" />

## Storage
Suggestions are stored in the Suggestion table. They have three fields: _text_, _likes_, and _userId_.
- _text_: Stores the text of the suggestion
- _likes_: Stores the total number of likes on the post (currently unimplemented).
- _userID_: Stores the id of the user who made the suggestion, used for identification purposes. 

Below is the schema definition of the suggestion table.
```Typescript
  Suggestion: a.model({
    userId: a.string().required(),
    text: a.string().required(),
    likes: a.integer()
  }),
```
