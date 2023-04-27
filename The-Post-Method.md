<h3>The POST Method</h3>
--
  |  
  | <p>A POST request is used to send data to the server to be processed
  | in some way, like by a CGI script.  A POST request is different from a
  | GET request in the following ways:
  | <ul>
  | <li>There's a block of data sent with the request, in the message body.
  | There are usually extra headers to describe this message body, like
  | <b><tt>Content-Type:</tt></b> and <b><tt>Content-Length:</tt></b>.
  | <li>The <i>request URI</i> is not a resource to retrieve; it's usually a
  | program to handle the data you're sending.
  | <li>The HTTP response is normally program output, not a static file.
  | </ul>
  |  
  | <p>The most common use of POST, by far, is to submit HTML form data to CGI
  | scripts.  In this case, the <b><tt>Content-Type:</tt></b> header is usually
  | <b><tt>application/x-www-form-urlencoded</tt></b>, and the
  | <b><tt>Content-Length:</tt></b> header gives the length of the URL-encoded
  | form data (here's a
  | <a href="http_footnotes.html#urlencoding">note on URL-encoding</a>).
  | The CGI script receives the message body through STDIN, and decodes it.
  | Here's a typical form submission, using POST:
  | <blockquote><pre>
  | POST /path/script.cgi HTTP/1.0
  | From: frog@jmarshall.com
  | User-Agent: HTTPTool/1.0
  | Content-Type: application/x-www-form-urlencoded
  | Content-Length: 32
  |  
  | home=Cosby&favorite+flavor=flies
  | </pre></blockquote>

<h3>The POST Method</h3>

<p>A POST request is used to send data to the server to be processed
in some way, like by a CGI script.  A POST request is different from a 
GET request in the following ways:
<ul>
<li>There's a block of data sent with the request, in the message body.
    There are usually extra headers to describe this message body, like
    <b><tt>Content-Type:</tt></b> and <b><tt>Content-Length:</tt></b>.
<li>The <i>request URI</i> is not a resource to retrieve; it's usually a 
    program to handle the data you're sending.
<li>The HTTP response is normally program output, not a static file.
</ul>

<p>The most common use of POST, by far, is to submit HTML form data to CGI
scripts.  In this case, the <b><tt>Content-Type:</tt></b> header is usually
<b><tt>application/x-www-form-urlencoded</tt></b>, and the 
<b><tt>Content-Length:</tt></b> header gives the length of the URL-encoded 
form data (here's a
<a href="[http_footnotes.html#urlencoding](https://www.jmarshall.com/easy/http/http_footnotes.html#urlencoding)">note on URL-encoding</a>).  
The CGI script receives the message body through STDIN, and decodes it.
Here's a typical form submission, using POST:
<blockquote><pre>
POST /path/script.cgi HTTP/1.0
From: frog@jmarshall.com
User-Agent: HTTPTool/1.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 32

home=Cosby&favorite+flavor=flies
</pre></blockquote>