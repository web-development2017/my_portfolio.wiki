# Gatsby Portfolio Project 00
The current file structure looks as follows:
<pre>
├── node_modules
├── src 
|      ├── pages
|               ├ index.js
|
├── .gitignore
├── .prettierignore
├── .prettierrc
├── gatsby-config.js
├── LICENSE
├── package-lock.json
├── package.json
└── README.md
</pre>
1. In the `pages` folder inside the `src` folder, edit `index.js` to the following:
```javascript
import React from "react";

export default () => <p>TODO: add project code</p>;
``` 
2. In the top directory create a folder called `data`, create a file called `projects.json`
<pre>
├── node_modules
├── data
|       ├ projects.json
├── src 
|      ├── pages
|               ├ index.js
|
├── .gitignore
├── .prettierignore
├── .prettierrc
├── gatsby-config.js
├── LICENSE
├── package-lock.json
├── package.json
└── README.md
</pre>
```json
[
    {
      "title": "Portfolio",
      "slug": "project-1",
      "githuburl": "https://www.github.com/",
      "projecturl": "https://www.github.com/",
      "image": "./images/portfolio.png",
      "description": "The portfolio that I built with Gatsby JS."
    },
    {
      "title": "GitHub Clone",
      "slug": "project-2",
      "githuburl": "https://example.org/",
      "projecturl": "https://www.github.com/",
      "image": "./images/GitHubClone.png",
      "description": "A clone of GitHub I built. I used Bootstrap and SASS."
    },
    {
      "title": "Book List React App",
      "slug": "project-3",
      "githuburl": "https://examples.org/",
      "projecturl": "https://www.github.com/",
      "image": "./images/ReadingList.png",
      "description": "A reading list web app that uses React and Local Storage."
    }
]
```
3. This file contains the data used for the projects.
4. Create a folder called `images` that will be used to store the images for the projects.
<pre>
...
├── data
|  |    ├ projects.json
|  |
|  ├── images
|           ├ portfolio.png 
|           ├ GitHubClone.png
|           ├ ReadingList.png
|     
├── src 
|      ├── pages
|               ├ index.js
...
</pre>