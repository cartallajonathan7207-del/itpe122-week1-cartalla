# DevTools Investigation

Website inspected: https://www.youtube.com/

## B1. Elements panel

- Tag name: yt-icon
- Attribute: id="logo-icon"
- Parent element: ytd-logo

**Why did the changed text disappear after reloading?**  
The change disappeared because I only edited the website temporarily using DevTools. It did not change the original website's source code, so reloading restored the original content.

 SCREENSHOT: its in the folder "Screenshot" B1 ELEMENTS.png


## B2. Styles panel

- Color: Original Color Red after the I change it to Light Violet
- Font-family: Roboto, Arial, sans-serif
- Font-size:  10px
- Crossed-out CSS property: scrollbar-color

**Live background-color change:** I changed the selected element's background color to Light violet using the Styles panel.

SCREENSHOT: its in the folder "Screenshot" B2 STYLE.png`

## B3. Network panel

| What I checked | My finding |
|---|---|
| Request URL | https://www.youtube.com/ |
| Request method | GET |
| Status code | 200 OK |
| Content-Type (response header) | text/html; charset=utf-8 |
| Server (response header, if shown) | Not shown |
| Total number of requests | 131 requests |
| Total data transferred | 5.6 MB |
| Load time (no throttling) | 18.42 seconds |
| Load time (Slow 4G) | 26.20 seconds |
| Largest file and its size | videoplayback request — 979 kB |

SCREENSHOT: its in the folder "Screenshot" B3 NETWORK.png

## B4. Reflection
The website needs multiple requests because it loads different resources such as images, videos, scripts, and other files. During my test, YouTube made 131 requests with no throttling and 90 requests during Slow 4G. The website loaded in 18.42 seconds with no throttling, while Slow 4G took 26.20 seconds. This shows that a slower internet connection can make websites take longer to load. This is important for people in Davao Oriental who may have slower or unstable internet connections.