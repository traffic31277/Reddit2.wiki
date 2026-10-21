The authentication for the website will be hosted through a Cognito User Pool. This will be a known database that uses email verification to authenticate accounts. As seen below, the user pool will use email verification and will be the first layer of security for the application.

<img width="1905" height="400" alt="image" src="https://github.com/user-attachments/assets/777f1daf-b64d-4345-988f-fa95a001aeb5" />

The Cognito user pool will be checked during the creation of a username and account for the web application. This will prevent spam and the creation of multiple accounts using the same email.