## Eclipse and Dependencies
Eclipse is a powerful and versatile Integrated Development Environment (IDE) for practically any programming language, but based in Java.
1. Download and install Eclipse from [here](https://www.eclipse.org/downloads/).
2. You will also need to install the latest [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Development Kit).
3. Install Minecraft, also check the Version you use there - we are currently on 1.12.2.
4. Follow the steps described below under [['Setting up the project'|Setting-up-the-workspace#Setting-up-the-project-using-git]] to get source code and start
5. Configure Eclipse to suit you needs, following the steps in the next section.

## Eclipse plugins
* Our online server's files are accessible via FTP (file transfer protocol). Eclipse offers FTP integration:
    1. Go to 'Help/Install New Software...'
    2. Select the eclipse Oxygen Source in the "Work with:" dropdown list.
    3. Filter the results by entering "remote" in the line above them.
    4. Select "Remote System Explorer End-User Runtime" and click through the dialogue (eventually restarting eclipse).
* In order to get .yml file markup (colored text) you can add "YEdit", by entering "http://dadacoalition.org/yedit" in the "Work with:" line in the dialogue mentioned before. Continue by selecting it and following along the dialogue. This installs it's own editor that looks like the original one, but you will have to open one of our .yml files via 'Right-click/Open With/YEdit' at least once so eclipse associates the file type.

Here is an example of how the workspace could look like: (enlarge via right-click->show image)
[[/images/eclipse_example.png|Example Workspace]]
In order to have all the windows (called views), for example to display the FTP server's content in the bottom left, you will have to activate some via the 'Window/Show View/...' and then rearrange everything as suits your needs best. Also, via 'Window/Perspective/Customize Perspective' you have to active 'Git' by setting a hook there. This will the handy toolbar buttons for Git appear in the top icon row.

## GitHub
We use GitHub to keep track of our files in a so-called repository and provide other usefull stuff, like tracking ideas and ToDos and provide the Wiki.  
In order to contribute to the project, you have to create an account and be made a contributor to the repository by the owner. You then have the full rights to modify everything here :)

## Setting up the project using Git
TODO