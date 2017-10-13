## Hoster and online interface
Our Minecraft server is hosted at host-unlimited, where the we login to the customer area [here](https://intern.host-unlimited.de/member.php). For username and password, contact the owner TheRoot89.  
The online interface offers the usual fluff, but you can access the server overview by navigating from the top menu to "Products/Gameserver/Minecraft Server Linux". Once there it is possible to
- start / stop the server
- reinstall (not recommended ;) )
- view the server's console output
via the big buttons visible in the "Overview" tab. Also visible are important infos like:
- Server address (to the right, to enter in Minecraft)
- FTP address, username and password (to the left)

These are the most important functions, accessible only from the hoster's website. All other server changes are done by directly modifying the files on the server, explained next.

## Server configuration via FTP
The access data for the TFP (file transfer protocol) can be found on the hoster's web interface, as explained above. The protocol on Windows is executed by programs freely available, for example FileZilla or Eclipse plugins.
### FileZilla: ###
Download and install from a source of your choice. You can then enter the server access data (address, user and pw) from the upper left Server Management button. Once connected you can browse you local files on the left side and the server's files on the right. Moving, adding, deleting files works as with the windows explorer.
### Eclipse plugin: ###
Follow the installation procedure described in [[this|Setting-up-the-workspace#eclipse-plugins]] Wiki entry. After the IDE restart you can make the FTP browser visible by selecting it from "Window/Show View/other->Remote Systems/Remote Systems". You can drag&drop the window where you want it in your workspace perspective.  
Add the server by clicking the "Define connection" icon in the new view. Select "FTP only" and enter the address under "Host name", change the name if you prefer and complete via "Finish". The file tree will be displayed in the "Remote Systems" view now and will ask for user and password as soon as you expand it. Best check to save both ;)

### Server Files ###
Under "gameserver/MCVANILLA" you can find the servers files, most importantly:
* _minecraft_server.jar_:  This is the current spigot server jar, renamed so the 'start' button of the hoster can find it.
* _plugins/_:  The folder where our plugins, next to the ones we use has to go for the server to find and start it.
* _plugins/ProjectXXX/_:  At the moment this is the place to put all the module schematics and .yml files describing them.
* _plugins/ProjectXXX/config.yml_:  The configuration file for our plugin. At the moment this the place to list which modules should be included when generating a new dungeon.