## Node.js
Node.js is a open source JavaScript environment for easily building fast and scalable network applications. It's a platform for excuting JavaScript code to the server-side. It also lets developers use JavaScript to write command lines (for the terminal). So you have a JavaScript file in the root of your directory (mine is called 'server.js') which excecutes the code to the server-side.

You can install Node.js by following the instructions on [this site](https://nodejs.org/en/). 

If Node.js is installed, make a working directory. Mine is called: "real-time-app". In this directory I added a `package.json` file for my application by running `npm init` in the terminal. I also added a `package-lock.json` file by running `npm install` in the terminal. 

` package.json ` is used for more than dependencies - like defining project properties, description, author & license information, scripts, etc. The ` package-lock.json ` is used to lock dependencies to a specific version number. It records the exact version of each installed package which allows you to re-install them.

## Express 
Express is a popular framework for Node.js that provides a set of features for making applications.

* It's a fast framework for Node.js
* It's server-side (or back-end)
* It makes handling requests simple with less code

Install express in the main directory and save it in the dependencies list by running: <br>
` npm install express --save `.

Now you can import this in the main file (server.js) by using this code:
` const express = require("express"); `


## Add nodemon
Nodemon is a tool that helps develop node.js based applications by automatically restarting the node application when file changes in the directory are detected. This saves a lot of time. You can install this by running:
` npm install -g nodemon ` 

<br> or <br>

install it as a development dependency by running: 
` npm install --save-dev nodemon `

If you run this command your app will be automatically adjusted if the files changes: 
` nodemon [your node app] `


## Sources 
* [Node.js](https://nodejs.org/en/)
* [Installing Express](https://expressjs.com/en/starter/installing.html)
* [nodemon - npm](https://www.npmjs.com/package/nodemon)