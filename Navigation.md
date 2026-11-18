# NavigationBar 

NavigationBar is a universal object that makes other pages accessible from any point in the website. 

<img width="537" height="108" alt="image" src="https://github.com/user-attachments/assets/bac6c73f-25d1-43f4-91f5-8224171c6feb" />

This is accessible in `src/ts/navbar.tsx` and is importable from `import NavigationBar from './navbar';`. 

Navigation is handled through ReactDOMs Router functionality. Routing is marked in `src/ts/main.tsx`, and has 4 routes currently marked that link to specific elements (pages). 

<img width="534" height="261" alt="image" src="https://github.com/user-attachments/assets/3f62d658-461b-4537-a401-4f5f1f8f309b" />

The object itself is comprised of three identical buttons (NavigationButton)

<img width="575" height="376" alt="image" src="https://github.com/user-attachments/assets/c97b7fc8-b758-4f29-ae50-3db3ddb3d3b2" />

* `/mail` is the mailbox page, where suggestions can be made by users.
* `/leaderboard` is the weekly leaderboard, where all suggestions made for a week are visible.
* `/suggest` is the page where suggests can be made, also accessible from `/mail`. 

