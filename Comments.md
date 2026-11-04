A user will also be allowed to comment on other peoples suggestions. Users can click the comments button on a suggestion to view existing comments or post their own. 

<img width="1278" height="582" alt="image" src="https://github.com/user-attachments/assets/4977a92d-7121-4618-8227-9b569925f8fe" />

When a comment is submitted, the system checks for profanity and saves it to the Comments DynamoDB table. Each comment is linked to its suggestion using suggestionId and assigned a unique commentId based on the current date and time. The comment count is then updated.

<img width="575" height="41" alt="image" src="https://github.com/user-attachments/assets/b927e484-0ddb-409c-be7a-1935dcd00c36" />

