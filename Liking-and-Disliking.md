Users can upvote or downvote suggestions using the arrow buttons. Each user can only have one active vote per suggestion. 

<img width="1291" height="238" alt="image" src="https://github.com/user-attachments/assets/69dbe8f1-a6dc-4245-8634-c71522f09f7d" />

Clicking the same arrow again removes the vote, while clicking the opposite arrow changes it. The total number of upvotes is displayed between the arrows and updates after a successful vote.

<img width="545" height="36" alt="image" src="https://github.com/user-attachments/assets/7521a5e5-e0d2-412d-8a15-15682698271c" />

The system uses DynamoDB to update the user's vote in the SuggestionVotes table and the corresponding like and dislike counts in the Suggestions table. This ensures both operations are completed together and helps maintain accurate vote totals. After a successful vote, the displayed count updates automatically without refreshing the page. When a user revisits a suggestion, the system retrieves their previous vote to ensure their selection is remembered. 