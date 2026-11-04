In order to make a suggestion, a user must first navigate to the Mailbox page.

<img width="680" height="390" alt="image" src="https://github.com/user-attachments/assets/c2d9368b-1001-49c9-ae52-7fe7499a7eac" />

The mailbox page contains:
- Mailbox icon
- Submit Suggestion button

The submit suggestion button will navigate to our submit suggestion page. The purpose of this page is give a layer between the home page and the submit suggestion page. This allows for seamless navigation.

The user will be unable to access the submit suggestion page if they have already submitted a suggestion this week. To do this, the page will check the current user's hasSuggestion field. If it is true, the submit suggestion button won't load.
