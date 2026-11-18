There is a comment cooldown that prevents spamming of comments. This function will take all the previous users' comments under the specific suggestion and will find the latest one. Then, it compares the timestamp of the latest comment with the time the current comment is being created, and if the difference is less than the defined COMMENT_COOLDOWN variable, it stops the creation.

<img width="1084" height="596" alt="image" src="https://github.com/user-attachments/assets/7863b7a7-6ebf-4827-9063-eaf93d2313f1" />

Then, it will provide an error message with the current time remaining for the next comment if spam is detected.

<img width="772" height="280" alt="image" src="https://github.com/user-attachments/assets/1f504668-3b42-4a0c-892f-39c48e0551ff" />
