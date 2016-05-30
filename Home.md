# Delete Txt Files Plugin

_DeleteTxtFiles_ project contains a plugin for deleting all .txt files from the selected directory or project. 

### Requirements:
* Eclipse IDE

To use the plugin, it is needed to:
* export the project as Deployable plug-ins and fragments
* exported .jar file add to _eclipse/plugins_ folder (where other Eclipse plugins are located)
* launch Eclipse and set perspective to Resources


Folder “Lab1” contains Eclipse project (Lab1.zip) with a source code and other configuration files of the solution and folder with a plugin exported from the solution. In order to install and to use the plugin, it is needed to add .jar file (exported from the project, located in “plugins” folder in “Lab1” folder) where other plugins for the Eclipse are located (“eclipse/plugins” folder). When the plugin is added, it can be used once the Eclipse is launched. Perspective should be set to Resources.
It is needed to have projects with different file extensions in order to see the results. The main idea was to add a menu. For this case it is realized as a menu item in popup menu (context menu). The reason it is done like this is quite intuitive – most of users use popup menu for edit, delete, etc. because it is easier and clearer, than to use as the item menu in Main menu. To be able to delete files with .txt extension, user should right-click on the project and the popup menu will appear with a menu item at the end labeled as “Delete Files”, with an action named “Delete .txt file”. When the “Delete .txt file” option is pressed, new window will be displayed with a message of successfully executed activity ”Delete .txt file was executed”. In order to see changes it is needed to Refresh the project where changes where made (right-click -> Refresh). All files with .txt extension will be deleted.