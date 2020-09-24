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
      "title": "My Project",
      "slug": "project-1",
      "url": "https://example.com/",
      "image": "./images/project1.jpg",
      "description": "I built this to show off my sweet skills!"
    },
    {
      "title": "Another Project",
      "slug": "project-2",
      "url": "https://example.org/",
      "image": "./images/project2.jpg",
      "description": "This one is also good."
    }
]
```