Setting up for development
==========================

Here is explained how to set up the environment for the development

Before start
------------
You will need to have installed [node.js](https://nodejs.org/) (version 5.0 recommended) and [MongoDB](https://www.mongodb.org/).

Syncing the repo
----------------
Every time you sync your repo you should check dependencies. To automatically install dependencies open a terminal in the root of the project and type `npm install`. This will update and install all the module dependencies under `node_modules`.

Launch the project
------------------
In order to launch the project you must ensure that MongoDB daemon is running. To launch it on Windows just launch `mongod.exe`, which is on your MongoDB installation folder, under `bin/`. On linux, you can just run `mongod` (if you added it's path to $PATH) and send it to the background.

Once MongoDB is running, just open a terminal in the root of the project and type `node index.js`
