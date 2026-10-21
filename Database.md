The project uses GraphQL to generate a DynamoDB instance in AWS. This is then hosted in AWS Amplify, which will allow for the storage of usernames, suggestions, and data querying.

Our current schema for the database uses a User model and a Suggestion model. These each have fields and will hold data that is queryable. As seen below, the schema is generated at the beginning of the build during the backend phase and will allow for input.

<img width="782" height="286" alt="Schema" src="https://github.com/user-attachments/assets/091d9f28-b670-4c88-b322-d98a244a1044" />

After the schema is generated, we can observe the current entries in the table using Amplify's GUI for backend resources. As seen below:

<img width="1915" height="400" alt="image" src="https://github.com/user-attachments/assets/afee0e35-58f9-4adf-b17a-c16e9db0e10e" />

In the future we will use api calls and functions to pull fetch data from the database, but the generation and handling of data is managed this way.
