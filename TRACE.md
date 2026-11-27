# Trace a URL

https://www.youtube.com/

## A1. DNS Lookup


Command used: nslookup www.youtube.com

**Actual output from my computer:**

Server:  RTK_GW.bbrouter
Address:  10.0.0.10

Non-authoritative answer:
Name:    www.youtube.com
Addresses:  2001:4860:4828:400::
          2001:4860:482d:400::
          2001:4860:4829:400::
          2001:4860:482b:400::
          2001:4860:4827:400::
          2001:4860:482a:400::
          2001:4860:482c:400::
          2001:4860:4826:400::
          142.251.154.4
          142.251.150.4
          142.251.151.4
          142.251.157.4
          142.251.152.4
          142.251.153.4
          142.251.156.4
          142.251.155.4

## A2. Understanding the DNS Result

### 1. The URL
So the URL that I used is from Youtube this is the URL: https://www.youtube.com so the HTTPS in the URL is the protocol used to secure the communication and www.youtube.com is the domain name of the website and this diagonal line this one "/" is the path this basically represents the homepage for youtube
### 2. DNS lookup
When I entered the youtube domain name my browser needed to find the IP address and then It asks a DNS server to translate the domain name into an IP address so that my computer can locate the website From my nslookup result, one of the IPv4 addresses returned was 142.251.154.4.

### 3. Connection
So After finding the IP address my browser connected to the YouTube's server but  Since the website uses HTTPS the connection is encrypted to help protect the information being exchanged between my browser and the website.

### 4. HTTP request
Then My browser sends an HTTP request to the server to ask for the webpage. The request uses the GET method and the path / because I am accessing the homepage of YouTube.

### 5. HTTP response
And then couple of seconds later The server now then sends me an HTTP response back to my browser and It also included a status code that tells whether the request was successful or not but it did send that it was successful and aswell with the response headers containing the information about the response, and the webpage's HTML content.

### 6. Rendering
Then the browser reads the HTML and creates the DOM, which represents the webpage's structure and  It also processes the CSS to create the CSSOM and then calculates the layout and paints the elements on the screen. The browser also requests additional resources such as images, CSS files, and JavaScript files to complete the webpage.

## A3. URL Trace Diagram

![My URL Trace Diagram](images/URL_TRACE_DIAGRAM.png)

## A4. Questions

### 1. Which computer is the client and which is the server?
The client is basically  my computer running the web browser  because it requests the webpage and The server is the YouTube's computer that receives the request and then sends the website's information literally back to me.

### 2. If the DNS lookup fails, what does the user see?
If the DNS lookup fails, then the browser cannot find the IP address of the website and It may also show an error message saying that the site cannot be reached or that the DNS address could not be found.

### 3. What is the difference between status codes 200, 301, and 404? Give a real-life situation for each.
The difference between status codes of 2oo,301 and 404 is that 200 OK  The request was successful and the webpage was successfully  delivered like for Example like it successfully opened the YouTube's homepage. Next is 301, so 301 Moved Permanently  The webpage has permanently moved to another URL and then the browser is redirected like for Example a website permanently changing its old address to a new one. Lastly 404 is basically saying 404 Not Found The requested webpage cannot be found on the server. Example: opening a YouTube URL for a video that has been deleted or an incorrect link.