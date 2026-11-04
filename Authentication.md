The authentication for the website will be hosted through a Cognito User Pool. This will be a known database that uses email verification to authenticate accounts. As seen below, the user pool will use email verification and will be the first layer of security for the application.

<img width="1916" height="200" alt="image" src="https://github.com/user-attachments/assets/0def6342-8969-445e-841f-8ebf2e53f2ae" />

The Cognito user pool will be checked during the creation of a username and account for the web application. The user session will be used to capture the userId, which will be correlated to the email used to create the account. This will then be used to create a user in the Usertable. Now that the user has an account in Cognito, it will keep track of their Pseudonym and hasSuggestion boolean for the suggestions and comments being made.

<img width="1620" height="350" alt="image" src="https://github.com/user-attachments/assets/1ea8447f-cfb1-40bb-869e-ea687e45817d" />