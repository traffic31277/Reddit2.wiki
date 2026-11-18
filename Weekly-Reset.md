# Weekly Reset
The weekly reset is a core function of Profbox. It resets the pseudonyms of all users, stores the top-rated suggestion of the week, and allows all users to submit a suggestion again. The weekly reset occurs at 12 am on Mondays.

## User Reset
We use a scheduled lambda function to facilitate the weekly reset. The resource file for this function defines the specific time that it runs and a timeout.
```Typescript
export const weeklyReset = defineFunction({
  name: "weekly-reset",
  timeoutSeconds: 60,
  schedule: "0 6 ? * 2 *", // Every Monday at 6:00 am in UTC (AKA Monday at 12:00am CST)
});
```
When called, this function will loop through every user in the Users table via a scan command.
```Typescript
let lastKey;
  try {
    do {
      let page = await externalClient.send(new ScanCommand({
        TableName: USERS_TABLE_NAME,
        ExclusiveStartKey: lastKey,
      }));
      for (const user of page.Items ?? []) {
```

For each user, we first retrieve the pseudonym stored in that user's profile and remove it from the UsedPseudonym table to free up that slot.
```Typescript
// Delete the pseudonym of this user from the UsedPseudonyms table so it can be assigned again.
const response = await externalClient.send(
  new DeleteCommand({
    TableName: USED_PSEUDONYMS_TABLE_NAME,
    Key: {
      id: user.pseudonym
    }
  })
);
```

Next, we generate a new pseudonym for the user using the assignPseudonym Lambda Function.
```Typescript
// Assign a new pseudonym to this user
const { data, errors } = await schemaClient.queries.assignPseudonym({
  userId: user.userId,
});
```

Finally, the hasSuggestion flag for this user is set to false, allowing them to submit a new suggestion.
```Typescript
// Reset the hasSuggestion flag for this user to false, allowing them to submit another suggestion
await externalClient.send(
  new UpdateCommand({
    TableName: "Users",
    Key: {
      userId: user.userId
    },
    UpdateExpression: "SET #hasSuggestion = :hasSuggestion",
    ExpressionAttributeNames: { "#hasSuggestion": "hasSuggestion" },
    ExpressionAttributeValues: { ":hasSuggestion": false }
  })
);
```

## Top Suggestion 
During the weekly reset, the top-liked suggestion will be saved to the database.

Firstly, we calculate the start date of the last week and create a _suggestionId_ from it.
``` Typescript
  let date = new Date()
  date.setDate(date.getDate() - 7)
  const lastResetDate = `SUGGESTION_${date.toISOString()}`
```

Next, using the generated _suggestionId_, we scan the Suggestions table while filtering for suggestions posted after the start date.
``` Typescript
  const suggestions = [];
  let suggestionLastKey;
  do {
    const page = await externalClient.send(new ScanCommand({
      TableName: SUGGESTIONS_TABLE_NAME,
      FilterExpression: "#suggestionId > :threshold", // Only include suggestions that are later than the reset date
      ExpressionAttributeNames: {
        "#suggestionId": "suggestionId",
      },
      ExpressionAttributeValues: {
        ":threshold": lastResetDate,
      },
      ExclusiveStartKey: suggestionLastKey,
    }));

    suggestions.push(...(page.Items ?? []));
    suggestionLastKey = page.LastEvaluatedKey;
  } while (suggestionLastKey);
```

All of the suggestions from the past week are stored in an array. Next, we need to find the Suggestions with the most likes, which is done by simply checking the _likes_ field of each item.
``` Typescript
  let topSuggestion = null
  let topLikesCount = -9999999

  for (const item of suggestions) {
    if (topLikesCount < item.likes) {
      topLikesCount = item.likes;
    }
  }

  for (const item of suggestions) {
    if (topLikesCount == item.likes) {
      if (topSuggestion == null) {
        topSuggestion = []
      }
      topSuggestion.push(item);
    }
  }
```

Finally, we push the highest rated suggestion to the TopSuggestions database table. If there was a tie, multiple suggestions will be pushed.
``` typescript
  if (topSuggestion != null) {
    for (const item in topSuggestion) {
      await externalClient.send(
        new PutCommand({
          TableName: TOP_SUGGESTIONS_TABLE_NAME,
          Item: {
            suggestionId: item.suggestionId,
            pseudonym: item.pseudonym,
            text: item.text,
            likes: item.likes,
            comments: item.comments
          }
        })
      )
    }
  }
```


