# Suggestions
Suggestions are the core of our website; it is how the users can convey their feedback to the professor. Users are able to make suggestions and have them stored by our database.

## Making Suggestions
Users can make suggestions through the **Make Your Suggestion!** page, where they type and submit their suggestions to the database. Suggestions cannot contain any profanity; attempts to submit suggestions with profanity will be rejected.

<img width="700" height="345" alt="image" src="https://github.com/user-attachments/assets/f4e53028-eca4-4078-8bb4-0ff5c556c520" />

Upon clicking the submit button, the page will verify that the text does not contain profanity and then add a new item to the Suggesitons data table.

Firstly, the user's information is retrieved
```Typescript
// Get the user's id
            const { userId } = await getCurrentUser();

            // Get the user item from the Users table 
            const user = await docClient.send(
                new GetCommand({
                    TableName: "Users",
                    Key: {
                        userId: userId,
                    }
                })
            );
```

Next, the new suggestion is created with the user's id.
```Typescript
// Add a new item to the Suggestions table.
            await docClient.send(
                new PutCommand({
                    TableName: "Suggestions",
                    Item: {
                        userId: userId,                                         // Partition Key
                        suggestionId: `SUGGESTION_${new Date().toISOString()}`, // Sort Key
                        pseudonym: user.Item?.pseudonym,    
                        text: text,
                        likes: 0,
                        comments: 0
                    }
                })
            );
```

Finally, the user's hasSuggestion flag is set to true, and the user is forcefully navigated back to the mailbox page.
```Typescript
            // Set the hasSuggestion flag for this user to true
            await docClient.send(
                new UpdateCommand({
                  TableName: "Users",
                  Key: {
                    userId: userId
                  },
                  UpdateExpression: "SET #hasSuggestion = :hasSuggestion",
                  ExpressionAttributeNames: { "#hasSuggestion": "hasSuggestion" },
                  ExpressionAttributeValues: { ":hasSuggestion": true } 
                })
            );

            navigate('/mail');
```


