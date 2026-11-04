# Weekly Reset
The weekly reset is a core function of Profbox. It resets the pseudonyms of all users, stores the top-rated suggestion of the week, and allows all users to submit a suggestion again. The weekly reset occurs at 12 am on Mondays.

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