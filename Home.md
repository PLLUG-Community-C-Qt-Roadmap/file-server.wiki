Welcome to the file-server wiki!

#Introduction

file-server is a simple web server application that allows preview of content of certain folder and its subfolders on a server. For every folder inside a root folder application generates HTML file that contains table of folders and files. Generated file is sent over HTTP, so user is able to preview folder contents in his browser knowing address/port of file-server app.

#Supported features

Apllication should support the following features:
 * preview of root folder and subfolders in a form of table (displaing icon, file name, file size, file information);
 * folder navigation from the browser;
 * file downloading;
 * clicking on file information link in a last column of the table, user can see HTML page with more detailed information about a file (creation date, modification date, checksum)
preview of README file in each folder (if file exists, content should be displayed under the file/folder table);
 * application should be easily configurable using command line parameters and configuration file for convenience, includig following options:
    * port
    * root folder
    * visibility of README file
    * displaying README file contents
    * appearance/units of file size value;
    * visibility of each column (except file name);
    * allowing/permitting user to download a file;
 * supported platforms: Linux, xBSD, Windows;