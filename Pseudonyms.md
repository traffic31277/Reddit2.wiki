# Pseudonyms
To maintain anonymity, every user will be randomly assigned a pseudonym. This pseudonym will be visible on all of a user's suggestions and comments, and no two users can have the same pseudonym. Every user's pseudonym is rerandomized at the start of each week.

## Generation
Pseudonyms consist of an adjective and an animal name. In our database is the PseudonymPool table, which stores all possible adjectives and animal words. Each word is assigned a partition key for ease of access, represented by the _id(string)_ in the database 
<img width="597" height="438" alt="image" src="https://github.com/user-attachments/assets/995f32f7-304b-4dac-b7fc-48233bbc6ce8" />
