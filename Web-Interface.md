This section provides explanation to the server work and data exchange with clients (browsers). 
It includes following:
  
* queries to the web-server;  
* URL build style and its explanation;
* Non-existing URLs handling.

#Queries to the web server  

In our program we will run the server using --port and --dir parameters, e.g.
>`>file-server --port 8080 --dir C:\`  
   
This means , the cliennt should type _ip-address:port_ in browser`s address bar , e.g.  

127.0.0.1:8080  
  
to get an access to  the server  from its own computer.  
After that the server sends http-response to the client according to protocol standard, e.g.  
  
HTTP/1.1 200 OK    
Content-Type: text/html  
Content-Length: 154  
Connection: keep-alive  
  
(html-document)  

#URL build style  
  
Initial URL should have the following structure:  

>_ip-address:port//root-directory_  
 
Switching to another directory means that URL should change , adding _another-directory_ in the address bar  

>_ip-address:port//root-directory/another-directory_   

When user wants to get a detailed information about the regular file , URL should look like this(this is a new page):  

>_ip-address:port//root-directory/another-directory/example-file/info_  

If user wants to download file , a new page with a following URL should be opened:  

>_ip-address:port//root-directory/another-directory/example-file_/download  


#Non-existing URLs handling  

In case user enters non-existing URL the server sends a 404-response:  

>HTTP/1.1 404 Not Found  
>Content-Type: text/html  
>Content-Length: 128  
>Connection: keep-alive    
>  
>`<html>`  
>`<head><title>404 Not Found</title></head>`  
>`<body>`  
>`<h2>Page Not Found</h2>  `   
>`</body>`  
>`</html>`  






 
