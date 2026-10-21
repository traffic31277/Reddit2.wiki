# NavigationBar 

NavigationBar is a universal object that makes other pages accessible from any point in the website. 

<img width="1475" height="162" alt="image" src="https://github.com/user-attachments/assets/d1205fe9-2d00-4c2b-8bbf-fd75594830ec" />

This is accessible in `src/ts/navbar.tsx` and is importable from `import NavigationBar from './navbar';`. 

Navigation is handled through ReactDOMs Router functionality. Routing is marked in `src/ts/main.tsx`, and has 4 routes currently marked that link to specific elements (pages). 

<img width="534" height="261" alt="image" src="https://github.com/user-attachments/assets/3f62d658-461b-4537-a401-4f5f1f8f309b" />

* `/` is the login page (currently where 'home' directs to).
* `/mail` is the mailbox page, where suggestions can be made by users.
* `/leaderboard` is the weekly leaderboard, where all suggestions made for a week are visible.
* `/suggest` is the page where suggests can be made, also accessible from `/mail`. 

