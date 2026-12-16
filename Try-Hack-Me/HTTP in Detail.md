# HTTP in Detail

**Date:** 2026/11/29  
**Status:** Complete

## Objective
Teach HTTP in detail.

## Learned
- What each part of an url means.
- What headers are.
- How cookies work.
- What the HTTP status codes are.

## Notes
- HTTP (Hypertext transfer protocol)- Basically a set of rules used for communicating with web servers for the transmitting of webpage data like HTML, Images, Videos, etc.
- **HTTPS (Hypertext transfer protocol secure)** - HTTP but encrypted communication so people wont see what youre sending or receiving. Also gives you reassurance that you're talking to the correct web server (not always).
- **URL (Uniform resource locator)** - Basically an instruction on how to access a resource on te internet. (Doesnt use all features in every request)

```
  http://user:password@tryhackme:80/view-room?id=1#task3   <Fragment
Scheme^   User^    Host/domain^  ^Port ^Path    ^Query String
```

  - **Scheme** - Instructs which protocol to use for accessing the resource.
  - **User** - Some services require authentication to log in.
  - **Host** - The domain name or IP address of the server you wish to access.
  - **Port** - The Port that you're going to connect to, usually 80 for HTTP and 443 for HTTPS, but can be hosted on any ort between 1-65535.
  - **Path** - The file name or location of the resourece you are trying to access.
  - **Query String** - Extra bit of info that can be sent to the requested path. for example ?id=1 would tell the site path that you wish to receive the blog article with the id of 1.
  - **Fragment** - Reference to a location on the actual page requested. For pages with long content with certain part of the page directly linked to it, so it is viewable to the user as soon as they access the page.
- HTTP Methods:
  - **GET Request** - Used for getting info from a web server.
  - **POST Request** - Used for submitting data to the web server and potentially creating new records.
  - **PUT Request** - Used for submitting data to a web server to update info.
  - **DELETE Request** - Used for deleting info/records from a web server.
- **HTTP Status Codes** - Basically the HTTP server's response.
  - **100-199** - Information Response
  - **200-299** - Success
  - **300-399** - Redirection
  - **400-499** - Client Error
  - **500-599** - Server Error
- COMMON RESPONSES:
  - **200** - OK
  - **201** - Created
  - **301** - Moved Permanently
  - **302** - Found
  - **400** - Bad Request
  - **401** - Not Authorised
  - **403** - Forbidden
  - **405** - Method Not Allowed
  - **404** - Page Not Found
  - **500** - Internal Service Error
  - **503** - Service Unavailable
- **Headers** - Additional bits of data you can send to the web server when making requests.
- Common request headers:
  - **Host** - Some web servers host multiple websites, this header will help you access the right one.
  - **User-Agent** - Browser software and version number, telling the web server your browser software helps it format the website properly and also some elempents of HTML, JavaScript and CSS are only available in certain browsers.
  - **Content-Length** - Tells the web server how much data to expect in the web request. This way the server can ensure it isn't missing any data.
  - **Accept-Encoding** - Tells the web server what types of compression methods the browser supports.
  - **Cookie** - Data sent to the server to help remember your information.
- Common response headers:
  - **Set-Cookie** - Info to store which gets sent back to the web server on request.
  - **Cache-Control** - How long to store the content of the repsone sin the browser's cache before it requests it again.
  - **Content-Type** - Tells the client what type of data is being returned, for example HTML, CSS, Images, PDF, etc. Using this header the browser then knows how to process the data.
  - **Content-Encoding** - What method has been sed to compress the data to make it smaller when sending it over the internet.

## Link
https://tryhackme.com/room/httpindetail
