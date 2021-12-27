Updating Node using npm (or selecting a specific version)
To update Node with npm, you first need to install the n module.

Clear the npm cache: npm cache clean -f
Install the n module:  npm install -g n
Then you can install the latest Node version: n stable or Select a version to install: n [version.number] – the version number can be like 4.9.1 or 8 or v6.1
(need sudo command for permission) ex: sudo n stable