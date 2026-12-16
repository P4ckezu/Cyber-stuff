# Putting it all together

**Date:** 2026/12/01  
**Status:** Complete

## Objective
Talk about web server defenses, how they work and just combine all already learned info.

## Learned
- From the load balancers up to WAF.

## Notes
- **Load Balancers** - Forwards client's request to one of the multiple servers behind it. It's role is to use algorithms to decide which server is best to deal with the request.  
  Round-robin - Sends it to each server in turn. Weigted, which checks how many requests a server is currently dealing with and sends it to the least busy server.
- **Health Check** - Periodic checks with each server to ensure they are running correctly. Load Balancer will stop sending traffic until it responds appropriately again.
- **CDN (Content Delivery Networks)** - Allows you to host static files from your website and host them across thousands of servers all over the world.
- **Databases** - A way of storing info from their users.
- **WAF (Web Application Firewall)** - It's primary purpose is to proctect the webserver from hacking or DOS attacks.
- **Web Server** - Software that listens for incoming connections and then utilises the HTTP protocol to deliver web content to its clients.  
  Common ones are Apache, Nginx, IIS and NodeJS.
- **Static Content** - Content that never changes, for example pictures, javascript, CSS, etc.
- **Dynamic Content** - Content that could change with different requests, for example on a search page, depending on the word you searched the result might differ.

## Link
https://tryhackme.com/room/puttingitalltogether
