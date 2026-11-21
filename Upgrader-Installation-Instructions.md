# Installation Guide

## Read First
The upgrader utility runs from its own folder and doesn't depend on any of your site's phoenix code to run its pages. It will be independently secured so you can put it wherever you like in a publicly accessible folder on your server, but probably best outside your admin folder to avoid confusing two sets of security. 

As soon as you copy it to the server, open the upgrader folder in your browser and set the password.

## Installation
Preferred method: unzip the file on your local computer and copy the upgrader folder and contents to your server, either inside or outside your catalog folder.
Doing the copy with an FTP program or a hosting file manager that lets you copy a whole folder will usually set the correct permissions for you automatically.

Some hosting control panels will let you upload the zip to the server and unzip it there. This can lead to permissions that are too open and your server's security settings may prevent the addon from running. If you can't run the addon, check in your file manager that all the addon's folder permissions are set to 755 or less and files to 644 or less.
The addon will check these permissions for itself, but it can't if it's not allowed to run!

## IMPORTANT FOR SECURITY
Straightaway after copying to the server, access the upgrader utility (e.g. https://mydomain.com/upgrader) and set a password.

## Security Checks
Immediately after you set a password, the addon performs some security checks:
* first (on a non-Windows server) it checks permissions on the addon files and folders and sets them lower if too permissive
* then (all servers) it checks if the addon's include folder is publicly accessible from the web, by attempting to access one. If the server returns a forbidden response, the installation is deemed secure, while if the file contents are returned, the installation is known not to be secure. It is not unusual, depending on server configuration, to get something in between (e.g. a forbidden page that returns a 200 success response). When the addon cannot definitively determine the security status, it displays a button that opens another tab which may show the contents of a text file. If you cannot read the file contents (which begin "_If you can read this file_") then you can safely mark the installation as secure.
![Screenshot - manual security check](https://raw.githubusercontent.com/BrockleyJohn/zipur_upgrader/refs/heads/master/Screenshot%20security%20check%20manual.png)
* on an apache web server, the .htaccess files included will typically secure the addon without further action
* on nginx servers which do not use .htaccess files, you will need to update the server configuration to protect the addon. An example rule is given when nginx is detected
![Screenshot nginx example](https://raw.githubusercontent.com/BrockleyJohn/zipur_upgrader/refs/heads/master/Screenshot%20nginx%20config.png)

Stick with this until the security checks are satisfactory, to ensure you're not opening an exploit route.