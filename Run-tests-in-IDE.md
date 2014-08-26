![Configurations for running tests](https://github.com/julialpz/SimpleChatServer/blob/master/img/wiki/tests_config.png)

1. Find the dropdown menu in the toolbar at the top, next to the green (or greyed out) "Run" button
2. Choose "Edit configurations..."
3. In the left-hand column click on the green "+" icon ("Add new configuration") and choose "Mocha"
4. Give it an name (e. g. "Tests")
5. Under "Test directory" choose the directory "tests" in your project folder (should be something like "_Path to the directory_/SimpleChatServer/tests")
6. Apply changes
7. Now you should be able to choose "Tests" (or whatever name you gave the configuration) in the dropdown menu and click the run button. The debug console should appear at the bottom.

NOTE: It is possible, that you have to change the path under "Node interpreter". If node is not running for you by now, check the correct path for the interpreter by entereing "which node" in the console. If that is not working for you, try "which nodejs".