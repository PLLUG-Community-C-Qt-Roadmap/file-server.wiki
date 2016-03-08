##User interface
Server starting page will consist of image, server name and parent directory.
In our parent directory there will be more folders and/or files to download.
Also in every folder we will be able to go back in parent directory(the same in info. page)
Every file will have its size and information page.

In information page there will be info about creation of the file, last modification of the file, its size, hash(sha1), md5. Also in info page we will be able to download file too.

To get styles, colors, fonts we will use CSS.
If you are interested in more information, you can see file-server directories and information page mock ups:

1)directories - https://github.com/PLLUG/file-server/blob/master/Design/file-server.png

2)Information page - https://github.com/PLLUG/file-server/blob/master/Design/file-server2.png


##Using {{mustache}} templates for HTML code generation

When the client get an access to the server from its own computer, our program will generate HTML code.
To do this we will use mstch templates. 
So because of this we will be able to start our program from different computers.

About {{mustache}}: 

Mustache can be used for HTML(in our case), config files, source code - anything.
It works by expanding tags in a template using values provided in a hash or object.
Mstch has no if statements, else clauses, or for loops.
To replace this we have tags. 
Some tags are replaced with a value, some nothing, and others a series of values. 