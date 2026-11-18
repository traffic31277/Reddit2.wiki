# Leaderboard 

The main leaderboard page is where all suggestions from the past week are visible.

<img width="1282" height="598" alt="image" src="https://github.com/user-attachments/assets/dc5f0108-049e-4013-811c-a8f036fcbb01" />
 
Accessible through `amplifyapp.com/leaderboard/`. 

Posts are sized to fit the length of its content, there is a max size. Any overflow text is available through scrolling. 

## Rendering Posts
Posts are rendered by pulling the list of posts from the DynamoDB Table, the posts are re-rendered whenever the page reloads, and are sorted by recency by default.

Each post is its own object that are added dynamically to the list as they are added to the DynamoDB Table
<img width="711" height="552" alt="image" src="https://github.com/user-attachments/assets/eba29aa2-8abb-43f8-bc9a-b589df2a9440" />


## Sorting
There are two sorting options for the post list, by likes and recency, both descending. Posts are sorted and rendered in real time using Reacts async UseEffect() functionality. The list is sorted by updating a local `resorted` variable that triggers another UseEffect().


Found in `src/ts/leaderboard.tsx`, import as `import Leaderboard from './leaderboard.tsx';`

The suggestion page (/mail), leaderboard page (/leaderboard), and archive (current redirects to /) are accessible through the navigation bar available at the bottom of the page. 

# Top Suggestions Archive
The archive page is functionally identical to the leaderboard, except it pulls from a board of past winners. The post object differs slightly, in that while the like count id displayed, votes can not be cast. Additionally, the input form for adding comments has been removed. This modified comment suggestion is in `SuggestionCommentsArchive.tsx`


