dfranke@vm-ubuntu:/$ telnet localhost 80
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
GET / HTTP/1.1          
Host: localhost

HTTP/1.1 403 Forbidden
Server: nginx/1.18.0 (Ubuntu)
Date: Mon, 24 Apr 2023 13:39:38 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive

<html>
<head><title>403 Forbidden</title></head>
<body>
<center><h1>403 Forbidden</h1></center>
<hr><center>nginx/1.18.0 (Ubuntu)</center>
</body>
</html>
GET /test.txt HTTP/1.1
Host: localhost

HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Mon, 24 Apr 2023 13:40:29 GMT
Content-Type: text/plain
Content-Length: 11
Last-Modified: Mon, 24 Apr 2023 13:34:31 GMT
Connection: keep-alive
ETag: "64468567-b"
Accept-Ranges: bytes

Hello world