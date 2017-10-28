## Eclipse and Dependencies
Eclipse is a powerful and versatile Integrated Development Environment (IDE) for practically any programming language, but based in Java.
1. Download and install Eclipse from [here](https://www.eclipse.org/downloads/).
2. You will also need to install the latest [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Development Kit).
3. Install Minecraft, also check the Version you use there - we are currently on 1.12.2.
4. Follow the steps described below under [['Setting up the project using Git'|Setting-up-the-workspace#setting-up-the-project-using-git]] to get source code
5. Configure Eclipse to suit you needs, following the steps in the next section.

## Setting up the project using Git
You can download (called 'clone') and work on the repository directly in eclipse:
1. Go to the eclipse 'welcome' page. It is either displayed upon your first start or by hitting "Help/Welcome".
2. Select "Checkout projects from Git". This opens an import dialogue - be sure to not accidentially hit "Finish" but "Next" if you are inexperienced. You can always go back a step, no worries. The stepts below always cover one window, so I will not mention the "click next" every time.
3. Choose "Clone URI". (A Git Repo may track files by being used locally on your computer alone, it is not dependent on a server, like GitHub)
4. In "URI" enter our repos address, i.e. "https://github.com/TheRoot89/DungeonGen". This will fill the other fields as well. In the "Authentification" area fill in your GitHub account and password and check to save the password for later.
5. In "Branch Selection", simply select all of our 'Branches' (development paths).
6. Choose a destination as you see fit and leave the rest of the settings as is.
7. Now the files will be downloaded. Finish by selecting "Import using the New Project Wizard", allowing us to check whether everything is in place.
8. In that next wizard, select "Java project".
9. Name the project, e.g. 'DungeonGen', set the same location that you set when cloning from Git, and leave the rest like it is.
10. Next is the build setup. Building is the process of making a program from the textual sources you provide. As our source code relies on the work (code) of others, e.g. the 'Bukkit API', we have to show Eclipse where that code is. So, in the "Libraries" Tab, make sure the .jar files of "WorldEdit" and "Spigot" are present in the list ("Add JAR"), next to the code Java itself already provides with the "JRE System Library". If you set the project path to the same as the path we imported the sources from git to, there will already be entries. Delelete the .jar files for "DungeonGen" (we cannot use our own results) and "FastAsyncWorldEdit" (this just improves WorldEdit) via 'Remove'. This should then look like this (Version numbers may change):
[[/images/build_settings.png|Build Settings]]
Hit Finish and you are done! Contact TheRoot89 if something goes wrong. :)


## Eclipse plugins
* Our online server's files are accessible via FTP (file transfer protocol). Eclipse offers FTP integration:
    1. Go to 'Help/Install New Software...'
    2. Select the eclipse Oxygen Source in the "Work with:" dropdown list.
    3. Filter the results by entering "remote" in the line above them.
    4. Select "Remote System Explorer End-User Runtime" and click through the dialogue (eventually restarting eclipse).
* In order to get .yml file markup (colored text) you can add "YEdit", by entering "http://dadacoalition.org/yedit" in the "Work with:" line in the dialogue mentioned before. Continue by selecting it and following along the dialogue. This installs it's own editor that looks like the original one, but you will have to open one of our .yml files via 'Right-click/Open With/YEdit' at least once (mark the 'always open *.yml files with this' option) so eclipse associates the file type.

Eclipse is organized in so-called 'perspectives', e.g. the 'java' perspective, which can be switched by using their buttons in the top left or top right. A perspective can be configured with tools in the form of windows (called views) that can be shown, hidden and moved around to suit the needs of the developer. We will be using the 'java' perspective mostly. Upon first start the perspectives will be hidden and you will be presented eclipse's 'welcome' page.
Here is an example of how the workspace (perspective) could look like: (enlarge via right-click->show image)
[[/images/eclipse_example.png|Example Workspace]]
In order to have all the windows (views), for example to display the FTP server's content in the bottom left, you will have to activate some via the 'Window/Show View/...' and then rearrange everything as suits your needs best. Also, via 'Window/Perspective/Customize Perspective' you have to activate 'Git' by setting a hook there. This will display the handy toolbar buttons for Git in the top icon row.


## GitHub
We use GitHub to keep track of our files in a so-called repository and provide other usefull stuff, like tracking ideas and ToDos and provide the Wiki. The basic, free algorithm this is based upon is called 'Git'. More infos and nice tutorials can be found by means of google ;). I will also explain the common concepts and steps here.
In order to contribute to the project, you have to create a GitHub account and be made a contributor to the repository by the owner TheRoot89. You then have the full rights to modify everything here :)


## Done!
Yeah! You are prepared for the next step: contributing with [[software changes|Software-change-process]]...