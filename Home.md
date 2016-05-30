# Delete Txt Files Plugin

_DeleteTxtFiles_ project contains a plugin for deleting all .txt files from the selected directory or project. 

### Requirements:
* Eclipse PDE (Plug-in Development Environment)

### To use the plugin, it is needed to:
* export the project as Deployable plug-ins and fragments
* exported .jar file add to _eclipse/plugins_ folder (where other Eclipse plugins are located)
* launch Eclipse and set perspective to Resources

It is needed to have projects with different file extensions in order to see results of the action. It is implemented as a menu item in a popup menu (context menu). The reason it is done like this is quite intuitive – most of users use the popup menu for editing, deleting, etc., since it is easier and clearer. To be able to delete files with .txt extension, user should right-click on the project and the popup menu will appear with a menu item at the end labeled as “Delete .txt files”, and an action named “Delete files”. When the “Delete files” option is pressed, new window will be displayed with a message of a successfully executed activity ”Delete files was executed”. To see changes, it is needed to Refresh the project where changes where made (right-click -> Refresh). All files with .txt extension will be deleted.