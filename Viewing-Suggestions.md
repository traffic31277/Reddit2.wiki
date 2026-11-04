# Leaderboard 

The main leaderboard page is where all suggestions from the past week are visible.

[ADD IMAGE HERE]
 
Accessible through `amplifyapp.com/leaderboard/`. 

Posts are sized to fit the length of its content, there is a max size. Any overflow text is available through scrolling. 

## Rendering Posts
Posts are rendered by pulling the list of posts from the DynamoDB Table, the posts are re-rendered whenever the page reloads, and are sorted by recency by default.

## Sorting
There are two sorting options for the post list, by likes and recency, both descending. Posts are sorted and rendered in real time using Reacts async UseEffect() functionality. The list is sorted by updating a local `resorted` variable that triggers another UseEffect().

<img width="1584" height="443" alt="image" src="https://github.com/user-attachments/assets/b1a29164-9417-46db-a844-0c4c13cfb2cc" />

Found in `src/ts/leaderboard.tsx`, import as `import Leaderboard from './leaderboard.tsx';`

The suggestion page (/mail), leaderboard page (/leaderboard), and archive (current redirects to /) are accessible through the navigation bar available at the bottom of the page. 

# Top Suggestions Archive
The archive page is functionally identical to the leaderboard, except it pulls from a board of past winners. 


