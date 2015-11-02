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
In order to launch the project you must ensure that MongoDB daemon is running. To launch it on Windows just launch `mongod.exe`, which is on your MongoDB installation folder, under `bin/`. On linux, you can just run `mongod` (if you added it's path to $PATH) and send it to the background. A new route for the database can be specified adding `--dbpath <path/to/database>` to the command. It is strongly recommended to create an alias or a bat file if you plan to use always the same location.

Once MongoDB is running, just open a terminal in the root of the project and type `node index.js`

Add new dependencies
--------------------
To add new dependencies to the project, go to the root directory and run `npm install --save <package_name>`. They will be automatically added to package.json. If the modules you want to add are used only for development (compiling, testing, etc) run `npm install --save-dev <package_name>` instead.
