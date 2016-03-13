## This table describes the configuration options you can use from command line or configuration file.

| Command in configuration file| Command from command line| Description   |
| ---------------------------- |:------------------------:| -------------:|
| _this command cannot be set in a file_ | --config< configfile >   | Read options from config file |
| _this command cannot be set in a file_ | --help   | Produce help message |
| about        | --about               | output README information |
| port,< port >   | --port< port >      | The TCP/IP port that the server instance should use to connect to clients <br>The default value is 8080       |
| dir,< path >            | --dir< path >                | Root folder that will be available on server <br> This parameter is **cannot be ommited** and has no default value<br>  |
| dpermission,<br>< enable,disable >           | --dpermission<br>< enable,disable >  | Enable\disable ability to download files <br>The default value is "enable"  |
| fsize,<br>< bytes, kilobytes,<br> megabytes, automatically >|--fsize<br>< bytes, kilobytes,<br> megabytes, automatically > | Specify the file size displaying mode <br>The default value is "bytes"  |
| vicon, < true, false> | --vicon< true, false> | Visibility of displaying icon column <br>The default value is "false" |
| vsize, < true, false> | --vsize< true, false> | Visibility of file size column <br>The default value is "false" |
| vinfo, < true, false> | --vinfo< true, false> | Visibility of detailed information column <br>The default value is "false" |

###More about --dir
Since dir parametr cannot be ommited, you can set it as the first parameter without calling of "--dir", e.g.
>`>file-server C:\` 

instead of

>`>file-server --dir C:\` 

#Config file
Config file must be located in the same folder with built solution

How to run config file:
>`>file-server --config config.cfg`

Example of config file:  
>dir=C:  
>vinfo=true  
>vsize=true  
>fsize=kilobytes  
