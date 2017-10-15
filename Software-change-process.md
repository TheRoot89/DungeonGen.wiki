This page describes step by step how a typical software change works. This consists of branching off the current code, implementing changes, testing and merging these additions back to the master branch. If you want to know more about the whole repository business - there are many nice tutorials for Git out there :shipit:

## 1. Preparation
* If you want to work on one of our tasks listed as a card under "projects", go ahead and move the card to "in progress" or even create an issue of it if you want to discuss on this task with other contributors.
* Be sure you have a working workspace. For eclipse this is covered [[here|Setting-up-the-workspace]].
* In eclipse, open your project and ask the server for changes by clicking "Fetch" (Yellow cloud with green arrow pointing down)

## 2. Create a branch
* Be sure you branch your code off the most current master version. For that, ensure 'master' is displayed after the project name in the project explorer. If you are not on 'master', change to it by clicking on "Check out", select 'master' from the list and confirm. After that click "Pull" to get the latest version.
TODO: add screenshot
* Click on "Check out", select master (this will be the code version you branch off) and then click on "Create new branch". In the following dialog, you can give your branch a name, e.g. 'feature_something_task_something' and confirm. The will now automatically "Check out" the branch, switching the project to it (notice the branch name in the project explorer). All changes to the code will now have no impact on 'master' - you can play around!

## 3. Implement your changes
* Depending on the task, this may include adding files to the plugin folder (like schematics and ymls) or changing and adding to the source code.
* After each step in development you think is worth keepting a snapshot of (like the first version of a new feature which is not tested yet) you may want to create a 'commit'. A commit is a snapshot of all files at this point. A series of commits on one branch documents the work being done, each represented by a know in the [network graph](https://github.com/TheRoot89/DungeonGen/network).  
To create a commit, look at the 'Git staging' view. TODO: screenshot
Here a list of all added or changed files since the last commit is kept. You then have to add the files you want to include in this commit message (normally all of them), by dragging and dropping on the entries from 'unstaged' to 'staged'.
Then add a short message describing you changes at the right (e.g. 'Initial implementation') and click on "Commit and Push". By pushing as well as commiting you upload these changes to the server as well - you commit will then be visible as code and in the [network graph](https://github.com/TheRoot89/DungeonGen/network).

## 4. Test your code
* This is an important step - everyone makes mistakes (i.e. creates 'Bugs') and we should try to find as many of them as possible before we add our new code or content back to the main 'master' branch.  
TODO