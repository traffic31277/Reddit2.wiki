# Pseudonyms
To maintain anonymity, every user will be randomly assigned a pseudonym. This pseudonym will be visible on all of a user's suggestions and comments, and no two users can have the same pseudonym. Every user's pseudonym is rerandomized at the start of each week.

## Generation
Pseudonyms consist of an adjective and an animal name. In our database is the PseudonymPool table, which stores 500 adjectives and 100 animal words. Each word is assigned a partition key for ease of access, represented by the _id(string)_ in the database. We generated this table using a custom javascript script that formats an array of strings into DynamoDB item format.

<img width="640``" height="400" alt="image" src="https://github.com/user-attachments/assets/995f32f7-304b-4dac-b7fc-48233bbc6ce8" />

To generate a new pseudonym, we randomly generate an integer (0-499 for adjectives, 0-99 for animals) and build the partition key.
```typescript
  // Generate a random partition key for an adjective and an animal word.
  const adjectiveKey = `ADJECTIVE${Math.floor(Math.random() * 500)}`;
  const animalKey = `ANIMAL${Math.floor(Math.random() * 100)}`;
```

We then retrieve the words associated with these keys. 
```typescript
// Retrieve the adjective item from the PseudonymPool table with the random key.
  const adjective = await pseudonymClient.send(
    new GetCommand({
      TableName: tableName,
      Key: {
        id: adjectiveKey
      },
    })
  );

  // Retrieve the animal item from the PseudonymPool table with the random key.
  const animal = await pseudonymClient.send(
    new GetCommand({
      TableName: tableName,
      Key: {
        id: animalKey
      },
    })
  );
```

Finally, the adjective and animal strings are concatenated and returned.
```typescript
  // Extract the string from the items from the PseudonymPool table.
  const adjectiveWord = adjective.Item?.word;
  const animalWord = animal.Item?.word;

  // Error Check
  if (typeof adjectiveWord !== "string" || typeof animalWord !== "string") {
    throw new Error(`PseudonymPool is missing ${!adjectiveWord ? adjectiveKey : animalKey}`);
  }

  // Return the new Pseudonym.
  return adjectiveWord + animalWord;
```

## Storage
Pseudonyms are stored both the User and the UsedPseudonyms tables. The former lets us link each pseudonym to a specifc user, and the latter is used to efficiently track which pseudonyms are currently in use. 
Below is the schema definitions for both the User and the UsedPseudonyms tables for clarity.
```Typescript
UsedPseudonyms: a.model({
  id: a.id().required(),
}),
User: a.model({
  pseudonym: a.string().required(),
  hasSuggestion: a.boolean().required() // Could remove this, only used on make suggestion page to prevent users from making multiple suggestions
}),
```
## Weekly Reset
We use a scheduled lambda function to facilitate the weekly reset. The resource file for this function defines the specific time that it runs and a timeout.
```Typescript
export const weeklyReset = defineFunction({
  name: "weekly-reset",
  timeoutSeconds: 30,
  schedule: "2 1 ? * 1 *", // Every sunday at 21:00 (9pm)
  // schedule: "every 1m"
});
```
When called, this function first retrieves the list of users from the database.
```Typescript
  // Recieve every user item in the User table as a list
  // THIS LIST ONLY RETURNS THE FIRST 100 ITEMS. ADD SUPPORT FOR PAGINATING LATER.
  const { data: users, errors }  = await userClient.models.User.list();
```

For each user, we first retrive the pseudonym stored in that user's profile and remove it from the UsedPseudonym table to free up that slot.
```Typescript
    // Delete the pseudonym of this user from the UsedPseudonyms table so it can be assigned again.
    const { data: deletedPseudonym, errors } = await userClient.models.UsedPseudonyms.delete({ id: user.pseudonym });
```

Next, a new pseudonym is generated. We then check if the pseudonym is in the UsedPseudonym table. If it is, then we generate a new pseudonym and check again. If it isnt, it gets added to the UsedPseudonym table and stored in the User's pseudonym field.
```Typescript
      // Generate Pseudonym
      const pseudonym = await generatePseudonym();

      // Check if the generated Pseudonym is currently being used 
      // by attempting to access an item from the UsedPseudonym table.
      const { data: result, errors } = await userClient.models.UsedPseudonyms.get({ id: pseudonym });
      console.log("Check result" + result?.id);

      // If the item access from the UsedPseudonym table fails (aka is null), the
      // pseudonym is currently unused and can thus be assigned.
      if (result == null) {

        // Add the new pseudonym to the UsedPseudonym table so that it cannot be used again this week.
        await userClient.models.UsedPseudonyms.create({
          id: pseudonym,
        });

        // Update this user's pseudonym field with the new pseudonym.
        await userClient.models.User.update({
          id: user.id,
          pseudonym: pseudonym
        });
```

Once this function completes, every user will have been assigned a random, unique pseudonym.

