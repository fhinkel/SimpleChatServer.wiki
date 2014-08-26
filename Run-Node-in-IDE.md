# Install the Plugin
![Install the Node.js plugin](https://github.com/julialpz/SimpleChatServer/blob/master/img/wiki/install_nodejs_plugin.png)

1. Open the setting [File > Settings...]
2. In the left-hand column find "Plugins" under "IDE Settings"
3. Find the button "Install JetBrains Plugins..." at the bottom and click on it
4. Search for "nodejs"
5. Choose the correct plugin (there should only be one displayed) and click on "Install Plugin" in the right-hand column
6. After the installation is finished, restart IntelliJ

# Run the Application
![Configurations for running the application](https://github.com/julialpz/SimpleChatServer/blob/master/img/wiki/debug_configurations.png)

1. Find the dropdown menu in the toolbar at the top, next to the green (or greyed out) "Run" button
2. Choose "Edit configurations..."
3. Click on the "plus"-sign (maybe more than once is required).
4. In the dropdown menu choose "Node.js" 
5. Give it a name, e.g. "server.js"
6. Under "Working directory" choose the project directory (should be something like "_Path to the directory_/SimpleChatServer")
7. Under "JavaScript file" choose "js/server.js"
8. Apply changes
9. Now you should be able to choose "server.js" in the dropdown menu and click the run button. The console at the bottom should display the "Server running at ..." message and you cann call the server in your browser.

NOTE: It is possible, that you have to change the path under "Node interpreter". If node is not running for you by now, check the correct path for the interpreter by entereing "which node" in the console. If that is not working for you, try "which nodejs".