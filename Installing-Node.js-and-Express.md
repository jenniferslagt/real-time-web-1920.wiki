## Node.js



If Node.js is installed, make a working directory. Mine is called: "real-time-app". In this directory I added a `package.json` file for my application by running `npm init` in the terminal. I also added a `package-lock.json` file by running `npm install` in the terminal. 

## Express 
Express is a popular framework for Node.js that provides a set of features for making applications.

* It's a fast framework for Node.js
* It's server-side (or back-end)
* It makes handling requests simple with less code

Install express in the main directory and save it in the dependencies list by running: <br>
` npm install express --save `.

Now you can import this in the main file (server.js) by using this code:
` const express = require("express"); `


## Sources 

* [Installing Express](https://expressjs.com/en/starter/installing.html)