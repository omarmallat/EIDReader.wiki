# How to read emirates ID data from web application, using JavaScript, Chrome extension, and desktop application?
![](https://www.dropbox.com/s/q2pty0rb7ba3mm3/EIDFlow.jpg?dl=0)
So, as you see in the picture:
1. Your web page will raise an event on a button click. 
1. This event will be captured by the chrome extension, specifically by the content_script page. 
1. The content_script will send a message to the background process.
1. The Background process will call the desktop application. 
1. The desktop application will read emirates ID, and put the data in the clipboard.
1. the background process will read the clipboard and send the data back to the content_script.
1. the content script will parse the data received, and push it into the related fields in the web page.
